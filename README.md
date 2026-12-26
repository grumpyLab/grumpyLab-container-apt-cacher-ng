# A container image of apt-cacher-ng

**Kind:** README  
**Audience:** Anyone who runs several Linux machines  
**Last updated:** 2026-12-25

[apt-cacher-ng](https://www.unix-ag.uni-kl.de/~bloch/acng/) is a cache for Linux packages: many machines ask it, and it fetches each package from the internet only once. This repository makes a ready-to-run container image of it. The image knows no particular network; every setting comes from whoever runs it.

**It isn't published yet.** What is here builds and passes its tests; publishing starts when the build runs on GitHub ([issue 1](https://github.com/grumpyLab/grumpyLab-container-apt-cacher-ng/issues/1)).

## Run it

It needs a list of repositories, and the networks that may use it. Podman, as root:

```bash
curl -fsSLo upstreams.conf https://raw.githubusercontent.com/grumpyLab/grumpyLab-container-apt-cacher-ng/main/examples/upstreams.conf
podman run -d --name apt-cacher-ng -p 3142:3142 \
  -e ACNG_NETWORKS="192.0.2.0/24" \
  --read-only --cap-drop all --security-opt no-new-privileges \
  --tmpfs /run/acng:rw,size=64m,mode=0700,U --tmpfs /tmp \
  -v apt-cacher-ng:/var/cache/apt-cacher-ng \
  -v ./upstreams.conf:/etc/acng/upstreams.conf:ro \
  ghcr.io/grumpylab/apt-cacher-ng:<tag>@sha256:<digest>
```

To start it with the machine, take [`examples/apt-cacher-ng.container`](examples/apt-cacher-ng.container).

| Setting | Without it | Meaning |
|---|---|---|
| `ACNG_NETWORKS` | only the container itself | Who may use the cache: IPv4 networks or addresses, with spaces between them. `0.0.0.0/0` is refused, and so is an address with a network's length (`192.0.2.5/24`) |
| `/etc/acng/*.conf` | nothing can be fetched | The repositories it may fetch from, and any other setting in apt-cacher-ng's own words ([example with an explanation](examples/upstreams.conf)) |
| `ACNG_CLEAN_HOUR` | `4` | The hour of the daily clean-up, in the container's time (UTC); `never` for none |
| `ACNG_MAX_GB` | the disk is the limit | The largest size of the cache, in whole GB |
| `ACNG_REPORT_PAGE` | closed | `1` opens the program's own web pages to the networks above |

A wrong setting stops the start with a message (exit code 64).

**Run it as root's Podman.** Without root, Podman can show every client under one address, and the list of networks then lets in everybody or nobody.

**The machine it runs on** isn't let in by itself. If it is to use its own cache, add its own address, with which it comes when it asks for its name. (For `127.0.0.1:3142` it comes with the address of the container's network, for example `10.88.0.1`.)

## Point the machines at it

`cache.example.net` stands for your cache.

| Machine | Setting |
|---|---|
| Debian | `deb http://cache.example.net:3142/debian trixie main` and `deb http://cache.example.net:3142/debian-security trixie-security main` |
| Ubuntu | `deb http://cache.example.net:3142/ubuntu noble main universe` and `deb http://cache.example.net:3142/ubuntu-security noble-security main universe` |
| Rocky Linux | `baseurl=http://cache.example.net:3142/rocky/$releasever/BaseOS/$basearch/os/` in the file under `/etc/yum.repos.d`, and no `mirrorlist` line |
| Proxmox VE | `deb http://cache.example.net:3142/proxmox/pve trixie pve-no-subscription` |

Debian and Ubuntu can also keep their own addresses and name the cache as their proxy, as long as these start with `http://`: `Acquire::http::Proxy "http://cache.example.net:3142";` in a file under `/etc/apt/apt.conf.d`.

- **The packages stay signed.** Each machine still checks its distribution's signature, so a cache can't slip in a package of its own.
- **Rocky Linux's mirror lists don't work with it.** They send each machine to another server, by an address that no list names. With `baseurl` everything comes through the cache.
- **Repositories that exist only over https** work: the machine asks the cache over http, and the cache fetches over https. Write `https://` in the second half of the line.

## What isn't cached

- Connections that are passed through. None is, unless a line in `/etc/acng` names the host: `PassThroughPattern: ^repo[.]example[.]net:443$`.
- Anything from a server that no line names: it is refused, not passed on.
- What a machine fetches from an `https://` address itself. It goes past the cache.
- Repositories that need a login, such as Proxmox VE's enterprise repository: not tried.

