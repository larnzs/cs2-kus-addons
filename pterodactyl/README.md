# FragCity Pterodactyl addon payload and new-server provisioning

This integration connects the existing “Update CS2 Addons” GitHub Actions workflow to servers using the custom K4ryuu/FragCity CS2 Egg. The Git checkout and updater credentials are never mounted into customer containers. The one-time baseline prevents automatic new-server provisioning actions (Mount attachment, per-server Startup modification, and first-sync registration) from being applied retroactively to servers that already existed. It does not exclude those servers from the separate custom-CFG hostname reconciliation: every installed, runnable server matching the configured Egg and Node is checked for its Panel Server Name in the mode-specific CFGs.

## Independent platform backup

The separate [Backuper module](backuper/README.md) creates scheduled, verified backups of MariaDB (Paymenter, Pterodactyl Panel and GLOBAL databases), Redis, website files, system configuration and the host-side Provisioner checkout. Install it independently with:

    sudo bash pterodactyl/backuper/install.sh

It uses its own daily systemd timer and does not alter the existing addon Provisioner or payload-sync timers. The host publisher fast-forwards the complete checkout, so the Backuper script itself is automatically updated with the repository. The Backuper coordinates with the publisher using the existing Git lock to avoid archiving a checkout during an update. Keep the full VMware clone as the complete-machine recovery image; see the Backuper README for included/excluded paths and off-host storage guidance.

## Architecture at a glance

1. The existing GitHub Actions workflow remains the only source of truth for plugin updates on integration/kus-monorepo.
2. sync-addon-payload-host.sh fetches the branch and publishes an immutable deployable snapshot and inventory under /var/lib/pterodactyl/mounts/fragcity-addon-payload. It excludes only the seven exact K4ryuu-owned runtime paths listed below; every other repository file remains in the payload. Its systemd timer runs every five minutes.
3. One read-only Pterodactyl Mount exposes that host directory to eligible containers at /home/container/egg/fragcity-payload.
4. provision-addon-servers.php --watch is invoked by a systemd timer every 10 seconds. Each pass reconciles custom CFG hostnames for every eligible installed server, then provisions only servers created after the immutable baseline that match the Mount's single Egg and Node and have finished installation.
5. The tracked [modified FragCity Egg export](egg-kitsune-lab-c-s2-go--k4ryuu-m-o-d-i-f-i-e-d.json) includes the sync call in the Egg-level Startup template for new servers. The host-side provisioner also ensures eligible stopped server records have the prefix when it processes them; it recognizes an existing prefix and does not duplicate it.
6. If a Docker container already exists and is stopped, the provisioner verifies its exact name, image, and /home/container volume mapping, then runs docker rm <container-id> without -v so the next Panel start creates a fresh container with the Mount. It never removes the server's volume. A running container is never stopped or recreated; it can only be adopted for a first-start race after the existing read-only payload Mount, matching P_SERVER_UUID, and saved startup hook are verified.
7. At the next normal start, the Egg startup hook calls `sync-addon-payload-container.sh` before CS2. The script validates `P_SERVER_UUID` and reads the complete `.fragcity-game-files-v1.list` inventory. A new volume with a registered `mode=pending` marker receives every deployable file under `game/` on its first sync, including configs, `plugins/disabled/`, platform overlays and both `subscribed_*_ids.txt` files. Only the seven explicit K4ryuu runtime paths below are filtered. The synchronizer verifies every copied file with SHA-256 and records `mode=completed`. On every later startup, all repository-managed files are updated from the current published revision again, including every CFG, CounterStrikeSharp config, `gamemodes_server.txt`, mapcycle file and subscribed-ID file. The first-sync marker tracks registration and completion only; it does not protect any config path from overwrite or stale cleanup.

The host installer and Provisioner publish a one-way SHA-256 hash registry of the baseline UUIDs through the read-only Mount; raw server UUIDs are not exposed in that registry. If a server starts before the periodic Provisioner has registered it, the startup script recognizes the UUID as absent from the baseline and waits up to 90 seconds for the matching pending state file. The Provisioner can adopt an already-running server only after validating the exact read-only payload Mount, the matching `P_SERVER_UUID`, and the saved startup hook; it does not stop or replace that running container. If the marker is created during the wait, the first full payload sync proceeds on that very startup. If registration does not complete before timeout, synchronization fails closed and CS2 is not launched. Legacy volumes whose UUIDs are in the baseline and lack a state marker also receive the current repository-managed configs on every startup; the missing marker does not create a config-preservation exception. The monitoring tools show baseline membership, processed UUID markers, and per-volume first-sync state so that a new, unregistered server is visible rather than silently classed as legacy.

## Per-server custom CFG rendering from Panel Server Name

The 37 active, root-level custom_*.cfg files are maintained as templates in pterodactyl/custom-cfg/; they are no longer shipped as static customer CFG files under game/csgo/cfg/. The host-side PHP provisioner renders them into each eligible server's own UUID-bound volume at:

    /var/lib/pterodactyl/volumes/<server-uuid>/game/csgo/cfg/

