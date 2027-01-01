# Playfish and Blofish for Unraid

Unraid templates for [Playfish](https://github.com/playfish-org/playfish) (plays your library in the browser and on TVs) and [Blofish](https://github.com/playfish-org/blofish) (finds, downloads and organises it). The images are on GitHub's registry: `ghcr.io/playfish-org/…`.

| Template | What it is |
|---|---|
| `playfish.xml` | Playfish. Works on its own, or with Blofish |
| `blofish.xml` | Blofish |
| `blofish-torrent.xml` | Blofish's torrent client (needed by Blofish) |
| `blofish-mount.xml` | Optional: mounts NFS/SMB shares from other machines |

## Install

Once the templates are in Community Applications, search Apps for Playfish or Blofish.

Until then, copy a template to the flash drive and add it:

```sh
cd /boot/config/plugins/dockerMan/templates-user
wget -O my-playfish.xml https://raw.githubusercontent.com/playfish-org/unraid-templates/main/playfish.xml
```

Then Docker, Add Container, and pick `playfish` under Template.

### Blofish

Blofish's containers talk to each other by name, so they go on one Docker network:

1. In Unraid's terminal: `docker network create fish`
2. Settings, Docker (with Docker stopped): set "Preserve user defined networks" to Yes, so the network is kept after a reboot.
3. Install `blofish-torrent`, then `blofish` (and `blofish-mount` if you use network shares), each on the `fish` network.

To use Playfish with Blofish, put Playfish on the `fish` network too and enter `http://blofish:7979` at Playfish's setup.

### GPU

For converting video on an Intel or AMD GPU, set Playfish's GPU to `/dev/dri`.