## Look after it

- **Is it well?** `podman exec apt-cacher-ng healthcheck` asks the cache itself, and fails when its disk is full. It says nothing about the servers behind it.
- **How much space:** plan 15 to 20 GB for a few distributions (an estimate). Where the cache shares its disk with something else, set `ACNG_MAX_GB`. It is looked at every minute, so leave a few GB of room above it.
- **Is that enough?** `podman exec apt-cacher-ng status` shows how full the cache is, how often it made room in the last 30 days, and how long before the deleted packages had been fetched. If that is only some days, the limit is too small. The daily clean-up writes the first line to the container's log.
- **When the cache is larger than that,** the packages go that nobody has fetched for the longest time, until it is a tenth smaller.
- **When a package was fetched** the cache notes itself, once a minute, as the file's access time. So it also works on a disk or on network storage that doesn't note reads. After a restart the fetches of the last minute before it are missing.
- **When the disk runs full,** the cache makes room within a minute: below 5 % free (at most 1 GiB) it deletes the packages that nobody has fetched for the longest time, until twice that is free. This also holds with `ACNG_MAX_GB`. If something else fills the disk, that empties the cache and doesn't help; then the health check fails.
- **What clients see until then:** a download that breaks off, then error 500 for everything new. Nobody got a damaged package that looked complete, and what is in the cache is still served. Tried with a volume of 80 MB.
- **The log** is in memory, in `/run/acng/log`. From 8 MB on it is cut to its last megabyte.
- **Error 503 "Cannot allocate memory"** means that a server's name couldn't be looked up: the name server didn't answer. The next request asks again. If it goes on for two minutes, now as 503 and now as 500, although the name server is well: it sent a DNS cookie (RFC 7873) in one answer and none in the next, as some forwarders with a memory do. The library for look-ups (c-ares 1.34) then drops every answer without one, against forgery, and starts anew after two minutes. No setting of the cache changes that; let the container ask another name server (`--dns`). Leave `DnsCacheSeconds` at the image's `0`: with a memory of its own, apt-cacher-ng 3.7.5 can refuse that server until it is started again.
- **Clean it now:** `podman exec apt-cacher-ng clean`. By itself it does that once a day: files that no package list names any more go.
- **Go back to an older image:** start the container with the older tag and digest. The cache can stay; if in doubt, delete its volume, and everything is fetched again.
- **Has the weekly build stopped?** The tag has the day of the build. When the newest one is older than two weeks, something is wrong: the scan found a serious hole that has a fix, a test failed, or GitHub switched the schedule off, which it does in a public repository after 60 days without activity. The Actions page says which, and has the button that switches it on again.

## Build and test it

```bash
sudo podman build --format docker -t localhost/acng:new image
sudo tests/run localhost/acng:new      # with real Debian, Ubuntu and Rocky Linux clients, and Proxmox VE's packages
sudo tests/scan localhost/acng:new     # fails on a serious known hole that already has a fix
```

It is built for `amd64`.

## Decisions

| Question | Decision |
|---|---|
| Name and place | `apt-cacher-ng`, in the container registry of this GitHub organization |
| What is in it | Debian 13 with Debian's own package of the program, nothing built from source |
| Rights | It runs without root rights |
| Updates | It is rebuilt every week by itself |
| When a build is published | Only if a scan finds no serious known hole that already has a fix. Otherwise the last good image stays |
| Who sees it | The repository is private until the maintainer makes it public. Making the image public is a second step of its own |

All were decided by the maintainer on 2026-12-25.

## What follows from them

- **Images are named by digest:** the base image here, and each published image. A tag says the package's version and the day of the build. Old builds stay, so that a bad one can be taken back.
- **Only the cache is writable.** The rest of the container is read-only, and it gets no added rights. The cache needs no backup: what is lost is fetched again.
- **It serves nobody until told otherwise.** Which networks may use it is a setting, and so are the distributions it fetches for.
- **Its own web pages are closed to clients** unless a setting opens them, except a start page without links. The reason is [CVE-2025-11147](https://security-tracker.debian.org/tracker/CVE-2025-11147), a script hole that was reported there. The clean-up needs one of these pages; it has a random name that changes at every start.
- **It passes no connection through.** That would cache nothing and let any client reach any host. Whoever needs it names the hosts.

## License

[Apache License 2.0](LICENSE) for what is in this repository. The program in the image has its own license, as Debian ships it.