The provisioner reads the server's actual servers.name value from the Pterodactyl Panel database (Server->name) — the same Change Server Details → Server Name value shown in the Panel. It does not infer the name from a Docker container name; Wings identifies the container by UUID, while the Panel Server Name is the customer-facing name that becomes the game hostname.

The existing fragcity-addon-provision.timer runs the provisioner every 10 seconds. Each pass reconciles every installed, runnable server matching the one configured FragCity Egg and Node, including baseline/legacy servers and servers already provisioned. A Panel Server Name change is therefore reflected in all mode-specific custom CFGs on the next pass, without restarting the container. A one-shot manual run is also available:

    cd /opt/fragcity/cs2-kus-addons || exit 1
    php pterodactyl/provision-addon-servers.php --sync-custom-cfgs
    # Or limit the operation to one eligible server:
    php pterodactyl/provision-addon-servers.php --sync-custom-cfgs --server '<server-uuid>'

Only the active hostname directive is changed. Existing sv_tags, sv_minrate, sv_maxrate, server graphics, and all other lines in an already-present per-server custom CFG are preserved. If a custom CFG is missing, the provisioner creates it from the checked-in template and substitutes the Panel Server Name. It writes only when the rendered hostname differs, uses an atomic replacement, preserves file ownership/permissions, refuses symlinks, and never deletes files. The rendered hostname format is `<Panel Server Name> - <game-mode emoji>` (for example, `FragCity Surf - 🏄`). No `Mode :` label or pipe separator is added. Every active template has an explicit emoji mapping; adding a template without a mapping fails closed rather than publishing a text fallback. Emoji are stored as actual Unicode characters in UTF-8, not visible `U+...` or escaped-code-point text. Text-default symbols that need emoji styling include the Unicode emoji-presentation selector (U+FE0F).

The selected symbols are common Unicode emoji, but their final artwork and color are rendered by each player's Steam/CS2 client and its installed fonts. The server cannot force a client-side font to support a glyph, so color rendering cannot be guaranteed on every operating system/client build; the live server-browser check remains the final compatibility test.

The files game/csgo/cfg/SharpTimer/custom_exec.cfg, custom_rush.cfg.txt, and custom_valve-rush.cfg.txt are intentionally not part of this hostname-template set: the SharpTimer file is a plugin-specific custom exec file, while the .cfg.txt Rush files are text placeholders rather than active custom_*.cfg files.

## Egg startup hook (important)

The tracked export [egg-kitsune-lab-c-s2-go--k4ryuu-m-o-d-i-f-i-e-d.json](egg-kitsune-lab-c-s2-go--k4ryuu-m-o-d-i-f-i-e-d.json) is based on K4ryuu's current Go Egg export, with the FragCity sync hook added at the beginning of its `startup` template. Its startup begins exactly with:

```bash
bash /home/container/egg/fragcity-payload/sync-addon-payload-container.sh &&
```

For the live Panel, edit the existing custom FragCity/K4ryuu Egg's Startup command so this prefix appears once before the existing `./game/cs2.sh ...` command. Do not blindly import this export as a replacement if your current Egg has additional local changes; compare its variables/configuration first. The Go Egg runs the expanded startup command through `/bin/sh -c`, so the prefix launches the Bash synchronizer and only proceeds to CS2 if sync succeeds.

**Important:** changing the Egg's Startup template affects newly created servers; a server already created keeps its saved startup command. For an already-created server, the host provisioner must still attach/confirm the Mount and add the prefix to that server record, or the server-specific startup must be updated separately. A manually attached Mount without the prefix only exposes the files; it does not execute the synchronizer. The existing provisioner checks for the exact prefix and will not add it twice.

The host's volume path contains each server UUID, for example /var/lib/pterodactyl/volumes/<server-uuid>. Inside that container, /home/container is already bound to that exact volume. The container sync script writes every repository-relative path beneath /home/container/game/ and does not hardcode any host volume UUID.

## Visible XFCE status window and one-time automated bootstrap

The system services are intentionally headless: systemd cannot safely create an interactive GUI window from a recurring oneshot service. The installer therefore installs a read-only dashboard script and an XFCE autostart entry. The redesigned live monitor is organized into Host Health, Service Health, Automation/Publish Status, Active Mounted Servers, Network Snapshot, and Latest Automation Events. It refreshes host/service data every five seconds and rechecks the more expensive Panel/Docker Mount inventory every fifteen seconds. The Active Mounted count is intentionally strict: a server counts only when its Docker container is `RUNNING` and `docker inspect` confirms the expected FragCity source and target with read-only mode; a Panel assignment alone is not treated as an active mount. The dashboard shows the published payload/source revisions, marker consistency, timer next/last trigger times, baseline and processed-marker counts, real Docker-mounted server rows, host CPU load/RAM/swap/disk, service active/boot states, IP addresses, game UDP listeners, and the latest publisher/provisioner events. The mount inventory is root-only because it reads Panel's database and Docker metadata; if XFCE is running as a non-root user, the terminal may prompt for sudo authentication when opening the monitor. The root-owned payload publisher also updates `/usr/local/libexec/fragcity-status-dashboard.sh` from this branch after checking the new script's Bash syntax. The update is written atomically; an already-open dashboard detects its checksum changing and re-execs the new version, so UI changes arrive live without rerunning the installer or opening another window. This dashboard updater changes only the host-side status script, never game-server volumes.

