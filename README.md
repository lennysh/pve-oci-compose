# pve-oci-compose

Declarative **Proxmox VE** LXC workflows driven by a **YAML** compose file: create OCI-based containers from a registry image (exact digest → vztmpl template → `pct create`), pull templates only, and refresh an existing CT’s **rootfs** from a newer image (snapshot → temp CT → `rsync`). Written in Python (`pve-oci-compose.py` + the `pve_oci_compose/` package); it drives the stock Proxmox tools (`pct`, `pvesh`) on the node.

## What ships in this repository

| Item | Purpose |
|------|--------|
| `pve-oci-compose.py` | CLI: reads `compose.yaml`, runs **plan**, **apply**, **refresh**, or **pull** |
| `pve_oci_compose/` | Implementation: compose loading/validation (`compose.py`), create (`create.py`), refresh (`refresh.py`), guest marker (`marker.py`), symlink-safe guest writes (`guestfs.py`), file injection (`inject.py`), Proxmox CLI wrapper (`pve.py`) |
| `tests/` | `pytest` suite (no Proxmox needed: workflows run against an in-memory fake) |
| `compose.example.yaml` | Copy to `compose.yaml` and edit |
| `bindep.txt` | APT package names for dependencies on Debian-based nodes |

## Requirements

Run on a **Proxmox VE** node as **root** (same host that will own the CTs / storage).

| Source | Packages / tools |
|--------|------------------|
| **Proxmox VE** (preinstalled) | `pct`, `pvesh`, `vzdump`, **`perl`** + **`PVE::Storage`**, cluster API, OCI container support (PVE 9.1+) |
| **`bindep.txt`** (install via apt) | `python3` (≥ 3.11), `python3-yaml`, `skopeo`, `rsync` |

Install the extra packages (from the directory that contains `bindep.txt`):

```bash
sudo apt-get update && sudo apt-get install -y $(awk '!/^[[:space:]]*#/ && NF {print $1}' bindep.txt)
```

## Quick start

On the node, use the repo as cloned (the `pve_oci_compose/` directory must sit next to `pve-oci-compose.py`):

```text
./pve-oci-compose.py
./pve_oci_compose/
./compose.yaml
```

Or install it (`pip install .` from the checkout, or `pipx install .`) to get a `pve-oci-compose` command on `PATH`.

### Automatic `vmid` (`next` / `auto` / `null`)

You can set **`vmid: next`**, **`vmid: auto`**, **`vmid: null`**, or **omit `vmid`**: **`apply`** asks the cluster for the next free id, creates the CT with that id, then **rewrites your compose file** so `vmid` becomes that number (so **`refresh`** and later runs use a stable id).

- **Compose writeback:** only the **`vmid:`** line under that **`services.<name>`** block is rewritten (line edit), so **comments and blank lines stay**. You must already have a **`vmid:`** key under the service (e.g. **`vmid: next`**); the service name must be a plain unquoted key matching **`^[a-zA-Z0-9_-]+$`**. Use **`--no-write-compose`** if you do not want the file touched.
- Skip rewriting: **`--no-write-compose`** or **`PVE_OCI_COMPOSE_NO_WRITE=1`**.
- **`refresh`** requires a numeric `vmid` (run **`apply`** once to pin it, or set the id yourself).

Create your compose file (start from the example):

```bash
cp compose.example.yaml compose.yaml
# edit compose.yaml: vmids, image refs, rootfs, template storage, …
```

Typical flow (multiple **`services:`** run in **YAML order**, one after another):

```bash
./pve-oci-compose.py plan
./pve-oci-compose.py apply          # create missing CTs only
./pve-oci-compose.py pull            # optional: templates only (--pull-only)
./pve-oci-compose.py refresh         # rootfs sync when image ref changed
./pve-oci-compose.py refresh --force # re-sync even if marker ref matches compose image
```

Override the compose path (`-f` / `--file`, or env **`COMPOSE_FILE`**; default **`./compose.yaml`** in the current directory):

```bash
./pve-oci-compose.py -f /path/to/compose.yaml plan
# or:  COMPOSE_FILE=/path/to/compose.yaml ./pve-oci-compose.py plan
```

Dry-run (print the underlying commands, do not execute):

```bash
./pve-oci-compose.py -n apply
./pve-oci-compose.py --dry-run refresh
```

Target a single service (by compose key or fixed **vmid**; also works with **plan** and **pull**):

```bash
./pve-oci-compose.py -f compose.yaml apply --service list-sync
./pve-oci-compose.py refresh --vmid 713
./pve-oci-compose.py apply --service traefik --vmid 710   # both must match the same service
```

## Compose file format

The file is YAML with a single top-level mapping.

