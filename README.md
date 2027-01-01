# A container image of apt-cacher-ng

**Kind:** README  
**Audience:** Anyone who runs several Linux machines  
**Last updated:** 2027-01-01

[apt-cacher-ng](https://www.unix-ag.uni-kl.de/~bloch/acng/) is a cache for Linux packages: many machines ask it, and it fetches each package from the internet only once. This repository makes a ready-to-run container image of it. The image knows no particular network; every setting comes from whoever runs it.

**Where the image is:** in the container registry of this GitHub organization, as `ghcr.io/grumpylab/apt-cacher-ng`. A new one comes every week and after each change here, once it has passed its tests and a scan ([decisions](#decisions)).

**If pulling it ends with "unauthorized" or error 404,** the image isn't public yet: that is a step of its own ([decisions](#decisions)). You can [build it yourself](#build-and-test-it) meanwhile.

## Run it

Everything it needs from you lies in one folder: the list of repositories, and who may use it. The packages go into a second one. Both are yours to choose; `./config` and `./cache` here are only examples. Podman, as root:

```bash
image=ghcr.io/grumpylab/apt-cacher-ng:TAG@DIGEST   # put in both; how to find them is below

install -d -m 0755 config && install -d -o 3142 -g 3142 -m 0700 cache
for file in upstreams.conf settings; do
  [ -e config/$file ] || curl -fsSLo config/$file https://raw.githubusercontent.com/grumpyLab/grumpyLab-container-apt-cacher-ng/main/examples/$file
done
chmod 0644 config/upstreams.conf config/settings
```

Put your networks and the size into `config/settings`, and then start it:

```bash
podman run -d --name apt-cacher-ng -p 3142:3142 \
  --read-only --cap-drop all --security-opt no-new-privileges \
  --tmpfs /run/acng:rw,size=64m,mode=0700,U --tmpfs /tmp \
  -v ./config:/etc/acng:ro,Z \
  -v ./cache:/var/cache/apt-cacher-ng:Z \
  "$image"
for _ in {1..20}; do podman exec apt-cacher-ng healthcheck 2>/dev/null && echo well && break; sleep 1; done
```

The last line waits until the cache answers, for some seconds. If it doesn't say `well`, `podman logs apt-cacher-ng` has the reason.

**The `Z`** gives the two folders to this container where SELinux is on (Fedora, Rocky Linux, and their relatives). Without it the cache there stops with "isn't writable", whatever the rights of the folder say. Elsewhere it does nothing. Podman then marks everything in the folder, so name a folder that only the cache uses.

**Tag and digest:** `podman search --list-tags --limit 1000 ghcr.io/grumpylab/apt-cacher-ng` lists the tags. Take the newest one with a date, in the form `1.2.3-4-20300115.67` (an invented one): the program's version, the day of the build, and the build's number. Then `podman pull ghcr.io/grumpylab/apt-cacher-ng:TAG` and `podman image inspect --format '{{.Digest}}' ghcr.io/grumpylab/apt-cacher-ng:TAG` show its digest, `sha256:` and 64 characters. Both are also on [the image's page](https://github.com/orgs/grumpyLab/packages/container/package/apt-cacher-ng).

To start it with the machine, take [`examples/apt-cacher-ng.container`](examples/apt-cacher-ng.container).

### Its places in the container

The image names no folder of your machine. What you put at each place is up to you:

| Place | What for | A folder or a volume | Read-only | Can it be lost? |
|---|---|---|---|---|
| `/etc/acng` | The settings and the lists of repositories | A folder that you write the files into | Yes, it is only read | No, keep a copy: it is all that makes this cache yours. It holds no secret |
| `/var/cache/apt-cacher-ng` | The packages | Either: a folder, or a volume of Podman's own (`-v apt-cacher-ng:/var/cache/apt-cacher-ng`) | No | Yes. An empty one is a normal start, and everything is fetched again |
| `/run/acng` | What it makes at each start: the program's settings, the log | Memory (`--tmpfs`, as above) | No | Yes, at every stop |
| `/tmp` | Short-lived files of the clean-up | Memory (`--tmpfs`) | No | Yes |

### Settings

`/etc/acng/settings` has one `NAME=value` in a line, without quotes ([example](examples/settings)). It is read as text and never run. The same names work as variables in the environment (`-e`). A name that is given in both has to have the same value; otherwise the start stops.

| Setting | Without it | Meaning |
|---|---|---|
| `ACNG_NETWORKS` | only the container itself | Who may use the cache: IPv4 networks or addresses, with spaces between them. `0.0.0.0/0` is refused, and so is an address with a network's length (`192.0.2.5/24`) |
| `ACNG_CLEAN_HOUR` | `4` | The hour of the daily clean-up, in the container's time (UTC); `never` for none |
| `ACNG_MAX_GB` | the disk is the limit | The largest size of the cache, in whole GB |
| `ACNG_REPORT_PAGE` | closed | `1` opens the program's own web pages to the networks above |

The files `/etc/acng/*.conf` say which repositories it may fetch from, and any other setting in apt-cacher-ng's own words ([example with an explanation](examples/upstreams.conf)). Without them nothing can be fetched. Every change counts from the next start.

A wrong setting stops the start with a message (exit code 64).

**Run it as root's Podman.** Without root, Podman can show every client under one address, and the list of networks then lets in everybody or nobody.

**The machine it runs on** isn't let in by itself. If it is to use its own cache, add its own address, with which it comes when it asks for its name. (For `127.0.0.1:3142` it comes with the address of the container's network, for example `10.88.0.1`.)

### Under another account

It runs as account 3142 unless you say otherwise. `--user 60123:60123`, or `User=60123:60123` in the quadlet, takes any other number; give both halves, for the user and for the group. That account must be able to read the settings and write the cache. For a volume of Podman's own, add `:U`, so that Podman gives it to that account.

### On network storage

Both folders can lie on a share, also on one that gives root no rights (NFS with `root_squash`). That was tested on Debian. A share on a machine with SELinux wasn't:

- **The folders belong to the cache's account.** They can be closed to everybody else (`0700`). The folder above them needs `0711`: Podman itself comes as root, which has no rights there, and has to find them.
- **Is the share there?** Podman's unit for a quadlet waits for the mount, if the system knows it as one, and fails without it. Systemd doesn't try again by itself then. The image can't tell an empty share from the empty folder below a missing one, so whoever starts it has to look.
- **While the share is silent,** clients get no answer, and the health check fails after 45 seconds at most and says why. A slow share counts as well as long as it answers within about 25 seconds. When the share is back, the cache goes on; the program may start once more on the way.

## Point the machines at it

`cache.example.net` stands for your cache.

| Machine | Setting |
|---|---|
| Debian | `deb http://cache.example.net:3142/debian trixie main` and `deb http://cache.example.net:3142/debian-security trixie-security main` |
| Ubuntu | `deb http://cache.example.net:3142/ubuntu noble main universe` and `deb http://cache.example.net:3142/ubuntu-security noble-security main universe` |
| Rocky Linux | `baseurl=http://cache.example.net:3142/rocky/$releasever/BaseOS/$basearch/os/` in the file under `/etc/yum.repos.d`, and no `mirrorlist` line |
| Proxmox VE | `deb [signed-by=/usr/share/keyrings/proxmox-archive-keyring.gpg] http://cache.example.net:3142/proxmox/pve trixie pve-no-subscription` |

Debian and Ubuntu can also keep their own addresses and name the cache as their proxy, as long as these start with `http://`: `Acquire::http::Proxy "http://cache.example.net:3142";` in a file under `/etc/apt/apt.conf.d`.

- **The packages stay signed.** Each machine still checks its distribution's signature, so a cache can't slip in a package of its own.
- **Proxmox VE's key has to be named.** On Proxmox VE 9 it is in the file above, which [Proxmox's own entry](https://pve.proxmox.com/wiki/Package_Repositories) names too. Take that entry out, or change its `URIs` to the cache's address instead of adding the line. The tests use such a line with Debian 13 and the key from Proxmox's server; it wasn't tried on a machine with Proxmox VE.
- **Rocky Linux's mirror lists don't work with it.** They send each machine to another server, by an address that no list names. With `baseurl` everything comes through the cache.
- **Repositories that exist only over https** work: the machine asks the cache over http, and the cache fetches over https. Write `https://` in the second half of the line.

## What isn't cached

- Connections that are passed through. None is, unless a line in `/etc/acng` names the host: `PassThroughPattern: ^repo[.]example[.]net:443$`.
- Anything from a server that no line names: it is refused, not passed on.
- What a machine fetches from an `https://` address itself. It goes past the cache.
- Repositories that need a login, such as Proxmox VE's enterprise repository: not tried.

## Look after it

- **Is it well?** `podman exec apt-cacher-ng healthcheck` asks the cache itself, and reads what its storage said last. It fails when the disk is full, took no write, or hasn't answered for 45 seconds. It says nothing about the servers behind it.
- **How the storage is asked:** a small program in the container (`watch-storage`) asks it every 20 seconds for its free space. On network storage that goes to the server each time. **Once an hour it also writes a small file,** `_image/alive`, which wakes the disks of a NAS; after a failed write it tries again every 20 seconds. So storage that still answers but takes no write any more is noticed within an hour, or at once with `podman exec apt-cacher-ng watch-storage --once`.
- **How much space:** plan 15 to 20 GB for a few distributions (an estimate). Where the cache shares its disk with something else, set `ACNG_MAX_GB`. It is looked at every minute, so leave a few GB of room above it.
- **Is that enough?** `podman exec apt-cacher-ng status` shows how full the cache is, how often it made room in the last 30 days, and how long before the deleted packages had been fetched. If that is only some days, the limit is too small. The daily clean-up writes the first line to the container's log.
- **When the cache is larger than that,** the packages go that nobody has fetched for the longest time, until it is a tenth smaller.
- **When a package was fetched** the cache notes itself, once a minute, as the file's access time. So it also works on a disk that doesn't note reads (mounted with `noatime`), and on network storage. After a restart the fetches of the last minute before it are missing.
- **When the disk runs full,** the cache makes room within a minute: below 5 % free (at most 1 GiB) it deletes the packages that nobody has fetched for the longest time, until twice that is free. This also holds with `ACNG_MAX_GB`. If something else fills the disk, that empties the cache and doesn't help; then the health check fails.
- **What clients see until then:** a download that breaks off, then error 500 for everything new. Nobody got a damaged package that looked complete, and what is in the cache is still served. Tried with a volume of 80 MB.
- **The log** is in memory, in `/run/acng/log`. From 8 MB on it is cut to its last megabyte.
- **Error 503 "Cannot allocate memory"** means that a server's name couldn't be looked up: the name server didn't answer. The next request asks again. If it goes on for two minutes, now as 503 and now as 500, although the name server is well: it sent a DNS cookie (RFC 7873) in one answer and none in the next, as some forwarders with a memory do. The library for look-ups (c-ares 1.34) then drops every answer without one, against forgery, and starts anew after two minutes. No setting of the cache changes that; let the container ask another name server (`--dns`). Leave `DnsCacheSeconds` at the image's `0`: with a memory of its own, apt-cacher-ng 3.7.5 can refuse that server until it is started again.
- **Clean it now:** `podman exec apt-cacher-ng clean`. By itself it does that once a day: files that no package list names any more go.
- **Go back to an older image:** start the container with the older tag and digest. The cache can stay; if in doubt, empty its folder or volume, and everything is fetched again. The first image that knows the file `settings` is `3.7.5-1-20261229.19`. An older one ignores the file and then serves only itself: give it the same as variables.
- **Has the weekly build stopped?** The tag has the day of the build. When the newest one is older than two weeks, something is wrong: the scan found a serious hole that has a fix, a test failed, or GitHub switched the schedule off, which it does in a public repository after 60 days without activity. The Actions page says which, and has the button that switches it on again.

## Build and test it

```bash
sudo podman build --format docker -t localhost/acng:new image
sudo tests/run localhost/acng:new      # with real Debian, Ubuntu, and Rocky Linux clients, and Proxmox VE's packages
sudo tests/scan localhost/acng:new     # fails on a serious known hole that already has a fix
```

`tests/run` also calls `tests/share` where the machine has an NFS server (`nfs-kernel-server`), and says so where it hasn't. That one puts both folders on a share without rights for root, and stops the server for a moment.

It is built for `amd64`.

## Decisions

| Question | Decision |
|---|---|
| Name and place | `apt-cacher-ng`, in the container registry of this GitHub organization |
| What is in it | Debian 13 with Debian's own package of the program, nothing built from source |
| Rights | It runs without root rights |
| Updates | It is rebuilt every week by itself |
| When a build is published | Only if a scan finds no serious known hole that already has a fix. Otherwise the last good image stays |
| Who sees it | The maintainer makes the repository public, and the image in a second step of its own |

All were decided by the maintainer on 2026-12-25.

## What follows from them

- **Images are named by digest:** the base image here, and each published image. A tag says the package's version and the day of the build. Old builds stay, so that a bad one can be taken back.
- **Only the cache is writable.** The rest of the container is read-only, and it gets no added rights. The cache needs no backup: what is lost is fetched again.
- **It knows nothing of the machine that it runs on.** No folder of a host is fixed, in the image or in the examples, and every setting can come from the one folder of settings.
- **It serves nobody until told otherwise.** Which networks may use it is a setting, and so are the distributions it fetches for.
- **Its own web pages are closed to clients** unless a setting opens them, except a start page without links. The reason is [CVE-2025-11147](https://security-tracker.debian.org/tracker/CVE-2025-11147), a script hole that was reported there. The clean-up needs one of these pages; it has a random name that changes at every start.
- **It passes no connection through.** That would cache nothing and let any client reach any host. Whoever needs it names the hosts.

## License

[Apache License 2.0](LICENSE) for what is in this repository. The program in the image has its own license, as Debian ships it.