For the first automated setup, if a specific server has already been created and should be handled by the watcher, pass its UUID as the one-time baseline exclusion. All other currently eligible servers are recorded in the baseline and excluded from automatic new-server provisioning. They can still be included in the watcher's custom CFG hostname reconciliation; the baseline does not suppress that separate per-server CFG operation. The excluded UUID must genuinely match the configured Mount's Egg and Node; otherwise baseline initialization fails without creating the baseline.

Example for a deliberately selected new/test server:

```bash
cd /opt/fragcity/cs2-kus-addons || exit 1
NEW_SERVER_UUID='replace-with-the-new-server-uuid'
FRAGCITY_BASELINE_EXCLUDE_UUID="$NEW_SERVER_UUID" \
FRAGCITY_ENABLE_TIMERS=1 \
bash pterodactyl/install-host-services.sh
```

Use the exclusion only while the baseline file does not yet exist. An existing baseline is never overwritten, and an exclusion is refused if a baseline already exists. With `FRAGCITY_ENABLE_TIMERS=1`, the installer first runs the payload publisher, enables both timers, then triggers one immediate watcher pass. A server that is still installing is deferred and retried by the provisioner timer. A running container is adopted only when the saved Startup command already begins with the expected FragCity sync hook and Docker inspection confirms the exact read-only payload Mount and matching P_SERVER_UUID; otherwise that server is deferred without stopping or recreating its container. The dashboard is installed under `/usr/local/libexec/fragcity-status-dashboard.sh`; the XFCE autostart entry is `/etc/xdg/autostart/fragcity-systemd-status.desktop`. If XFCE is already logged in, the new window appears at the next graphical login; the dashboard can also be launched from an existing XFCE terminal.


### Clickable terminal control center (no separate dashboard window required)

The folder also contains a click-to-open XFCE launcher, FragCity-Control-Center.desktop, and its interactive manager, fragcity-manager.sh. This is the Linux equivalent of opening a small .exe-style utility: the launcher opens one terminal window and the manager keeps its menu in that same window. A .so is a shared library format, not the right format for this task.

The current menu has a separate details page for each major host component: Docker and its containers; Wings and its configuration; CS2Node and shared game files; PHP CLI/PHP-FPM; Nginx and HTTP listeners/config validation; the Pterodactyl Panel and queue worker; MariaDB; and Redis. The Control Center home screen also shows active/ON-OFF and enabled-at-boot states for core host services, plus a read-only inventory of every server eligible for the configured Mount. Each eligible server row separates the Panel Mount relation (ON/OFF) from the actual Docker container Mount (ON/OFF/PENDING/UNKNOWN), and shows provisioning-marker and startup-prefix state. PENDING means no UUID-named container exists yet; it is not reported as a confirmed Docker Mount. This inventory refreshes at most every 15 seconds to keep the two-second menu auto-update responsive without repeatedly querying the Panel database and Docker daemon. Each page shows the relevant systemd state, ON/OFF status, runtime/version or configuration checks, listeners or container/process details where relevant, and recent logs. There is also an all-services summary and a host resource page for RAM, storage, kernel and network interfaces.

The control center can:
- Toggle the payload auto-sync timer ON/OFF and persist that choice across reboots.
- Toggle the new-server provisioner timer ON/OFF. Turning it off pauses future automatic provisioning; it does not detach Mounts already assigned to servers.
- Run a payload refresh now, including fetching the newest branch and updating the host-side dashboard.
- From the CS2Node detail page, trigger a one-shot SteamCMD App ID 730 validation/update. The manager backs up `/etc/cs2node/config.json`, temporarily sets `modules.vpksync.validate=true`, restarts `cs2node.service`, waits for the `vpksync up` log to confirm the module loaded the override, then restores the original config file and metadata. The daemon's existing first update pass runs `app_update 730 validate`; if the build changes, its normal shared-file push and configured server-restart policy apply. The action requires typing `VALIDATE` and refuses to run if `cs2node.service` or `vpksync` is not active.
- Trigger one provisioning pass (requires typing YES because it may modify eligible stopped servers).
- Open the emergency plugin-conflict control from menu option `C`. It provides an explicit disable/restore toggle across local UUID-named CS2 containers.
- Open a **Full First Install / Reinstall / Repair** wizard from menu option `I`. First-install mode can turn both timers on or keep the current timer settings unchanged (on a fresh setup, that leaves them off); it may optionally exclude one eligible server while creating a baseline that does not yet exist. Reinstall mode refreshes the service-unit/dashboard/autostart files and preserves each timer's existing enable/disable state.
- The wizard asks for an explicit `INSTALL` or `REINSTALL` confirmation. It does not delete the baseline, Mount relations, Docker volumes, or game-server data. If an existing baseline is present, it is never regenerated by this flow.
- Open the live dashboard in the same terminal, show recent logs, follow both services' logs, and show the next scheduled runs.