- **`name`** or **`project`** (optional): informational label for humans; surfaced in **plan** output.
- **`about`** (optional): multiline string appended under **Notes** in the **composed** Proxmox CT description (see below) for services that use **`guest_ports`** or **`about`**; combined with each service’s own **`about`** (stack text first).
- **`repo`** (optional): controls the **Source** link at the bottom of composed CT descriptions. Omit or **`null`** → default [lennysh/pve-oci-compose](https://github.com/lennysh/pve-oci-compose). Set a **string** (URL) to point elsewhere (forks / internal docs). Set **`false`** to omit that footer entirely.
- **`defaults`** (optional): mapping shallow-merged into **each** service; any key on a service overrides `defaults`. Exception: **`env`** / **`environment`** mappings are **deep-merged** (service keys override `defaults` on the same variable name).
- **`services`** (required): mapping of **service name** → **service spec** (use stable names; stored inside the CT marker JSON plus the **`pve-oci-compose`** tag). **plan** / **apply** / **refresh** / **pull** run services in **YAML file order** (not alphabetical).

### Per-service fields

| Field | Required for | Meaning |
|-------|----------------|--------|
| `vmid` | all commands that touch a CT | Fixed number, or **`next`** / **`auto`** / **`null`** / omit = allocate at **apply**; **refresh** needs a number. |
| `image` or `reference` | all | OCI image reference (bare `name:tag` = Docker Hub; see **Image references and pulls**). |
| `rootfs` | **plan**, **apply**, **refresh** | e.g. `local-zfs:8` — passed to create; **pull** does not require it. |
| `template_storage` | optional | vztmpl storage id (dir / nfs / cifs) the image is pulled to; alias `storage`. Empty or omitted lets the create script auto-pick when there is exactly one suitable store. |
| `refresh_pre_backup` | optional | Pre-refresh safety: **`snapshot`** (default), **`auto`** (snapshot then **`vzdump`** on failure), **`vzdump`**, **`none`**. |
| `refresh_backup_storage` | optional | **`vzdump`** storage id for **`auto`** / **`vzdump`** (e.g. **`nfs-backups`**, **`pbs`**). Required for **`auto`** fallback when snapshots fail. |
| `refresh_vzdump_remove` | optional | Default **`false`**: pre-refresh **`vzdump`** uses **`--remove 0`** (no prune). Set **`true`** to use **`--remove 1`** so Proxmox may delete older backups per storage **`prune-backups`** when the per-CT backup limit is reached. |
| `refresh_vzdump_protected` | optional | Default **`true`**: mark pre-refresh **`vzdump`** as **`--protected 1`** so scheduled backup jobs skip them. |
| `pool` | optional | Datacenter **resource pool** id for UI grouping. Defaults to top-level **`name`** / **`project`**. Set to **`""`** or **`null`** in **`defaults`** to disable. If the pool id does not exist, **apply** / **refresh** run **`pvesh create /pools`** (opt out with **`PVE_OCI_POOL_NO_AUTOCREATE=1`**). |
| `hostname`, `net0`, `net1`, … | optional | **`pct --netN`**: any keys matching **`net[0-9]+`** are passed in numeric order. If none are set, **`net0`** defaults to `name=eth0,bridge=vmbr0,ip=dhcp` (or env **`OCI_CT_CREATE_NET0`**). |
| `node`, `memory`, `swap`, `cores`, `cpulimit`, `cpuunits`, `ostype`, `arch`, `features` | optional | Passed to **`pct create`** as the matching flags (`--memory`, `--swap`, …). **`node`** is also used as a hint when **`refresh`** cannot read **`pct config`** on this cluster member (existence via **`pvesh`**). |
| `nameserver` | optional | **`pct --nameserver`**: string (IPs separated by commas or whitespace) or YAML list → one flag per address. |
| `searchdomain` | optional | **`pct --searchdomain`**: string or YAML list (domains joined with spaces). |
| `entrypoint` | optional | **`pct --entrypoint`** (OCI / init command). |
| `env` / `environment` | optional | Same field: Docker-style **`environment`** is an alias for **`env`**. YAML **mapping** (`KEY: value`), **list** of `KEY=value` strings, a single string, or a list of one-key objects / `{name:, value:}` objects (Kubernetes-style). At **apply**, runtime env is merged in order: **(1) OCI image** vars from unpack, **(2) `defaults.env`**, **(3) service `env`** (each step overrides the same key). Written as one **`env:`** line in **`/etc/pve/lxc/<vmid>.conf`** (NUL-separated). Omit compose **`env`** entirely to keep only the image’s variables. |
| `description`, `tags` | optional | **`pct --description`** and **`pct --tags`** (UI tags string). **apply** still merges the **`pve-oci-compose`** sentinel tag afterward. |
| `guest_ports` | optional | YAML **list** documenting listener ports **inside the CT** (not Docker Compose publish maps). Each entry is either a **string** (free-form line, e.g. ``5678/tcp — n8n UI``) or a **mapping** with **`port`** (or **`port_number`**), optional **`proto`** / **`protocol`** (default **`tcp`**), and optional **`description`** / **`desc`**. **Composed Notes:** with **`guest_ports`** and/or **`about`** (service or top-level), **`description`** is merged into a Markdown-style block (stack, service, image, optional ports/notes). With **none** of those, compose still writes a **minimal** block (stack, service, image, source footer) unless you set **`description:`** alone — then that text is passed **verbatim** and post-pull metadata is not overwritten. |
| `about` | optional | Per-service multiline string merged into the **Notes** section when the rich composed description is used (after top-level **`about`**). |
| `timezone`, `password`, `ssh_public_keys` | optional | **`pct --timezone`**, **`--password`**, **`--ssh-public-keys`** (path to a **host** file; must exist when **apply** validates the service). |
| `start`, `startup`, `hookscript` | optional | **`pct --start`**, **`--startup`**, **`--hookscript`** (e.g. `local:snippets/hook.sh`). Booleans/ints follow the same rules as **`onboot`**. |
| `protection`, `ha_managed`, `ignore_unpack_errors`, `pct_debug` | optional | **`pct --protection`**, **`--ha-managed`**, **`--ignore-unpack-errors`**, **`--debug`** (`pct_debug` in YAML to avoid a generic `debug` key). |
| `cmode`, `console`, `tty`, `bwlimit` | optional | **`pct --cmode`**, **`--console`**, **`--tty`**, **`--bwlimit`**. |
| `lxc_dev` | optional | List of device specs → **`--dev0`**, **`--dev1`**, … in list order: `PATH[,gid=N][,uid=N][,mode=0660][,deny-write=1]` (see **`pct(1)`** / **`--dev[n]`**). For an Intel iGPU see [GPU passthrough](#gpu-passthrough-intel-igpu--va-api). |
| `unused_disks` | optional | List of volume specs → **`--unused0`**, … (advanced; see Proxmox docs). |
| `unprivileged`, `onboot` | optional | YAML booleans or integers; mapped to `pct` flags on create. Default **`1`** in **`compose.example.yaml`**. **`unprivileged: 0`** works despite a Proxmox OCI bug — see [Privileged containers](#privileged-containers-unprivileged-0). |
| `mounts` | optional | List of strings **`STORAGE:GiB:/absolute/path-in-CT`** or **`STORAGE:GiB:/path:extra`** where **`extra`** is comma-separated **`pct`** `mp` flags (fourth **`:`** field: the first **`:`** after the path starts **`extra`**). The path itself must not contain **`:`**. If **`extra`** does not include **`backup=`**, **`backup=1`** is appended so **vzdump** includes the volume by default; use **`…:backup=0`** to exclude. **`bind_mounts`** stay full strings (set **`backup=`** yourself if needed). |
| `bind_mounts` | optional | List of strings for host bind mounts: each entry is the full **`pct`** `mp` value (absolute **host** path, comma-separated options including **`mp=`** guest path), e.g. `/mnt/pve/nfs-media,mp=/mnt/Media01,shared=1,replicate=0,size=0T`. Passed as **`--mp-bind`** after **`mounts`** (indexes continue as **`mp0`**, **`mp1`**, …). Compose checks for `/` + `,mp=`; Proxmox still validates at **`pct create`**. |
| `lxc_config_lines` | optional | List of strings appended **after** a successful **`pct create`** into **`/etc/pve/lxc/<vmid>.conf`** (low-level **`lxc.*`** / **`lxc.mount.entry`** style lines, **`KEY: value`** or **`KEY = value`**). Separate from **`env`** (see above). No **`#` comment markers** in the conf file — Proxmox surfaces **`#` lines from `.conf` in the CT Notes UI. Only runs when **apply** actually creates the CT (not when the vmid already exists). |
| `rootfs_files` | optional | Inject files into the **guest rootfs** after **apply** (new CT) or **refresh** (when **`on_refresh: true`**). Each entry is a mapping: **`path`** (absolute guest path, e.g. **`/etc/resolv.conf`**), **`source`** (host file relative to the compose file or absolute) **or** **`content`** (inline string), optional **`mode`** (octal, default **`644`**), **`owner`** / **`group`** as **guest** uid/gid (default **`0`** = guest root; on unprivileged CTs mapped to host ids via the CT's id map, normally **`+100000`**; values **≥ 65536** are treated as already-mapped host ids for older compose files), **`on_refresh`** / **`refresh`** (default **`false`** = apply-only). Uses **`pct mount`** on a stopped CT (combined with marker write on **apply**). Writes never follow symlinks or **`..`** out of the guest tree (an image or guest that plants a symlink makes the inject fail instead of writing host files). |
| `mount_files` | optional | Same as **`rootfs_files`**, but targets a **`mounts:`** or **`bind_mounts:`** guest **`mp=`** path: **`mount:`** (guest mount point, e.g. **`/var/lib/app`**), **`path`** (relative to that mount or absolute under it), plus **`source`** / **`content`** and ownership flags. **`mounts`** volumes are written via **`pvesm path`** when needed; **bind** mounts write on the host path. Requires at least one **`mounts`** / **`bind_mounts`** entry. |

The Proxmox UI may show **`description`** as plain text; Markdown-style headings and bullets still read clearly when copy-pasted. Very long text can hit UI limits—keep secrets out of compose and out of the CT description.

**apply** and **refresh** run a second **`pct set --description`** after the template pull when the service is not “verbatim **`description:`** only” (see **`guest_ports`** row). That update adds **Image (pulled):** (resolved ref) and **Template sync:** (UTC). **`plan`** previews still reflect the compose file only, not the post-resolve ref.

See **`compose.example.yaml`**: a minimal working service plus **long commented examples** for every optional **`pct create`** field (DNS, **`net1`**, **`env`**, **`startup`** vs **`onboot`**, devices, etc.).

**Create-only (no second `pct create` on skip):** settings that only affect initial **`pct create`** or post-create updates (**`env`** merge into CT config, **`lxc_config_lines`** append, **`mounts`**, **`bind_mounts`**, **`netN`**, **`rootfs`**, **`hostname`**, **`node`**, **`memory`**, **`swap`**, **`cores`**, limits, **`ostype`**, **`arch`**, **`features`**, **`unprivileged`**, **`onboot`**, **`start`**, **`entrypoint`**, **`nameserver`**, **`searchdomain`**, **`timezone`**, **`password`**, **`ssh_public_keys`**, **`startup`**, **`hookscript`**, **`cmode`**, **`console`**, **`tty`**, **`bwlimit`**, **`protection`**, **`ha_managed`**, **`ignore_unpack_errors`**, **`pct_debug`**, **`lxc_dev`**, **`unused_disks`**, **`rootfs_files`** / **`mount_files`** without **`on_refresh`**, …) are not re-applied when **apply** finds the CT already exists. **`on_refresh`** files are injected after **refresh** **`rsync`** (or with **`refresh --force`** when the image ref already matches). **refresh** does not recreate **`mp`** volumes or rewrite that marked block. **`pool`** is different: **apply** / **refresh** still ensure pool **membership** when a pool is configured. Changing **`tags`**, **`description`**, or other host config later is normally **`pct set`** / the UI; the composed **description** can still be updated on **apply** / **refresh** when **`guest_ports`** / **`about`** warrant runtime lines (resolved image ref + template sync time). **`password`** in YAML is easy to leak via git — prefer **`pct set`** or secrets after first boot.

## Commands

| Command | Behavior |
|---------|----------|
| **plan** | No changes. Also reports **config drift**: settings the compose service declares that differ from the CT's live config (privilege, cores, memory, network keys, mounts, raw `lxc.*` lines, devices, env keys — values hidden, detached disks); refresh warns about them too. For each service: CT exists?, **`tags`** from **`pct`** / API, stored **`ref`** from the guest marker JSON (**`PVE_OCI_ROOTFS_MARKER`**), would **apply** / **refresh**? If the vmid is an **existing LXC** without compose marker/tag (e.g. OCI created outside this tool), **plan** prints a **WARNING** and **would REFUSE** for **apply** so you can verify before pulling templates. |
| **apply** | If missing, **create**, then sentinel tag **`pve-oci-compose`** + guest JSON marker (**`pct mount`** briefly on a stopped CT). **plan**/`refresh` read the JSON through **`/proc/<pid>/root`** when running, else **`pct mount`**. Before pull/create, **apply** checks **`pvesh get /cluster/resources`** so a vmid already used by a **QEMU** guest fails immediately (LXC-only **`pct config`** is not enough). An LXC may **run on another cluster node**: **`pct config`** can fail on the member where you run the script even though the guest exists; the tool then uses the API (**hosting node** from resources + **`pvesh …/lxc/<vmid>/config`**) for **tags** and still treats the vmid as taken. If the vmid is an existing LXC without a compose marker/tag, **apply** refuses (same as “not adopted”) instead of pulling then failing at **`pct create`**. Creating a new CT is **all-or-nothing**: if env merge, **`lxc_config_lines`**, the guest marker or file inject fails after **`pct create`**, the new CT is destroyed (and an auto-created pool removed) and the compose file is not touched, so re-running **apply** starts clean. The allocated vmid is written back as soon as the CT is complete. **`start: true`** is applied by **apply** itself after the marker / file inject (not via **`pct create --start`**). |
| **refresh** | Per service: if compose **`image`** ≠ guest marker **`ref`** — or the ref is the same but the tag now points at a different image on the registry (see [Image updates on the same tag](#image-updates-on-the-same-tag-digest-check)) — run rootfs replace in this order: pull the new image and build a temp CT from it **while the target keeps running** (a bad tag, unsupported image or full storage fails here with no downtime), then shut the target down, take the pre-backup (**`pct snapshot`**, optional **`vzdump`** fallback — see **`refresh_pre_backup`** / **`--pre-backup auto`**), **`rsync`** from the temp CT, inject **`on_refresh`** compose files (e.g. **`/etc/resolv.conf`**) while the rootfs is mounted, sync **`entrypoint`** on the host config, destroy temp CT, then **start** the target CT again **only if it was running before**. If anything fails after **`rsync`** began, the CT is automatically **rolled back** to the pre-refresh snapshot (when one was taken; disable with **`OCI_REFRESH_NO_AUTO_ROLLBACK=1`**) and restarted if it was running; failures before that just remove the temp CT and restart the target. Skips when ref and digest match unless **`--force`** (use **`--force`** to re-run refresh only to re-inject **`on_refresh`** files). Skips CTs with no readable marker unless **`--adopt`** (then writes marker + tag after success). **`rsync`** excludes **`mp*`** guest paths (anchored at the rootfs root) so **`--delete`** does not hit busy mountpoints. |
| **pull** | Per service: pull the image (exact digest) to template storage only; needs **`image`** / **`reference`**, not **`rootfs`**. |

### CLI options

Global options may appear **before or after** the command (`plan`, `apply`, `refresh`, `pull`), e.g. `./pve-oci-compose.py -f compose.yaml refresh --no-snapshot`.

| Option | Commands | Meaning |
|--------|----------|--------|
| `-f`, `--file PATH` | all | Compose file path. Default: **`./compose.yaml`** in the current directory, or **`$COMPOSE_FILE`** if set. |
| `-n`, `--dry-run` | apply, refresh, pull | Run read-only steps (storage choice, `:latest` resolution) and print every state-changing command (`DRY-RUN: …`) instead of running it. **plan** is always read-only. |
| `--service NAME` | plan, apply, refresh, pull | Run only the **`services:`** entry with that key (other services in the file are skipped). |
| `--vmid ID` | plan, apply, refresh, pull | Run only the service whose compose **`vmid:`** is that number (**`vmid: next`** cannot match). Fails if the id is missing or ambiguous. |
| `--no-write-compose` | apply | After **apply** with `vmid: next` / `auto` / `null`, do not rewrite the compose file with the allocated id. Same as **`PVE_OCI_COMPOSE_NO_WRITE=1`**. |
| `--adopt` | refresh | Refresh a CT that has **no readable guest marker JSON** yet (hand-created / UI OCI guest). After a successful refresh, writes the marker file and merges the **`pve-oci-compose`** sentinel tag. Does **not** make **apply** create over an unmanaged CT. |
| `--force` | refresh | Run refresh even when the stored **`ref`** in the guest marker already matches the compose **`image`**. |
| `--no-snapshot` | refresh | Skip pre-backup (`--pre-backup none`). |
| `--pre-backup MODE` | refresh | **`snapshot`** (default), **`auto`** (snapshot then **`vzdump`** on failure), **`vzdump`**, or **`none`**. |
| `--backup-storage ID` | refresh | **`vzdump`** target for **`auto`** / **`vzdump`** (overrides compose **`refresh_backup_storage`**). |
| `--allow-failed-snapshot` | refresh | Continue if pre-backup fails (default: abort). Cannot combine with **`--no-snapshot`**. |
| `-h`, `--help` | — | Print usage and exit. |

### Environment variables

| Variable | Effect |
|----------|--------|
| **`COMPOSE_FILE`** | Default compose path when **`-f`** is not passed (see above). |
| **`PVE_OCI_COMPOSE_NO_WRITE=1`** | Same as **`--no-write-compose`** (skip vmid writeback after **apply**). |
| **`PVE_OCI_ROOTFS_MARKER`** | Path inside the CT rootfs for the JSON marker (default **`/etc/pve-oci-compose.json`**). |
| **`PVE_OCI_PRIV_DUMPDIR`** | Where the temporary vzdump archive goes while converting a new CT to privileged (default **`/var/tmp/pve-oci-compose`**; removed afterwards). See [Privileged containers](#privileged-containers-unprivileged-0). |
| **`PVE_OCI_POOL_NO_AUTOCREATE=1`** | Do not auto-create missing Datacenter resource pools; pool must exist before **apply** / **refresh**. |
| **`PVE_OCI_VERBOSE=1`** | Show extra detail and the full **`pct`** / **`pvesh`** / **`skopeo`** command lines (passwords redacted). |
| **`NO_COLOR=1`** | Plain output without colours (also automatic when stdout is not a terminal). |
| **`OCI_CT_CREATE_NET0`** | Default **`pct --net0`** when compose sets no **`netN`** keys (default: `name=eth0,bridge=vmbr0,ip=dhcp`). |
| **`PVE_OCI_ARCH`** | Override the node architecture used to pick the image from a multi-arch tag (default: detected, e.g. `amd64`). |
| **`PVE_OCI_KEEP_TEMPLATES=1`** | Keep older digest-named templates of an image instead of removing them after a newer pull (see [Floating tags](#floating-tags-latest-stable--digests-and-versions)). |
| **`OCI_REFRESH_TEMP_NET0`** | Default **`pct --net0`** for the **disposable temp CT** during **refresh** (default: `name=eth0,bridge=vmbr0,ip=dhcp`). |
| **`OCI_REFRESH_NO_AUTO_ROLLBACK=1`** | On a **refresh** failure after **`rsync`** started, do **not** **`pct rollback`** automatically; leave the CT stopped and print the rollback command. |
| **`OCI_REFRESH_SHUTDOWN_TIMEOUT`** | Seconds to wait for **`pct shutdown`** on the CT being refreshed before **`pct stop`** (default **60**). Temp CT still uses **`pct stop`**. |

### Image references and pulls

- **Compose refs** may be bare (`ghcr.io/org/app:tag`) or prefixed with **`oci://`** / **`docker://`**. **refresh** also accepts a local vztmpl volume (`local:vztmpl/x.tar`) or path, which is used as-is without a registry pull.
- **Floating tags** (`latest`, `stable`, …) are resolved to an exact digest and that digest is pulled — see [Floating tags](#floating-tags-latest-stable--digests-and-versions).
- **Resolved ref in Notes:** after a successful pull, the resolved ref feeds the composed CT **description** (**Image (pulled):** + **Template sync:**) when that feature is enabled for the service.

### Validation (before **apply** / **refresh** / **pull**)

Per service, the driver checks (non-exhaustive): numeric or **`next`** **`vmid`**; **`image`** / **`reference`** present; **`rootfs`** present (except **pull**); **`ssh_public_keys`** path exists on the host when set; **`guest_ports`**, **`about`**, **`bind_mounts`**, **`lxc_config_lines`** are lists with valid shapes; each **`bind_mounts`** entry starts with **`/`** and contains **`,mp=`**; each **`lxc_config_lines`** entry looks like **`KEY: value`** (no **`[snapshots]`** sections).

## Compose marker (UI + drift + snapshots)

Guest marker JSON (default path **`/etc/pve-oci-compose.json`**, override with **`PVE_OCI_ROOTFS_MARKER`**) stores:

```json
{"service": "<compose service name>", "ref": "<image ref last applied>", "digest": "sha256:<image pulled for this platform>",
 "platform": "linux/amd64", "index_digest": "sha256:<multi-arch index the tag pointed at>", "version": "<if known>"}
```

- **`pct rollback`** restores that file with rootfs — **`plan`**, **`--force`**, and drift checks follow the rolled-back tree.
- Host tag **`pve-oci-compose`** is a short UI hint; drift uses the **guest JSON**, not tags alone. It is read from the host: **running** CTs through **`/proc/<pid>/root`** (no shell or **`cat`** needed in the image, so distroless images work), **stopped** CTs with a brief **`pct mount`**.
- The marker is written while the rootfs is mounted (after create, and after the **refresh** **`rsync`**), never by following symlinks inside the guest.
- **plan** warns if marker **`service`** ≠ compose service key for that **`vmid`**.

### Floating tags (`latest`, `stable`, …): digests and versions

Leave the compose file on `latest` / `stable` / `1` / `edge` — it works the same every time:

- **The digest decides what runs.** The ref is resolved once, and exactly that image is copied to template storage (`skopeo copy repo@sha256:…`). For a multi-arch tag this is the entry for the node's platform (`linux/amd64`), so the right architecture is always pulled — and a rebuild of only other architectures (e.g. arm64) is **not** treated as an update. An image with no variant for the node (e.g. arm64-only) is refused before anything is touched: `… has no linux/amd64 image (offered: linux/arm64)`. Proxmox's own `oci-registry-pull` only accepts `name:tag` (it would re-resolve the tag), so the tool copies by digest itself; any template storage that can hold OCI images is a dir / nfs / cifs store with a host path.
- **Templates are named by digest**: `frigate_stable_sha256-d1a3e0008557bb3f.tar`. An existing file is therefore always the right image (reused as-is); after a newer pull, older `…_sha256-*.tar` files of the same image + tag that this tool created are removed (containers never need their template after create; files with other names are never touched; `PVE_OCI_KEEP_TEMPLATES=1` keeps them).
- **The version is for humans only, and never guessed.** It comes from, in order: the compose tag itself when it looks like a version (`1.2.3`); Docker Hub's tag list (tags + digests in one request — all aliases of the digest); the image's `org.opencontainers.image.version` label when it looks like a version; digest-verified checks of the newest plain release tags (up to 5 requests; every tag for repos with ≤ 30 tags). A digest match is proof; no match means *unknown* and only the digest is shown.
- The version and digest appear in the run header (`stable: 0.17.1 → 0.18.3`), in `plan` (`registry now: 0.18.3 (verified tag) · CT has 0.17.1`), in the guest marker, and in the CT notes (**Image**, **Version**, **Also tagged**, **Digest**).

### Image updates on the same tag (digest check)

Tags like **`:latest`**, **`:stable`** or **`:1.27`** can point at a new image without the compose file changing. When the compose **`image`** equals the marker **`ref`**, **plan** and **refresh** ask the registry for the tag's current digest (`skopeo inspect --raw`: one manifest request, no layer download) and compare it with the marker **`digest`**:

| Situation | **refresh** |
|-----------|-------------|
| image for the node's platform differs | refreshes (`tag … was updated on the registry (old → new)`) |
| tag moved but only other architectures changed | skips (`image unchanged for linux/amd64`) |
| tag no longer offers the node's platform | skips with a warning |
| digest matches | skips |
| marker has no **`digest`** (written by an older version) | skips with a hint — run **`refresh --force`** once to record it |
| marker has an index **`digest`** but no **`platform`** (written by the previous version) | compared correctly by looking up that index's entry for the node's platform — no extra refresh |
| registry unreachable / rate-limited | skips with a warning |
| compose pins a digest (`name@sha256:…`) or a local template | never queries the registry |

Each **plan** / **refresh** therefore makes one registry request per managed service with a tag ref. Docker Hub counts manifest requests against its pull rate limit (lower for anonymous clients); if you run it often or have many services, give **`skopeo`** registry credentials on the node (e.g. **`skopeo login docker.io`**).

## Operational notes

- **Post-create env (layer order):** **(1)** OCI image vars from unpack, **(2)** **`defaults.env`**, **(3)** service **`env`** — later layers override the same key. The tool removes old **`env:`** / **`lxc.environment.runtime:`** lines and writes one **`env:`** line (NUL-separated). Do not put **`#` comments** in **`/etc/pve/lxc/*.conf`** for compose markers; Proxmox shows **`#` lines in the CT Notes field.
- **Failed create:** if **`pct create`** or any step before the guest marker fails, the new CT is removed, and a resource pool is dropped only if this run auto-created it.
- **Interruptions:** Ctrl-C, **`SIGTERM`** and **`SIGHUP`** (e.g. the SSH session dropping) run the same cleanup as any other failure: the temp CT is removed, a half-done **refresh** is rolled back to its snapshot, and a CT this run stopped is started again; a half-created CT from **apply** is removed. Only a hard kill (**`kill -9`**, power loss) skips cleanup — temp CTs carry the tag **`pve-oci-compose-temp`**, and **plan** / **refresh** warn about leftovers with the **`pct destroy`** command (they are never deleted automatically, since a concurrent refresh may be using one). For long refreshes over SSH, running inside **`tmux`** / **`screen`** avoids the interruption altogether.
- **Unmanaged CTs:** LXC exists but no marker/tag → **plan** warns, **apply** refuses, **refresh** skips (or **`--adopt`** once you align the CT with compose).
- **Log style:** each **apply** / **refresh** / **pull** prints a header (service, CT, old → new image and why), numbered steps with their duration, and a summary with total time, **downtime** (shutdown → start), backup / rollback hint and what was cleaned up. Services with nothing to do get one dimmed line. On an interactive terminal the running step shows a spinner and a live timer; in logs / cron the layout is the same without the animation. Output from **`pct`** / **`rsync`** is captured (shown if a step fails); **`PVE_OCI_VERBOSE=1`** turns the spinner off, streams that output and prints the full commands (passwords redacted). Example:

  ```text
  ━━ app · CT 228 · refresh ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     ghcr.io/antimatterchat/antimatter
     sha-b723ce8 → sha-2179a47   (image ref changed)

   [1/5] Pull image + build temp CT 142         ✓  1m 12s
   [2/5] Shut down CT 228                       ✓      4s
         ── downtime starts ──
   [3/5] Backup: vzdump → nfs-backups           ✓  2m 03s
   [4/5] Sync rootfs (rsync)                    ✓     38s
         6 files injected (/antimatter/config/.keep, /antimatter/data/.keep, +4 more)
   [5/5] Apply config + start CT 228            ✓      3s
         env rebuilt: new image env + compose env

   ✓ Refreshed in 3m 59s · downtime 2m 48s
     backup   nfs-backups (vzdump, protected)
     temp CT 142 removed
  ```
- **OCI pull “Waiting for pull task …”** polls `pvesh get /nodes/<node>/tasks/<UPID>/status`. UPIDs contain colons—the tool **URL-encodes** the UPID for that path and **retries** with the raw UPID if the first response is empty. If a pull still hangs after the task logged OK in the UI, check the node name (**`pvecm nodename`**) and the task log.
- **Entrypoint**: **`pct` `entrypoint`** lives in **`/etc/pve/lxc/<vmid>.conf`**, not in the root disk. After **`refresh`**, that value is synced from the temp CT built from the new image (or **`--delete entrypoint`** if the new template has none). The CT's **`env`** is rebuilt the same way: new image env, then **`defaults.env`**, then service **`env`** (env set by hand in the UI is replaced). Other config keys (**`ostype`**, **`features`**, …) stay as they were.
- **Why a scratch CT for refresh:** Proxmox turns an OCI template into a runnable root tree via **`pct create`** (unpack + metadata). There is no supported one-step “re-unpack this vztmpl **onto** an existing CT’s root volume in place.” Alternatives would be hand-unpacking the **`.tar`** to a directory and **`rsync`** (still scratch space + you must mirror whatever **`pct create`** does), or a second volume you swap in (**ZFS** dataset replace, etc.)—more moving parts. The temp VMID is only a **read source** for **`rsync`** and is destroyed afterwards (also on failure).
- **Stateful data**: keep long-lived data on **`mp`** volumes or bind mounts, not only on rootfs—**refresh** replaces the root tree (see **Snapshots / backups** below).
- **Snapshots / backups**: refresh pre-backup uses **`pct snapshot`** by default; set **`refresh_pre_backup: auto`** and **`refresh_backup_storage`** (or **`--pre-backup auto --backup-storage …`**) to **`vzdump`** when snapshots fail. Pre-refresh **vzdump** notes are **`{hostname} - pve-oci-compose-pre-refresh`**. By default compose uses **`--remove 0`** and **`--prune-backups keep-all=1`** (no prune). **Proxmox still enforces the storage “Max Backups” per guest**: with **`--remove 0`**, a new dump **cannot start** when that limit is full — it will not delete old backups to make room. Use **`refresh_pre_backup: snapshot`** or **`auto`** (local snapshot, no backup-storage quota), a **`refresh_backup_storage`** with a higher limit for pre-refresh only, raise **Max Backups** on the store, delete an old backup manually, or set **`refresh_vzdump_remove: true`** to allow prune for that job only. Pre-refresh dumps are **`--protected 1`** by default ( **`refresh_vzdump_protected: false`** to disable).
- **Short image names**: bare refs like **`traefik:v3.7.3`** are expanded to **`docker.io/library/traefik:v3.7.3`** before the pull / skopeo (same rules as Docker Hub). Use a full registry path (**`ghcr.io/…`**, **`docker.io/…`**) when the image is not on Docker Hub.
- **Clusters**: run **refresh** on the node that owns the CT (**`pct mount`** / **`rsync`** need local storage). If you run it elsewhere, the driver resolves the guest via the API (and **`node:`** in compose) and errors with the hosting node name instead of “vmid does not exist.”

## Privileged containers (`unprivileged: 0`)

Supported, with an automatic workaround for a Proxmox bug.

**The bug:** `pct create … --unprivileged 0` from an OCI image fails with `setgid(0): Invalid argument` (`pve-container` 6.1.x and earlier). In **`restore_oci_archive()`**, Proxmox always unpacks the OCI layers inside a user namespace (**`run_in_userns()`**); for a privileged CT the id map is empty, so the namespace has no valid ids and the very first `setgid(0)` fails — before any file is extracted. It is not about the uids/gids in the image, so changing the image cannot avoid it. Classic tar templates and backups do not take this code path.

**What the tool does** (`apply`, and the temp CT of a **refresh** when the target is privileged):

1. Try the privileged `pct create` directly. When Proxmox ships the fix this simply succeeds and nothing else happens.
2. On that specific error: create the CT **unprivileged** (Proxmox unpacks the image and derives `entrypoint`, `cmode`, `env`, `host-managed` networking, `lxc.init.*`, … as usual).
3. **`vzdump --mode stop`** to a local temp dir — vzdump archives an unprivileged CT from inside its id mapping, so the archive holds normal 0–65535 ids.
4. **`pct restore --force --unprivileged 0`** with only the volume specs (`rootfs`, `mpN`) re-passed, so everything Proxmox derived from the image is kept as-is (re-passing e.g. `net0` would drop `host-managed=1` and change the MAC). `protection` / `ha_managed` are applied by this restore (a protected CT could not be overwritten). Mount-point volumes are recreated and their contents carried over; bind mounts are kept (their host files are not touched — set host ownership yourself).
5. The temp archive is deleted; any failure removes the half-built CT like every other create failure.

Cost: one extra copy of the (fresh) rootfs — about 20–30 s for a small image on ZFS. For **refresh** this happens while the target is still running, so it adds no downtime. Temp archives go to **`PVE_OCI_PRIV_DUMPDIR`** (default **`/var/tmp/pve-oci-compose`**); it needs room for one compressed rootfs.

**Upstream status:** fixed in a [pve-devel patch (Nov 2025)](https://lore.proxmox.com/pve-devel/20251125141922.165771-1-f.schauer@proxmox.com/), not yet in released packages as of `pve-container` 6.1.24 ([forum report](https://forum.proxmox.com/threads/proxmox-virtual-environment-9-1-available.176255/post-818600), [independent analysis](https://github.com/bpg/terraform-provider-proxmox/issues/2513)). No change is needed here when it lands — step 1 starts succeeding.

**Existing unprivileged CTs** are not converted by changing `unprivileged:` in compose (create-only setting, like Proxmox itself). To switch one, recreate it, or convert it once by hand with the same vzdump → `pct restore --unprivileged 0` sequence.

## GPU passthrough (Intel iGPU / VA-API)

Hardware video decode/encode (VA-API / Quick Sync) needs the host's render node **`/dev/dri/renderD128`** inside the CT, owned by a group the **app's user** belongs to. Proxmox's native device passthrough (**`devN`**, compose **`lxc_dev`**) does this in one line — no `lxc.cgroup2.devices.allow` or `lxc.mount.entry` lines needed. Tested on `lcspveh03` (Intel UHD 630) with an **unprivileged** Debian 13 CT: a non-root user in the CT's `render` group ran `vainfo` successfully and the Intel iHD driver listed its VA-API profiles.

**The GID is per container — never copy it.** `gid=` in a `devN` spec is the group **inside the CT** the device node gets. Every image numbers its `render` group differently, and none of them has to match the host:

| Where | `render` GID |
|-------|--------------|
| Host `lcspveh03` (`/dev/dri/renderD128`) | 104 |
| Debian 13 test CT | 992 |
| Plex (CT 131) | 107 |
| Jellyfin (CT 138) | 108 |

These are examples only — look the value up for each CT.

### 1. Find the CT's `render` GID

With the CT running:

```bash
pct exec <vmid> -- getent group render          # e.g.  render:x:108:jellyfin   → GID 108
```

Many OCI images have no `getent` (or no shell at all). Read the CT's group file from the host instead — works for any image:

```bash
grep '^render:' /proc/$(lxc-info -n <vmid> -p -H)/root/etc/group
```

For a CT that does not exist yet: create it first (without the device), look the GID up, then add the device (step 2). **No `render` group in the image?** Pick a GID (e.g. one not used in the CT's `/etc/group`), use it for the device, and add the app's user to that numeric group (step 3).

### 2. Give the CT the device

Compose (applied when **apply** creates the CT):

```yaml
    lxc_dev:
      - "/dev/dri/renderD128,gid=108"   # 108 = this CT's render GID from step 1
```

`lxc_dev` is **create-only** (like most settings). For an existing CT, set it with Proxmox and keep compose in sync — `plan` reports a mismatch as config drift:

```bash
pct set <vmid> --dev0 /dev/dri/renderD128,gid=108
pct reboot <vmid>        # if the CT is running and /dev/dri/renderD128 does not show up inside it yet
```

### 3. Make sure the app's user is in that group

- **App runs as root** inside the CT: nothing to do.
- **App runs as its own user** (most images): that user needs the group. Many images handle it if the GID matches an existing group the user is already in (e.g. Jellyfin's `jellyfin` user is a member of `render`). Otherwise add it at startup. For **linuxserver.io-style** images (s6 init, user **`abc`**), an init script injected with **`rootfs_files`** does it — it reads the GID from the device itself, so it keeps working if the GID changes (from `stacks/compose-media-tools.yaml`, Tdarr):

  ```yaml
      rootfs_files:
        - path: /custom-cont-init.d/10-render-group
          mode: "755"
          on_refresh: true          # rootfs is replaced on refresh — re-inject every time
          content: |
            #!/usr/bin/with-contenv bash
            set -e
            render_gid="$(stat -c '%g' /dev/dri/renderD128)"
            if ! getent group "$render_gid" >/dev/null; then
              groupadd --gid "$render_gid" "app-render-$render_gid"
            fi
            render_group="$(getent group "$render_gid" | cut -d: -f1)"
            usermod --append --groups "$render_group" abc
  ```

  Other images: check their docs for a supplementary-group option (e.g. a `PGID`-style env var or a group list) — the user must end up in the device's numeric group.

### 4. Verify

```bash
pct exec <vmid> -- ls -ln /dev/dri                  # renderD128 owned by the GID from step 1
pct exec <vmid> -- id <app-user>                    # that GID is in the user's groups
pct exec <vmid> -- su -s /bin/sh <app-user> -c 'vainfo --display drm --device /dev/dri/renderD128'
```

`vainfo` (package `vainfo` / `libva-utils`) is not in most app images; if it is missing, check the app's own hardware-acceleration test or logs instead.

### Notes

- Only **`renderD128`** is needed for VA-API / Quick Sync. Pass **`/dev/dri/cardN`** too only if an app explicitly requires it (check the host's `ls -l /dev/dri` — the card number differs between hosts).
- Plex and Jellyfin here are **privileged** CTs that bind-mount all of `/dev/dri` with `lxc.mount.entry`. That still works; `devN` works for privileged CTs too. Switching an existing CT to unprivileged is not a setting toggle (`unprivileged` is create-only) — recreate it, then follow the steps above.

## Help

```bash
./pve-oci-compose.py --help    # options; the compose schema is documented above
```
