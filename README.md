# Playfish for Unraid

The Unraid template for [Playfish](https://github.com/playfish-org/playfish): it plays your movies, series, music, audiobooks and live TV in the browser and on TVs, and can find and download new titles too. Everything runs in one container. The image is on GitHub's registry: `ghcr.io/playfish-org/playfish-server`.

## Install

Once the template is in Community Applications, search Apps for Playfish.

Until then, copy the template to the flash drive and add it:

```sh
cd /boot/config/plugins/dockerMan/templates-user
wget -O my-playfish.xml https://raw.githubusercontent.com/playfish-org/unraid-templates/main/playfish.xml
```

Then Docker, Add Container, and pick `playfish` under Template.

Open Playfish's Web UI. Setup asks whether Playfish should also find and download new titles, then for your media folders and the first admin account.

### Downloading

- **Media** must be read-write, and the downloads (`/data/torrents`) on the same share as the library, so imports can hardlink.
- Forward the **Torrent** port (6881, TCP and UDP) on your router for faster downloads.
- For indexers behind Cloudflare, install FlareSolverr from Apps and enter its address (`http://<server>:8191`) under Download settings → General.

### Media on other machines

Mount the shares on Unraid (for example with the Unassigned Devices plugin, under `/mnt/remotes`), then point Playfish's Media at them, or add another path for them.

### GPU

For converting video on an Intel or AMD GPU, set Playfish's GPU to `/dev/dri`.