The manager requests root privileges with sudo when launched as a normal desktop user. To open it from Thunar/File Manager, allow launching the .desktop file once if XFCE asks or displays it as a text file, then double-click FragCity-Control-Center.desktop. The launcher expects this checkout path: /opt/fragcity/cs2-kus-addons.

The control center checks its own script for a newer version while waiting at the menu. When the payload-sync service fast-forwards this checkout, the open manager reloads the updated menu without needing to close and reopen the terminal. The manager's live update and the dashboard updater change only host-side control scripts; they do not change existing game-server volumes by themselves. The terminal dashboard presents a top-level system posture, resource capacity, service active/boot policy, payload revision and baseline health, mounted/running server tables, first-install attention rows, network listeners and latest automation events. It refreshes the host view every few seconds and performs the read-only Panel/Docker Mount scan on its own slower interval.

## Emergency plugin-conflict toggle (Control Center option C)

This is a separate, manually-triggered crisis control. It does not change the normal Provisioner, the payload publisher, the Egg definition, or any plugin source/binary.

When **DISABLE PLUGINS** is confirmed, the helper enumerates local Docker containers whose names are canonical Pterodactyl UUIDs, verifies that each exact container maps `/home/container` to its matching UUID volume, and matches that UUID to a Panel server record. It targets CS2 volumes that contain `game/csgo/addons` (or the already-disabled directory) or whose server-specific Startup Command contains the FragCity payload-sync hook. For every target:

1. It removes only the exact leading `bash /home/container/egg/fragcity-payload/sync-addon-payload-container.sh && ` prefix from that server's saved `servers.startup` value. It does not edit the Egg's default Startup Command.
2. It renames `game/csgo/addons` to `game/csgo/DISABLED_addons`. This is a directory rename only; all nested plugin files remain in place.

The helper serializes with the existing Provisioner lock and takes the payload `.sync.lock` exclusively while applying the change, so a payload sync already in progress cannot race the rename. It never removes files, runs `docker rm`, stops/restarts containers, detaches the read-only `fragcity-payload` Mount, or modifies anything under `/home/container/egg/fragcity-payload`. It does not edit the Egg startup template, CS2Node settings, Metamod, CounterStrikeSharp, or any plugin files.

When **ENABLE PLUGINS** is confirmed, the inverse operation restores `DISABLED_addons` to `addons` only for directories this helper renamed, and restores the exact payload-sync prefix only on server Startup Commands that had that prefix before emergency mode. After a UUID's original addons directory has been restored to the active `addons` path and its Startup Command hook has been restored, the helper removes only that UUID volume's `egg/versions.txt` file. This clears the Egg's per-container MetaMod/CounterStrikeSharp version cache so the next normal server start can fetch the latest enabled framework versions. Disable never removes this file; other files under `egg/` are untouched. An addons directory that was already disabled before the operation remains disabled and keeps its version cache; a server that had no payload-sync prefix does not get one added.

The operation is intentionally non-disruptive: it does not restart or stop running game processes. Plugins already loaded in a running CS2 process may remain active until that server's next normal restart. The renamed directory and Startup Command change prevent them from being loaded/synchronized on the next start while emergency mode remains active.

The root-only state ledger is stored at `/var/lib/pterodactyl/fragcity-addon-provisioner/plugin-conflict-toggle-v1.json`. An interrupted or partially completed operation is resumable or reversible from the same Control Center option. Each UUID is processed independently, so a failure on one server does not stop the remaining targets; failed UUIDs are recorded in the ledger and exposed through a partial-recovery state in the Control Center.

If both `addons` and `DISABLED_addons` exist while restoring a UUID whose original directory was active before emergency mode, the newly-created `addons` directory is renamed to a unique `RECOVERED_addons_<UTC timestamp>_<suffix>` directory under `game/csgo`. The original `DISABLED_addons` directory is then restored to `addons`. For a server that was already disabled before emergency mode, the unexpected `addons` directory is quarantined while the pre-existing `DISABLED_addons` directory remains disabled. No content is merged, overwritten, or deleted. A conflict that cannot be safely classified is preserved and reported as a per-UUID failure.

## What remains a one-time Panel setup

