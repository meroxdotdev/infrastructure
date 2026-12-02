# Plan — Paperless-ngx, Bazarr, Home Assistant (and NAS disk alerts)

**Status: planned 2026-12-02, nothing started.** Written to be executed from
the MacBook (kubectl, talosctl, sops, flux, task). This branch carries only
this plan: nothing here is wired into Flux. Do the work on a branch from
`main` and merge each step when it is ready — `git push` is the deploy.

| Step | What | Where | Touches the cluster | Time |
|---|---|---|---|---|
| 0 | NAS disk and pool alerts reach Telegram | DSM | no | 15 min |
| 1 | Bazarr — Romanian subtitles for the library | Kubernetes | yes | 30 min |
| 2 | Paperless-ngx — documents, OCR, search | Kubernetes | yes | 1–2 h + migration |
| 3 | Home Assistant OS | VM 820 on `pve-2` | no | 1–2 h + devices |

Bazarr goes before Paperless on purpose: it is small, and it rehearses the
new-backed-up-volume procedure below on 1 GiB of nothing important before
doing it with documents.

Versions checked on 2026-12-02: `ghcr.io/home-operations/bazarr` 1.6.2,
`ghcr.io/paperless-ngx/paperless-ngx` 3.5.1, `docker.io/valkey/valkey` 9.2.1.
Renovate takes over from there.

---

## The rule for every new backed-up volume

