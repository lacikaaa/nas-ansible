# nas-ansible
NAS ansible configuration

# Testing

Check `Vagrantfile`
To activate vagrant specific settings issue: `export ANSIBLE_ARGS='--extra-vars "vagrant=true"'`
Guest addiotion ISO hardcoded for Ubuntu

## Prereq
`vagrant plugin install vagrant-vbguest`

## Run
`vagrant up`

## Debug
`vagrant ssh` + logs

# UPS configuration with Network UPS Tools
Configuring FSP EP1000 with nut

Run role with:
```
ansible-playbook -i inventory/inventory.yml ups.yml
```
Based on:
- https://networkupstools.org/documentation.html
- https://en.opensuse.org/SDB:Network_UPS_Tools
- https://hup.hu/node/124296 [HUN]
- http://manpages.ubuntu.com/manpages/bionic/man8/blazer_usb.8.html

Change the passwords under: `roles/nut/vars/passwords.yml`

# HA monitoring
The `ha-monitor` role installs a Mosquitto broker (compose project in `/data/mosquitto`, listening on 127.0.0.1:1883 only)
and `nas-ha-agent`, a systemd timer (every minute) that publishes NAS status to Home Assistant over MQTT.

Every broker client has its own user: `nas-agent`, `homeassistant` and `gpb`. `templates/acl.j2` lists the topics
each one may use. Containers reach the broker as `mosquitto:1883` over the shared Docker network `mqtt`
(172.30.0.0/24, internal, created by the role). To join a compose project to it, add `networks: [default, mqtt]` to the
service and this top-level block:
```
networks:
  mqtt:
    external: true
```

Create the password file from the example and set one password per user:
```
cp roles/ha-monitor/vars/mqtt_password.yml.example roles/ha-monitor/vars/mqtt_password.yml
```

Run role with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml ha-monitor.yml
```
`/data` must be unlocked first (`mount-data-drives`), the broker and its config live there.

# Home Assistant and SWAG
The `homeassistant` role deploys Home Assistant only (compose project in `/data/homeassistant`, host network).
The `swag` role deploys the SWAG nginx reverse proxy (compose project in `/data/swag`, port 443). It requires a client
certificate signed by the CA in `/data/swag/pki` and proxies to Home Assistant via the gateway of its Docker network
(172.20.0.1), so that subnet and gateway are pinned. The HA config directory and the contents of the pki directory
(CA and client certs, made by hand) are not managed by the roles, and the pki never goes in the repo.
The same server block also serves Gotify at `/gotify/` and fbwatch's photos at `/fbmedia/` (see fbwatch below), with
the same client certificate check. Gotify can't get a subdomain: with DuckDNS, a certificate covers either the domain
or `*.<domain>`, never both.

Create the secrets file from the example and fill in the DuckDNS domain and token and the Let's Encrypt e-mail:
```
cp roles/swag/vars/swag_secrets.yml.example roles/swag/vars/swag_secrets.yml
```

Run roles with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml homeassistant.yml
.venv/bin/ansible-playbook -i inventory/inventory.yml swag.yml
```
Image updates happen in `upgrade.yml`, the roles only pull missing images. `/data` must be unlocked first.

# fbwatch and Gotify
The `fbwatch` role deploys fbwatch (a private image on ghcr.io) and the Gotify
server it posts to, as one compose project in `/data/fbwatch`. fbwatch's own data (page list, browser profile, state,
photos, Firefox) is in `/data/fbwatch/data`, Gotify's in `/data/gotify`. Neither publishes a port: SWAG reaches Gotify
by name over the shared Docker network `proxy` (172.30.1.0/24, internal, created by the swag role) and serves
`https://<domain>/gotify/` and the photos at `https://<domain>/fbmedia/` (mounted read-only from
`/data/fbwatch/data/media`). The project's own network is pinned to 172.24.0.0/16; fbwatch reaches Facebook through it.

Create the secrets file from the example and fill in the GitHub user, a classic token with only `read:packages`
(root logs in to ghcr.io with it, the upgrade role pulls with that login), Gotify's admin password and the page list:
```
cp roles/fbwatch/vars/fbwatch_secrets.yml.example roles/fbwatch/vars/fbwatch_secrets.yml
```
The public URL comes from `swag_url` in `roles/swag/vars/swag_secrets.yml`.

The first run needs two passes, because fbwatch's Gotify client token only exists once Gotify is up:
1. Leave `fbwatch_gotify_client_token: CHANGE_ME` and run `fbwatch.yml` and `swag.yml`. Gotify starts alone, and SWAG
   gets the `/gotify/` and `/fbmedia/` locations.
2. Open `https://<domain>/gotify/`, log in as `admin`, create a client (Clients, Create Client), put its token (it
   starts with `gtfyc.`) in the secrets file and run `fbwatch.yml` again. fbwatch starts and downloads its Firefox build to
   `/data/fbwatch/data/browsers`.