Pterodactyl 1.x has no documented public API for attaching a Mount definition to an individual server. For Panel 1.15.x, the provisioner uses the installed Panel's Laravel models to attach it. Recheck this internal model integration before upgrading Panel.

Create one Mount in Admin → Mounts with these exact properties:

| Setting | Value |
| --- | --- |
| Name | FragCity Addon Payload |
| Host source | /var/lib/pterodactyl/mounts/fragcity-addon-payload |
| Container target | /home/container/egg/fragcity-payload |
| Read Only | Enabled |
| User Mountable | Disabled |
| Eligible Egg | Exactly the custom Modified FragCity/K4ryuu CS2 Egg |
| Eligible Node | Exactly the node that should use this publisher, currently server1 |

The mount source must exist before it is attached. In /etc/pterodactyl/config.yml, the existing allowed_mounts entry for /var/lib/pterodactyl/mounts already permits this child path; do not modify Wings config or restart Wings just for this mount. The older mountplugins and mountconfigs paths are unrelated and are not used by this flow.

Keep the Mount eligible for exactly one Egg and one Node. The provisioner deliberately fails closed if the definition is absent, duplicated for the same source/target, not read-only, user-mountable, or assigned to multiple Eggs/Nodes.

## Full game-tree payload deployment

The publisher stages the deployable repository `game/` tree into an immutable revision. The snapshot excludes only the seven exact K4ryuu-managed runtime paths listed below. Its generated `.fragcity-game-files-v1.list` records every remaining deployable file, and the publisher validates that every inventory entry exists, no paths are duplicated, and the inventory count matches the staged tree. An incomplete prior revision is rebuilt before publication.

The **only** runtime paths excluded from publication are:
- `game/csgo/addons/counterstrikesharp/api/**`
- `game/csgo/addons/counterstrikesharp/bin/**`
- `game/csgo/addons/counterstrikesharp/dotnet/**`
- `game/csgo/addons/counterstrikesharp/lang/**`
- `game/csgo/addons/metamod/bin/**`
- `game/csgo/addons/metamod/counterstrikesharp.vdf`
- `game/csgo/addons/metamod/metaplugins.ini`

All paths outside this explicit list remain included, including `plugins/disabled/` and every configuration file. Both `game/csgo/subscribed_collection_ids.txt` and `game/csgo/subscribed_file_ids.txt` are mandatory deployable payload files; publication and first-sync verification fail if either is missing, and both are refreshed from the repository on every startup.

At each normal server start, `sync-addon-payload-container.sh` validates the deployable inventory under repository `game/`. The host publisher already excludes only the seven exact K4ryuu-managed runtime paths. For a new UUID not in the hashed baseline registry, a missing state marker is not treated as a legacy server: the synchronizer waits up to 90 seconds for the host Provisioner to register it. Once `mode=pending` appears, the first sync copies and SHA-256 verifies every deployable file at matching relative paths under `/home/container/game`, including `plugins/disabled/`, `BotAI/`, `CS2UpdateMonitor/`, platform overlays and both subscribed-ID files. The sync fails if either subscribed-ID file is missing or its copied SHA-256 does not match. The state becomes `mode=completed` after the first full-tree sync. This marker remains for first-start registration/completion tracking only; it does not control which files are copied on subsequent starts.

On every startup, all files in the deployable inventory are update-managed: if a target file is missing or its SHA-256 differs, the repository version is copied over it. This includes `csgo/cfg/**`, `csgo/addons/counterstrikesharp/configs/**`, `gamemodes_server.txt`, both mapcycle files and both subscribed-ID files. The same rule applies to new, completed and legacy volumes. Previously managed files that disappear from the repository are removed during stale cleanup, including config files; files that were never in the managed manifest and exist only in the Steam-installed game remain untouched. The deployable inventory contains every repository game file except the seven exact K4ryuu-managed runtime paths. The separate `pterodactyl/custom-cfg/` hostname-template renderer remains its own workflow and is not part of this payload inventory.

This is an **overlay**, not a request to replace the whole Steam-installed game directory with an exact mirror. Files present only in the upstream CS2 installation and absent from repository `game/` are retained. Stale cleanup is limited to previously recorded files that have disappeared from the repository; that now includes files under config paths when they were previously managed by FragCity.

The published Mount exposes only the filtered deployable `game/` payload, its inventory/commit metadata, a lock and the container sync script. K4ryuu-owned runtime paths are absent from the snapshot and are never removed from a live volume, even if an older manifest listed them. The mount does not expose the checkout, `.git` directory or host Git credentials inside a container.
 
## Host repository access

The publisher runs on the host and uses the checkout at /opt/fragcity/cs2-kus-addons. Keep it on a clean `integration/kus-monorepo` branch. If the repository is private, configure a host-only read-only GitHub deploy key or Git credential helper that works for root and the systemd service. Never put a token in the remote URL, repository, Egg variables, or container environment. The published Mount exposes only the filtered deployable `game/` snapshot, its inventory/commit metadata, lock and container sync script—not the checkout, `.git` directory, or Git credentials. Repository visibility is separate from this mount boundary: a public GitHub repository still exposes its tracked source publicly.

