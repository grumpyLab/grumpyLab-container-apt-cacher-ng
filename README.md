# A container image of apt-cacher-ng

**Kind:** README  
**Audience:** Anyone who runs several Linux machines  
**Last updated:** 2026-12-25

[apt-cacher-ng](https://www.unix-ag.uni-kl.de/~bloch/acng/) is a cache for Linux packages: many machines ask it, and it fetches each package from the internet only once. This repository makes a ready-to-run container image of it. The image knows no particular network; every setting comes from whoever runs it.

**There is no image yet.** The work is described in [issue 1](https://github.com/grumpyLab/grumpyLab-container-apt-cacher-ng/issues/1). This page has the decisions it follows.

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
- **It serves only its own host until told otherwise.** Which networks may use it is a setting, and so are the distributions it fetches for.
- **Its own web pages are closed to clients** unless a setting opens them, because of [CVE-2025-11147](https://security-tracker.debian.org/tracker/CVE-2025-11147), a script hole that was reported there.
- **It passes no connection through.** That would cache nothing and let any client reach any host. Whoever needs it names the hosts.

## License

[Apache License 2.0](LICENSE) for what is in this repository. The program in the image has its own license, as Debian ships it.