Steps 1 and 2 both follow it. A DR restores exactly the PVs in
[pvs.yaml](../../kubernetes/apps/storage/restore-pvs/pvs.yaml), each under its
own name ([DR.md](../../DR.md#why-the-restore-looks-the-way-it-does)). A PVC
that is dynamically provisioned gets a `pvc-<uuid>` volume, and a DR restores
it and then ignores it. That is how the Immich library was lost.

1. **Create the Longhorn volume under the app's name, before anything in git
   refers to it.** Same spec as the one `longhorn:restore` creates, minus
   `fromBackup`:

   ```sh
   APP=bazarr SIZE=1073741824   # 1 Gi; Paperless: APP=paperless SIZE=21474836480 (20 Gi)
   kubectl apply -f - <<EOF
   apiVersion: longhorn.io/v1beta2
   kind: Volume
   metadata:
     name: $APP
     namespace: longhorn-system
   spec:
     size: "$SIZE"
     numberOfReplicas: 3
     frontend: blockdev
     accessMode: rwo
     dataEngine: v1
   EOF
   kubectl -n longhorn-system get volumes.longhorn.io $APP   # detached until the pod attaches it
   ```

   The volume itself stays out of git. On a DR, `longhorn:restore` creates
   it from the backup.
2. **Static PV in `pvs.yaml`.** Copy the `n8n` block and change `name`,
   `claimRef.name`, `volumeHandle` and `capacity`.
3. **PVC in `app/pvc.yaml`** with both labels, as in
   [radarr's](../../kubernetes/apps/default/radarr/app/pvc.yaml):
   `recurring-job.longhorn.io/source: enabled` and
   `recurring-job-group.longhorn.io/backup: enabled`.
4. **Push it all in one commit.** `cluster-apps` applies `pvs.yaml` before the
   app's own Kustomization runs, so the PVC finds its PV waiting and never
   provisions dynamically.
5. **Check it:**
   - `kubectl get pvc $APP` shows `Bound` to volume `$APP`, not to `pvc-…`.
   - The next morning (the backup job runs at 23:50 UTC),
     `kubectl -n longhorn-system get backupvolumes.longhorn.io | grep $APP`
     lists it, and `LonghornVolumeNeverBackedUp` stays silent.
6. **Update [DR.md](../../DR.md)**: the "currently 7: …" list in Phase 4
   becomes 8, then 9.

---

## Step 0 — NAS disk health reaches Telegram

**Why.** The NAS is the one live store. The vault's disks report to Telegram
and the hosts' SSDs through node_exporter. Nothing in this repository says
where a degraded SHR mirror or a failing disk on the DS223 is reported. The
only check on it is `blackbox-nas`, a TCP probe of `:445`.

1. **Look first.** Control Panel → Notification: check the Email, Push Service
   and Webhook tabs. If something is already set up, write down where it goes
   before changing anything.
2. **Webhook to Telegram.** Notification → Webhook → Add, provider
   *Custom*. URL `https://api.telegram.org/bot<token>/sendMessage`, method
   POST, JSON body `{"chat_id": "<chat_id>", "text": "<the dialog's message placeholder>"}`.
   Use the same bot and chat as Alertmanager and `homelab_watch`
   (`vault_telegram_bot_token` / `vault_telegram_chat_id` in the VPS vault).
   **Send test message** must arrive before you go on.
3. **Rules.** Under Notification → Rules (or Advanced Settings), turn on at
   least:
   - Storage: pool or volume degraded or crashed, drive failure, bad
     sectors, S.M.A.R.T. warnings.
   - Data scrubbing results.
   - Power: UPS on battery, and recovery after a power failure.
4. **Schedules.** Storage Manager:
   - S.M.A.R.T.: a quick test every week, an extended test every month.
   - Storage Pool → Data Scrubbing: monthly, the same rhythm as the
     vault's own scrub.
5. **Write it down.** Add a "Health and alerts" section to
   [synology/README.md](../../synology/README.md): what is scheduled, where
   alerts go, and the date of the test message.

**Done when** a DSM test message has arrived in Telegram and the README says
so.

---

## Step 1 — Bazarr

**What it does.** Fetches subtitles (Romanian, with English as the fallback)
for everything Radarr and Sonarr import, and writes the `.srt` next to the
video. Jellyfin picks it up on the next library scan.

| | |
|---|---|
| Image | `ghcr.io/home-operations/bazarr`, port 6767 |
| Config | Longhorn volume `bazarr`, 1 Gi, backed up — tier 2, like the other ARR configs |
| Media | NFS `/volume1/media` at `/media`. This is the same path Sonarr and Radarr use, so no path mappings are needed |
| Route | `bazarr.k8s.merox.dev`, internal gateway |
| Talks to | Sonarr and Radarr on port 80. Bazarr must be added to their `CiliumNetworkPolicy`, because `default-deny-lateral` blocks pod-to-pod traffic otherwise |
| Login | Forms. Bazarr's settings page shows provider passwords in clear |

### Files

- `kubernetes/apps/default/bazarr/ks.yaml`: radarr's, with `radarr` → `bazarr`.
- `app/kustomization.yaml`: `pvc.yaml` and `helmrelease.yaml`. No
  network policy, because nothing calls Bazarr. No Loki rule.
- `app/pvc.yaml`: one PVC `bazarr`, 1Gi, with both backup labels. No cache
  volume.
- `app/helmrelease.yaml`: radarr's header (`chartRef`, `install`,
  `upgrade`), then these values:

  ```yaml
  values:
    controllers:
      bazarr:
        annotations:
          reloader.stakater.com/auto: "true"
        containers:
          app:
            image:
              repository: ghcr.io/home-operations/bazarr
              tag: 1.6.2
            env:
              TZ: Europe/Bucharest
            probes:
              liveness: { enabled: true }
              readiness: { enabled: true }
            securityContext:
              allowPrivilegeEscalation: false
              readOnlyRootFilesystem: true
              capabilities: { drop: ["ALL"] }
            resources:
              requests: { cpu: 50m, memory: 256Mi }
              limits: { memory: 1Gi }
    defaultPodOptions:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        fsGroupChangePolicy: OnRootMismatch
    service:
      app:
        ports:
          http:
            port: 6767
    route:
      app:
        hostnames: ["{{ .Release.Name }}.k8s.merox.dev"]
        parentRefs:
          - name: internal
            namespace: kube-system
            sectionName: https
    persistence:
      config:
        existingClaim: bazarr
      media:
        type: nfs
        server: ${NAS_SERVER}
        path: /volume1/media
        globalMounts:
          - path: /media
      tmp:
        type: emptyDir
  ```

  If it crash-loops writing outside `/config` and `/tmp`, drop
  `readOnlyRootFilesystem` and say why in a comment.
- [default/kustomization.yaml](../../kubernetes/apps/default/kustomization.yaml):
  add `- ./bazarr/ks.yaml` under `# Media Stack`.
- [radarr](../../kubernetes/apps/default/radarr/app/networkpolicy.yaml) and
  [sonarr](../../kubernetes/apps/default/sonarr/app/networkpolicy.yaml)
  `networkpolicy.yaml`: add a second `fromEndpoints` entry,
  `app.kubernetes.io/name: bazarr`, on port 80, and mention Bazarr in their
  header comments.
- `pvs.yaml`: a `bazarr` PV, 1Gi.
- Homepage ([configmap](../../kubernetes/apps/default/homepage/app/configmap.yaml)):
  a Bazarr entry next to Radarr, with `siteMonitor`.

### Configure (UI)

1. Settings → General → Security: Forms. Put the credentials in the password
   manager.
2. Settings → Sonarr: host `sonarr.default.svc.cluster.local`, port 80, API
   key from Sonarr → Settings → General. Test. Then do the same for Radarr.
3. Settings → Languages: create a profile with Romanian, then English. Make it
   the default for series and movies, and apply it to existing items.
4. Settings → Providers: OpenSubtitles.com (free account), Titrari.ro,
   Subtitrari-noi.ro and SubsRo. These are the Romanian sources in Bazarr's
   supported list.

### Verify

- One film → Search. A `.ro.srt` appears next to the file in
  `/volume1/media/Movies/…`, and Jellyfin shows the track after a library
  scan.
- If the Sonarr or Radarr test fails with a timeout, the network policy is
  the cause: run `hubble observe --namespace default --verdict DROPPED`.

**Done when:**
- `bazarr` is bound to its own volume and has a backup in Garage.
- One film has Romanian subtitles in Jellyfin.
- DR.md lists 8 volumes.

---

## Step 2 — Paperless-ngx

**What it does.** Stores your documents. It OCRs them in Romanian, so you
can search their full text ("the contract that mentions X"), and keeps tags
and correspondents. It is meant for official papers, contracts and invoices,
which today sit unsearchable in Drive under `Personal/Acte` and
`Personal/Apartament`.

**Tier 1.** Documents are irreplaceable, so they need three copies, one
off-site, and the copies must be verified
([architecture.md](../architecture.md)). This design meets that as follows:

- **One Longhorn volume, `paperless`, holds everything:** the SQLite
  database, the search index, the originals and the archive PDFs. One
  volume means one snapshot, so the database and the files always agree.
- **The backup path is the existing one:** Longhorn → Garage (on NAS
  `backups/longhorn`) → vault → Oracle.
- **"Verified" means the restore drill below.** It passes before anything
  is deleted from Drive.
- **Why no files on NFS.** SQLite on NFS is unsafe. Splitting the database
  (on Longhorn) from the files (on NFS) would give two backups, taken at
  different times, that must still agree.

| | |
|---|---|
| Image | `ghcr.io/paperless-ngx/paperless-ngx`, port 8000 |
| Database | SQLite. It is still the default in 3.x, stored at `<PAPERLESS_DATA_DIR>/db.sqlite3`. One household needs no Postgres to run and back up |
| Broker | A Valkey sidecar in the same pod, bound to `127.0.0.1`, with no persistence. Paperless requires one for scheduled tasks. Being in the same pod, it needs no Service and no network policy |
| OCR | `ron+eng`. Romanian is not in the image, which ships eng, deu, fra, ita and spa. `PAPERLESS_OCR_LANGUAGES=ron` installs it at every start, so **the container must start as root** (the docs say this option "must not be used in rootless containers"), and Debian's mirrors must be reachable at startup. It drops to `USERMAP_UID` 1000 afterwards. This is the one exception to the non-root pattern; the namespace's PodSecurity is `privileged`, so it is allowed |
| CPU | `TASK_WORKERS=1`, `THREADS_PER_WORKER=2`, so OCR cannot take over a 3-core node |
| Size | 20 Gi. Longhorn grows it online |
| Route | `paperless.k8s.merox.dev`, internal. The phone gets there over Tailscale |
| Login | Local accounts with TOTP (Profile → Two-factor authentication). Authentik OIDC can come later; not now, because login would then depend on the VPS |

### Files

- `kubernetes/apps/default/paperless/ks.yaml`: radarr's, with
  `radarr` → `paperless`.
- `app/secret.sops.yaml`. Encrypt it with
  `sops --encrypt --in-place kubernetes/apps/default/paperless/app/secret.sops.yaml`
  (`.sops.yaml` already covers the path):

  ```yaml
  apiVersion: v1
  kind: Secret
  metadata:
    name: paperless-secret
  stringData:
    PAPERLESS_SECRET_KEY: <openssl rand -hex 50>
    PAPERLESS_ADMIN_USER: merox
    PAPERLESS_ADMIN_PASSWORD: <from the password manager>
  ```

- `app/pvc.yaml`: one PVC `paperless`, 20Gi, with both backup labels.
- `app/lokirule.yaml`: radarr's two SQLite rules (`database is locked`,
  `database disk image is malformed`) with `app=~"paperless"`. Wire it in
  with the same `configMapGenerator` as radarr's kustomization.
- `app/helmrelease.yaml`: radarr's header, then these values:

  ```yaml
  values:
    controllers:
      paperless:
        annotations:
          reloader.stakater.com/auto: "true"
        containers:
          app:
            image:
              repository: ghcr.io/paperless-ngx/paperless-ngx
              tag: 3.5.1
            env:
              PAPERLESS_URL: https://paperless.k8s.merox.dev
              PAPERLESS_TIME_ZONE: Europe/Bucharest
              PAPERLESS_REDIS: redis://localhost:6379
              PAPERLESS_DATA_DIR: /library/data
              PAPERLESS_MEDIA_ROOT: /library/media
              PAPERLESS_CONSUMPTION_DIR: /library/consume
              PAPERLESS_OCR_LANGUAGES: ron
              PAPERLESS_OCR_LANGUAGE: ron+eng
              PAPERLESS_TASK_WORKERS: "1"
              PAPERLESS_THREADS_PER_WORKER: "2"
              PAPERLESS_CONSUMER_RECURSIVE: "true"
              PAPERLESS_CONSUMER_SUBDIRS_AS_TAGS: "true"
              USERMAP_UID: "1000"
              USERMAP_GID: "1000"
            envFrom:
              - secretRef:
                  name: paperless-secret
            probes:
              liveness: { enabled: true }
              readiness: { enabled: true }
              startup:
                enabled: true
                custom: true
                spec:
                  tcpSocket: { port: 8000 }
                  periodSeconds: 10
                  failureThreshold: 60   # apt installs `ron` on every start
            resources:
              requests: { cpu: 200m, memory: 1Gi }
              limits: { memory: 3Gi }
          valkey:
            image:
              repository: docker.io/valkey/valkey
              tag: 9.2.1
            args: ["--bind", "127.0.0.1", "--save", "", "--appendonly", "no"]
            resources:
              requests: { cpu: 10m, memory: 32Mi }
              limits: { memory: 256Mi }
    service:
      app:
        ports:
          http:
            port: 8000
    route:
      app:
        hostnames: ["{{ .Release.Name }}.k8s.merox.dev"]
        parentRefs:
          - name: internal
            namespace: kube-system
            sectionName: https
    persistence:
      library:
        existingClaim: paperless
        advancedMounts:
          paperless:
            app:
              - path: /library
  ```

- `default/kustomization.yaml`: a `# Documents` section with
  `- ./paperless/ks.yaml`. The empty `# Photos` heading left over from Immich
  can go in the same commit.
- `pvs.yaml`: a `paperless` PV, 20Gi.
- Homepage: a Paperless entry.

### First run

1. In the pod log, `ron` installs, then the webserver starts. Log in, then
   turn on TOTP.
2. If Vicky gets an account, set it up now. Paperless permissions are per
   document owner, so decide the default before importing anything.
3. Try 3–4 documents by hand. Search for a Romanian word with diacritics
   that appears only inside a scan. If it is found, the OCR works.

### Migration from Drive

Each subfolder becomes a tag (`CONSUMER_SUBDIRS_AS_TAGS`). Copy the files to
a staging folder first, then fix their owner: `kubectl cp` writes as root,
and the consumer, running as 1000, could not remove the files afterwards.

```sh
P=$(kubectl -n default get pod -l app.kubernetes.io/name=paperless -o jsonpath='{.items[0].metadata.name}')
kubectl -n default cp "<Drive>/Personal/Acte" "$P:/library/staging/Acte" -c app
kubectl -n default exec "$P" -c app -- sh -c \
  'chown -R 1000:1000 /library/staging && mv /library/staging/* /library/consume/ && rmdir /library/staging'
```

Check that the document count in Paperless matches the number of files
copied. Duplicates are skipped and shown in the task list.

### Restore drill — before anything leaves Drive

After the first nightly backup that holds the imported documents:

1. Longhorn UI → Backup → `paperless` → latest → Restore, as a new volume
   named `paperless-drill`.
2. Bind it read-only to a throwaway pod:

   ```yaml
   apiVersion: v1
   kind: PersistentVolume
   metadata: { name: paperless-drill }
   spec:
     capacity: { storage: 20Gi }
     accessModes: [ReadWriteOnce]
     persistentVolumeReclaimPolicy: Retain
     storageClassName: longhorn
     claimRef: { namespace: default, name: paperless-drill }
     csi: { driver: driver.longhorn.io, fsType: ext4, volumeHandle: paperless-drill }
   ---
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata: { name: paperless-drill, namespace: default }
   spec:
     accessModes: [ReadWriteOnce]
     storageClassName: longhorn
     volumeName: paperless-drill
     resources: { requests: { storage: 20Gi } }
   ---
   apiVersion: v1
   kind: Pod
   metadata: { name: paperless-drill, namespace: default }
   spec:
     containers:
       - name: drill
         image: alpine:3
         command: ["sleep", "3600"]
         volumeMounts: [{ name: d, mountPath: /drill, readOnly: true }]
     volumes: [{ name: d, persistentVolumeClaim: { claimName: paperless-drill } }]
   ```

3. Compare with the live instance:

   ```sh
   kubectl -n default exec paperless-drill -- sh -c 'apk add -q sqlite &&
     sqlite3 /drill/data/db.sqlite3 "PRAGMA integrity_check; SELECT count(*) FROM documents_document;" &&
     find /drill/media/documents/originals -type f | wc -l'
   ```

   The check must print `ok`, and both counts must equal what the live
   instance shows.
4. Delete the pod, the PVC and the PV, then the `paperless-drill` volume in
   Longhorn.

Then decide where these documents live: Paperless, or Drive, not both
([workstations.md](../workstations.md): nothing is duplicated). The
recommendation is Paperless for scanned and official papers, and Drive for
working files.

**Done when:**
- Login with TOTP works.
- Romanian OCR finds a word inside a scan.
- `paperless` has a backup and the restore drill passed.
- DR.md lists 9 volumes.
- [architecture.md](../architecture.md)'s tier table lists Paperless
  documents as tier 1.

**Deliberately not now:**
- Postgres.
- Tika and Gotenberg. Add them only if `.docx` files start coming in.
- Email ingestion.
- Authentik in front of it.
- A consume folder on the NAS. NFS has no inotify, so it would need
  `PAPERLESS_CONSUMER_POLLING_INTERVAL`.

---

## Step 3 — Home Assistant OS on `pve-2`

**Why a VM and not the cluster:**

- Lights and automations must keep working when Kubernetes does not. This
  is the same reason `drive.merox.dev` runs on the NAS.
- Home Assistant OS is the only installation type with add-ons (Zigbee2MQTT,
  Mosquitto, Matter Server) and with backups to network storage. The
  HA docs list network storage as "only available on Home Assistant OS".
- Device discovery (mDNS, SSDP) needs to be on the LAN's layer 2. A VM on
  `vmbr0` is; a pod is not, unless it runs with `hostNetwork`.

**Why `pve-2`:**

- It has 16 GB unallocated, and its README already reserves that space for
  other VMs.
- Not `pve-1`: its QLC NVMe is already on a write-reduction budget, and HA's
  recorder writes all the time.
- Not `pve-3`: it holds PDM, and its `sda` belongs to etcd.

| | |
|---|---|
| VM | 820 `home-assistant` — 2 cores, 4 GiB, 32 GiB disk, `onboot`, QEMU guest agent on, so the NUT-driven host shutdown stops it cleanly |
| Address | `10.57.57.70`, static, set inside HA OS. Check it is free first (see below) |
| Name | `ha.merox.dev` → a pfSense host override, the tenth |
| Backups | HA's automatic backups, daily, to NAS `backups/home-assistant` over NFS. Encrypted, which is HA's default |
| Alerting | Each backup's result is pinged to healthchecks.io; a blackbox probe watches `:8123` |
| Access | LAN and Tailscale through pfSense's subnet route. No public exposure, no Nabu Casa |

### Check the address

Cilium's LB-IPAM pool is the whole `/24`
([networks.yaml](../../kubernetes/apps/kube-system/cilium/app/networks.yaml)),
and the DHCP pool is `.202–.239`. Before using `.70`, run:

```sh
kubectl get svc -A -o wide | grep 10.57.57.70   # nothing
ping -c2 10.57.57.70                             # no answer
```

Also look at pfSense → Diagnostics → ARP Table.

### Create the VM (on `pve-2`, as root)

Check which storage has 32 GiB free with `pvesm status`. The Proxmox root is
the 120 GB ADATA. If `pve-2` has no room, `pve-3`'s `local-lvm` (60 G thin)
is the fallback.

```sh
VER=<latest from https://github.com/home-assistant/operating-system/releases>
STORAGE=<from pvesm status>
cd /var/tmp
wget https://github.com/home-assistant/operating-system/releases/download/$VER/haos_ova-$VER.qcow2.xz
xz -d haos_ova-$VER.qcow2.xz
qm create 820 --name home-assistant --ostype l26 --machine q35 --bios ovmf \
  --cores 2 --cpu host --memory 4096 --balloon 0 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single \
  --efidisk0 $STORAGE:1,efitype=4m,pre-enrolled-keys=0 \
  --scsi0 $STORAGE:0,import-from=/var/tmp/haos_ova-$VER.qcow2,discard=on,ssd=1 \
  --boot order=scsi0 --agent enabled=1 --onboot 1
qm resize 820 scsi0 32G
qm start 820
rm /var/tmp/haos_ova-$VER.qcow2
```

`pre-enrolled-keys=0` matters: HA OS does not boot with Secure Boot keys
enrolled.

Set the static address from the VM's console (Proxmox → 820 → Console). The
interface name comes from `ha network info`:

```sh
ha network update <iface> --ipv4-method static --ipv4-address 10.57.57.70/24 \
  --ipv4-gateway 10.57.57.1 --ipv4-nameserver 10.57.57.1
```

Then in pfSense: Services → DNS Resolver → Host Overrides → `ha.merox.dev` →
`10.57.57.70`.

### Onboarding

1. Open `http://ha.merox.dev:8123`. Create the owner account (password
   manager), then Profile → Multi-factor authentication → TOTP.
2. Set location, time zone and units.
3. Add the devices it discovers. The integrations depend on what you have.
   - **Zigbee coordinator:** plug it into `pve-2` through a USB extension
     cable, away from USB 3 ports. Pass it through by ID with
     `qm set 820 -usb0 host=<vendor:product>` (from `lsusb`), then use ZHA
     or the Zigbee2MQTT add-on.
   - **Matter/Thread:** use the Matter Server add-on. It needs IPv6 on the
     LAN, so check pfSense first.
4. Optional: the NUT integration (host `10.57.57.254`, UPS `ups`) shows the
   UPS state in HA.

### Backups to the NAS

1. **NAS.** Create `backups/home-assistant` in File Station. Then go to
   Shared Folder → `backups` → Edit → NFS Permissions → Create, for host
   `10.57.57.70`:
   - Read/Write.
   - *Map all users to admin*.
   - Security `sys`.
   - **Asynchronous off.**
   - Mounted subfolders on.

   This is the same as `pve-3`'s rule: one rule per client, never the subnet
   ([synology/README.md → NFS](../../synology/README.md#nfs)).
2. **HA.** Settings → System → Storage → Add network storage:
   - Name `nas_backups`, usage *Backup*, type NFS.
   - Server `10.57.57.201`.
   - Remote share path `/volume1/backups/home-assistant`.
3. Settings → System → Backups → Configure:
   - Automatic, daily, finished before the vault's daily run.
   - Keep 2.
   - Locations: `nas_backups`, and *This system* for a fast local restore.
4. **Download the emergency kit.** Put the encryption key in the password
   manager. Keep encryption on: the VPS backups deliberately carry no
   secrets, and HA's backups hold tokens and device credentials, while the NAS
   landing and the vault are plaintext at rest. Add a row to README's
   secrets table:

   | Secret | Where | Losing it means |
   |---|---|---|
   | HA backup key | password manager | Every Home Assistant backup is unreadable: HA is rebuilt from scratch and every device re-paired |

5. **healthchecks.io.** Create a check `home-assistant-backup`: period 1 day,
   grace 2 h, Telegram, like the others. Put the ping URL and its `/fail`
   variant in HA's `secrets.yaml`, then add to `configuration.yaml` (via the
   File editor add-on):

   ```yaml
   rest_command:
     hc_backup_ok:
       url: !secret hc_backup_ok_url
     hc_backup_fail:
       url: !secret hc_backup_fail_url
   ```

   Then add this automation. `event.backup_automatic_backup` is the backup
   integration's event entity; its event types are `completed`,
   `in_progress` and `failed`.

   ```yaml
   alias: Backup result to healthchecks.io
   triggers:
     - trigger: state
       entity_id: event.backup_automatic_backup
   conditions:
     - condition: template
       value_template: "{{ trigger.to_state.attributes.event_type in ['completed', 'failed'] }}"
   actions:
     - action: >-
         {{ 'rest_command.hc_backup_ok'
            if trigger.to_state.attributes.event_type == 'completed'
            else 'rest_command.hc_backup_fail' }}
   ```

6. **Vault restore drill.** Only once the first backup has landed, add
   `"$POOL/backup/nas/backups/home-assistant"` to the drill loop (step 6) in
   [vault-nightly.sh](../../truenas/scripts/vault-nightly.sh), and deploy it
   as [truenas/README.md](../../truenas/README.md) describes. Before that,
   the first-of-month drill would fail on a missing path.

### Monitoring

- [scrapeconfig.yaml](../../kubernetes/apps/observability/kube-prometheus-stack/app/scrapeconfig.yaml):
  add `blackbox-home-assistant`, a copy of `blackbox-nas` with target
  `10.57.57.70:8123`.
- kube-prometheus-stack's rules: add a `home-assistant` group with
  `HomeAssistantDown: probe_success{job="blackbox-home-assistant"} == 0`,
  `for: 5m`, severity `warning`.
- Homepage: a Home Assistant entry pointing at `http://ha.merox.dev:8123`.

### If `pve-2` dies

Create VM 820 on another host with the same commands, then use onboarding →
*Restore from backup*. Take the latest file from NAS `backups/home-assistant`
(or from the vault or Oracle) and enter the key from the emergency kit. The
Zigbee stick moves with the VM.

### Docs to update

- [proxmox/pve-2/README.md](../../proxmox/pve-2/README.md): VM 820 in the
  table, the memory budget (16 + 4 GB), the rebuild above, and the shape of
  the healthcheck automation (not its URL).
- [pfsense/REINSTALL.md](../../pfsense/REINSTALL.md): ten host overrides,
  not nine.
- [synology/README.md](../../synology/README.md): `home-assistant/` in the
  `backups` row, and `10.57.57.70` as an NFS client of `backups`.
- [README.md](../../README.md): add Home Assistant OS to `pve-2`'s Hardware
  row, plus the secrets row above.
- [architecture.md](../architecture.md):
  - the backup diagram gets a producer, Home Assistant → NAS `backups/`;
  - the tier table gets HA's configuration as tier 2.

**Done when:**
- HA answers on `ha.merox.dev`.
- The devices are in.
- A backup sits in `backups/home-assistant`.
- healthchecks.io has had its first ping.
- `HomeAssistantDown` exists.
- The emergency kit is in the password manager.

---

## Closing

- [README.md](../../README.md) Services table: add Bazarr and Paperless to
  the Kubernetes list.
- Delete this plan, or mark it done with dates, once all four steps are in.
  The repo should describe what runs, not what was intended.