The host publisher uses git fetch plus fast-forward-only updates. If GitHub access fails, the checkout is dirty/diverged, or the payload fails validation, the last published snapshot remains available.

## Operational runbook: test first, then systemd

**Do not install or enable the timers until the manual payload test and read-only verification have passed.** The live test should be done on a dedicated server whose Panel name starts with `FragCity Payload Test`, using the one eligible Egg and Node assigned to the Mount.

### 1. Preflight the checkout and published payload

Run on the Debian/Pterodactyl host as root. The checkout must be clean; do not let the publisher overwrite uncommitted edits.

```bash
cd /opt/fragcity/cs2-kus-addons || exit 1

git branch --show-current
git status -sb

if test -n "$(git status --porcelain)"; then
    echo "STOP: commit or inspect local changes before continuing."
    exit 1
fi

test "$(git branch --show-current)" = "integration/kus-monorepo" || exit 1

# Fetch/fast-forward to the current branch and publish the deployable game/ payload after exact runtime filters.
bash pterodactyl/sync-addon-payload-host.sh || exit 1
```

The publisher itself performs a fetch and a fast-forward-only update. If that update changes the publisher script, it restarts under the updated script before staging. It refuses a dirty/diverged checkout, and it leaves the last published revision available if publishing fails.

Verify that the active commit marker and complete game-file inventory agree:

```bash
M="/var/lib/pterodactyl/mounts/fragcity-addon-payload"
C="$(tr -d '\r\n' < "$M/CURRENT_COMMIT")" || exit 1
REV="$M/revisions/$C"
GAME="$REV/game"
INVENTORY="$REV/.fragcity-game-files-v1.list"
D="$GAME/csgo/addons/counterstrikesharp/plugins/disabled"

echo "Published commit: $C"
test "$(tr -d '\r\n' < "$REV/.source-commit")" = "$C" || exit 1
test -d "$GAME" && test -f "$INVENTORY" || exit 1
SOURCE_FILES="$(find "$GAME" -type f | wc -l)"
INVENTORY_FILES="$(wc -l < "$INVENTORY")"
test "$SOURCE_FILES" -gt 0 && test "$SOURCE_FILES" -eq "$INVENTORY_FILES" || exit 1
while IFS= read -r RELATIVE_PATH; do
    case "/$RELATIVE_PATH/" in *"/../"*) exit 1 ;; esac
    test -f "$GAME/$RELATIVE_PATH" || exit 1
done < "$INVENTORY"
test -d "$D" || exit 1
test -n "$(find "$D" -type f -print -quit)" || exit 1
printf 'Complete game/ files: %s; inventory entries: %s\n' "$SOURCE_FILES" "$INVENTORY_FILES"
printf 'Files in plugins/disabled/: '
find "$D" -type f | wc -l
```

Also run local syntax checks and confirm the GitHub Actions validation for the current `integration/kus-monorepo` HEAD has passed:

```bash
bash -n   pterodactyl/sync-addon-payload-host.sh   pterodactyl/sync-addon-payload-container.sh   pterodactyl/test-sync-payload.sh   pterodactyl/install-host-services.sh

php -l pterodactyl/provision-addon-servers.php
php -l pterodactyl/server-mount-status.php
```

CI validates shell syntax, PHP syntax/CLI argument handling, complete game-tree publication, inventory correctness, recovery of an incomplete read-only revision, full-tree transfer including disabled plugins, idempotency, per-file SHA-256, and stale cleanup limited to previously managed paths. CI does **not** connect to the real Panel database or Docker host; the dedicated live test below covers those integration points.

### 2. One-time live test before systemd

If the dedicated test server has not already been tested, create one in the Panel with a name beginning exactly `FragCity Payload Test`, using the configured Egg and Node. Keep it stopped while running the explicit provisioner command.

```bash
cd /opt/fragcity/cs2-kus-addons || exit 1
TEST_UUID="replace-with-the-test-server-uuid"

php pterodactyl/provision-addon-servers.php --server "$TEST_UUID"
```

Manual `--server` mode deliberately refuses names that do not begin with `FragCity Payload Test`. The provisioner validates the exact UUID-to-volume mapping, Mount definition, server image and any existing Docker container. If an exact stopped container exists, it removes that container without `-v`; it never removes the server volume. A running container is never stopped or recreated; it may be adopted only when its existing read-only Mount, saved Startup hook, and P_SERVER_UUID pass the first-start-race validation.

Then start the server from the Panel. Its console must show a valid published revision, `Sync completed successfully`, and the complete repository `game/` file/hash counts. `plugins/disabled/` is copied exactly as stored in GitHub, but its contents remain under that directory; the synchronizer does not promote disabled plugins into the active plugin directory.