The Gotify Android app takes `https://<domain>/gotify/` as server URL and the client certificate as a `.p12` file
(advanced settings on its login screen). `nas.yml` runs the role last, because it needs ghcr.io.

Run roles with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml fbwatch.yml
.venv/bin/ansible-playbook -i inventory/inventory.yml swag.yml
```
A change to the page list recreates the fbwatch container (it reads the list once at start). Image updates happen in `upgrade.yml`:
fbwatch's `:latest` tag moves only on a fbwatch release. If that pull fails, the upgrade starts Gotify and fbwatch
with the images already there and prints a warning. `/data` must be unlocked first.

# Firewall
The `firewall` role loads its own nftables table, `inet nasfw` (`/etc/nasfw.nft`, `nasfw.service`). It never runs
`flush ruleset`, because Docker's iptables-nft tables share the same ruleset. One prerouting chain filters everything that
arrives on a physical interface. It runs before Docker's DNAT, so host services and published container ports are
handled by the same rules. Docker bridges and lo are not filtered. That includes WireGuard clients, which the container masquerades.

Ports are listed in `roles/firewall/defaults/main.yml`. `firewall_public_ports` must match the router's port forwards.
`firewall_lan_ports` are open to 192.168.174.0/24 only. Everything else is dropped and logged:
```
sudo journalctl -k -g nasfw-drop
sudo nft list chain inet nasfw ingress
```

Run role with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml firewall.yml
```
Before a change is loaded, a `nasfw-revert` timer is armed. If ansible cannot open a new ssh connection afterwards, the
timer runs `systemctl disable --now nasfw.service` after 5 minutes, which leaves the NAS without a firewall until the
rules are fixed.

# Disabled kernel modules (kernel-modules)
The `kernel-modules` role writes `/etc/modprobe.d/50-disabled-modules.conf` with `install <module> /bin/false` and
`blacklist <module>` for each module in `kernel_modules_disabled`, so the module can't be loaded by modprobe or by the
kernel's autoload, including from inside a container. A listed module that is already loaded is unloaded; if it is in use
it stays until the next reboot. The list holds `sctp`: nothing on the NAS uses SCTP, and its use-after-free is the step to
host root in the nginx2root chain (2026-11). It is part of `nas.yml`.

Run role with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml kernel-modules.yml
```

# Journal retention (journald)
The `journald` role writes `/etc/systemd/journald.conf.d/retention.conf`: archived journal files that start more than
`journald_max_retention` (13 months) ago are removed, which keeps at least the last 12 months, and `/var/log/journal` is
capped at `journald_system_max_use` (2G) in case something starts logging much more. Without it journald keeps logs
until it reaches its default 4G cap. journald is restarted when the file changes, and it deletes the files that exceed the new
limits at that point.

Run role with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml journald.yml
```

# CPU history (sysstat)
The `sysstat` role installs sysstat. `sysstat-collect.timer` samples system-wide CPU, load, memory, disk and network every
10 minutes into `/var/log/sa`, kept for `sysstat_history_days` (28). Read it with:
```
sar -u -f /var/log/sa/saDD -s 02:00:00 -e 06:00:00   # CPU; -q load, -r memory, -d disks
```
sar has no per-process data. For that, `pidstat-night.timer` runs `pidstat -u -h -l` every night, by default from 01:00
to 07:00 with 60 s samples (`pidstat_night_*` in `roles/sysstat/defaults/main.yml`), into
`/var/log/pidstat/night-YYYYMMDD.log`. Logs older than 14 days are removed by `systemd-tmpfiles-clean`. Set
`pidstat_night_enabled: false` to remove the timer again.

Run role with:
```
.venv/bin/ansible-playbook -i inventory/inventory.yml sysstat.yml
```

# btrfs space cache v2
`btrfs-space-cache-v2.yml` is a one-off that moves `/` and `/data` from the deprecated space cache v1 to v2 (free space
tree). The kernel builds the tree only on a fresh read-write mount, so the playbook reboots the NAS, with no package update.
It adds `space_cache=v2` to the `/` line in `/etc/fstab`, and `mount-data-drives` mounts `/data` with the same option.
After the reboot it checks `compat_ro_flags` in both superblocks. Wait for a running scrub or balance to finish first;
the playbook stops if one is running. The first `/data` mount takes longer while the tree is built. Don't interrupt it.
```
.venv/bin/ansible-playbook -i inventory/inventory.yml btrfs-space-cache-v2.yml
```
Once the tree exists it is a filesystem feature and is used without the mount option. To undo it, first remove
`space_cache=v2` from the `/` line in `/etc/fstab` and from `mount-data-drives.j2`, otherwise the next mount builds the tree
again. Then run `btrfs check --clear-space-cache v2 <device>` on the unmounted filesystem: for `/data` before
`mount-data-drives` runs, for `/` from rescue media. Mount it once with `space_cache=v1`.