With the test server running, run the read-only verifier:

```bash
php pterodactyl/provision-addon-servers.php --verify-server "$TEST_UUID"
```

The verifier checks the Panel relation, UUID/volume mapping, running Docker container identity, Mount source/target/read-only flag, `P_SERVER_UUID`, startup prefix, published marker, first-sync state and required runtime commands. It compares every deployable inventory file, including all CFG and config paths, against the published revision by SHA-256. Additional files from the Steam-installed game are allowed. It does not mutate the volume or copy files during verification. Verification does not change server files, startup settings, Mount relations or containers.

If the test server was already provisioned earlier, do not run `--server` again; the processed marker intentionally makes repeated provisioning a no-op. Publish the updated payload and restart the selected test server normally. On a freshly provisioned test server, the first start must copy and verify the complete deployable tree, including all config paths and both subscribed-ID files while excluding only the seven exact K4ryuu runtime paths, and then change the first-sync state to `mode=completed`. Modify a CFG, a CounterStrikeSharp config and a subscribed-ID file inside the container, then restart again: each modified repository-managed file must be restored to the published SHA-256. Remove a previously managed config file from the repository and verify that stale cleanup removes it. The read-only verifier must pass while comparing every deployable inventory file. A legacy server without the state marker must receive the same current configs and CFGs as a completed server.

### 3. Install systemd unit files and take the one-time baseline

Only after the live test passes, run the installer as root:

```bash
cd /opt/fragcity/cs2-kus-addons || exit 1
bash pterodactyl/install-host-services.sh
```

The installer checks the repository path/branch/clean state, Panel Laravel files and a published Payload. It installs these four units and runs `systemctl daemon-reload`:

- `fragcity-addon-payload-sync.service`
- `fragcity-addon-payload-sync.timer`
- `fragcity-addon-provision.service`
- `fragcity-addon-provision.timer`

If no baseline exists, it creates `/var/lib/pterodactyl/fragcity-addon-provisioner/baseline-uuids.txt`. That file records every server UUID eligible for the configured Egg and Node at initialization time. This intentionally includes existing production servers and the already tested server, preventing the `--watch` mode from retroactively provisioning them. The baseline operation does not alter servers, Mount assignments, startup strings, containers or volumes.

An existing baseline is preserved and is never regenerated automatically. **Do not delete, empty or recreate it as a troubleshooting step.**

The installer does **not** enable either timer. Confirm that the unit files are installed and the timers remain disabled before going further:

```bash
systemctl list-unit-files 'fragcity-addon-*'

systemctl is-enabled fragcity-addon-payload-sync.timer || true
systemctl is-enabled fragcity-addon-provision.timer || true
systemctl is-active fragcity-addon-payload-sync.timer || true
systemctl is-active fragcity-addon-provision.timer || true

echo "=== Baseline ==="
cat /var/lib/pterodactyl/fragcity-addon-provisioner/baseline-uuids.txt
```

Immediately after a fresh installation, both timers are expected to be `disabled` and `inactive`. If either timer is already enabled or active, stop and inspect its state instead of assuming this is a fresh installation.

### 4. Run and enable the payload publisher first

Execute the oneshot service once, and inspect its status/log before enabling its timer:

```bash
systemctl start fragcity-addon-payload-sync.service
systemctl status fragcity-addon-payload-sync.service --no-pager --full
journalctl -u fragcity-addon-payload-sync.service -n 100 --no-pager

M="/var/lib/pterodactyl/mounts/fragcity-addon-payload"
C="$(tr -d '\r\n' < "$M/CURRENT_COMMIT")" || exit 1
D="$M/revisions/$C/game/csgo/addons/counterstrikesharp/plugins/disabled"
test "$(tr -d '\r\n' < "$M/revisions/$C/.source-commit")" = "$C" || exit 1
test -n "$(find "$D" -type f -print -quit)" || exit 1
```

A successful oneshot service may show `inactive (dead)` after it exits; inspect the recorded `Result`, `ExecMainStatus` and journal. Once successful, enable its five-minute timer:

```bash
systemctl enable --now fragcity-addon-payload-sync.timer
systemctl list-timers --all fragcity-addon-payload-sync.timer --no-pager
```

The timer refreshes the filtered deployable-game immutable snapshot from the current branch approximately every five minutes. A Payload update does not restart running CS2 servers; they sync the published files at their next normal startup.

### 5. Enable automatic provisioning only when ready

Before enabling this timer, confirm that the baseline is correct and that **any eligible server created after the baseline is meant to be automatically configured**. The watcher has no dry-run mode: once enabled, it will attach the Mount and prefix the server-specific startup command for each eligible, post-baseline server it can safely process.

```bash
systemctl enable --now fragcity-addon-provision.timer
systemctl list-timers --all fragcity-addon-provision.timer --no-pager

systemctl status fragcity-addon-provision.timer --no-pager --full
journalctl -u fragcity-addon-provision.service -n 100 --no-pager
```

The provisioner timer starts after a two-minute boot delay and then runs approximately every 10 seconds. Every pass first reconciles the per-server custom CFG hostnames for all installed, runnable servers in the configured Egg/Node scope, including baseline and already-provisioned servers. The automatic Mount/startup provisioning path is separate: it handles only UUIDs absent from the one-time baseline that are not already fully registered. Incomplete or failed installations, suspended servers, active transfers, and Nodes under maintenance are skipped and remain eligible for a later pass. The Provisioner never starts a game server.

A stopped server with a validated existing Docker container may have that container removed without -v so Wings recreates it with the Mount on the next Panel start; its volume is preserved. A running server is not stopped or replaced. It can be adopted safely only when its saved startup begins with the exact FragCity sync hook and Docker inspection confirms the expected read-only payload Mount and matching P_SERVER_UUID. If those checks do not pass, the watcher defers the server for a later retry; it does not ask an operator to stop an otherwise correctly configured running server.

### How to operate and troubleshoot

**Run a publish immediately:**

```bash
bash /opt/fragcity/cs2-kus-addons/pterodactyl/sync-addon-payload-host.sh
```

**Check timers and recent service logs:**

```bash
systemctl status fragcity-addon-payload-sync.timer fragcity-addon-provision.timer --no-pager
journalctl -u fragcity-addon-payload-sync.service -n 100 --no-pager
journalctl -u fragcity-addon-provision.service -n 100 --no-pager
```

**Inspect the current published revision:**

```bash
M="/var/lib/pterodactyl/mounts/fragcity-addon-payload"
C="$(tr -d '\r\n' < "$M/CURRENT_COMMIT")"
D="$M/revisions/$C/game/csgo/addons/counterstrikesharp/plugins/disabled"
printf 'Commit: %s\n' "$C"
cat "$M/revisions/$C/.source-commit"
find "$D" -type f | wc -l
```

**Re-check a running test server without changing it:**

```bash
php /opt/fragcity/cs2-kus-addons/pterodactyl/provision-addon-servers.php --verify-server "$TEST_UUID"
```

**Pause automatic actions** (this leaves the installed unit files, baseline, Mount relations and per-server startup prefixes intact):

```bash
systemctl disable --now fragcity-addon-provision.timer
systemctl disable --now fragcity-addon-payload-sync.timer
```

Troubleshooting guardrails:

- If the publisher reports a dirty checkout, inspect `git status -sb`; do not discard unknown edits to make the command pass.
- If a revision is missing any deployable game file, has an invalid filtered inventory, includes a forbidden K4ryuu runtime path, lacks `plugins/disabled/`, or has invalid permissions, rerun the publisher and inspect its output. It validates/rebuilds an incomplete current revision while holding the publisher lock. Do not manually delete revision directories or weaken the Mount's read-only flag.
- If the provisioner fails to find exactly one read-only, non-user-mountable Mount assigned to one Egg and one Node, fix the Panel Mount definition; do not weaken the checks.
- If an automatic provisioning pass fails, inspect `journalctl` first. The processed marker and baseline are safety barriers; do not remove them casually to force a retry.
- Upgrades to Pterodactyl Panel may change internal Laravel model behavior. Re-run the controlled test and verification before relying on this integration after a Panel upgrade.

## Live server monitoring and UUID reconciliation

The read-only status dashboard and Control Center render a separate block for every server that currently exists in the Panel database and matches the configured Egg/Node scope. Each block shows the full UUID and separately labels Panel Mount assignment, actual Docker container state, verified Docker Mount, processed marker, startup hook, baseline membership, and first-full-sync state. The Mount inventory refreshes every five seconds by default, independently of the screen refresh interval.

The status probe also reports UUID-named Docker containers that no longer map to any Panel server, plus baseline UUIDs and processed markers that refer to servers no longer in the Panel database. These are shown in separate **orphan** and **historical/stale** sections, never mixed into the current server list. Baseline and marker files are not automatically deleted, and the monitor does not stop containers or remove volumes. If Docker inventory cannot be read, the monitor says the orphan count is unknown rather than claiming zero.

## Validation scope

The GitHub Actions workflow validates Bash/PHP syntax and CLI safety and runs the publisher/container synchronizer against a temporary volume. It covers filtered inventory creation and validation, all seven exact K4ryuu runtime exclusions, first-full-sync registration/completion, continuous refresh of every repository-managed config and CFG on completed and legacy volumes, overwrite of modified subscribed-ID files, preservation of Egg-owned runtime fixtures, recovery of an incomplete revision, deployment of `plugins/disabled/` and all other non-excluded subtrees, per-file SHA-256 verification, idempotency, safe legacy-manifest migration, preservation of untracked CS2 engine files, and stale cleanup of previously managed files including configs. It does not connect to the live Panel database, Docker daemon or a real game-server volume.
