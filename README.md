# oryx — service deployment repo

Oryx runs media services that need its RTX 3080. It was wiped in December 2026:
FKS is off it for now (its workflow stays here, manual dispatch only), and the
live crypto bot runs on princess from `nuniesmith/crypto`.

| Service | Deploy | Where |
|---|---|---|
| Parlour | **Media Deploy** (`media-deploy.yml`, manual) | `/home/actions/media`, port 8585 on the tailnet |
| Emby | **Media Deploy** with **emby** set to `update` or `restore` | same folder, ports 8096 and 8920 |
| Immich | **Media Deploy** with **immich** ticked | same folder, port 2283 on the tailnet |

Films, shows, music, books and photos stay on sullivan, mounted here over Samba at
`/mnt/sullivan/media`. Databases and caches stay on oryx's own disk. See
[docs/GITHUB_SECRETS.md](docs/GITHUB_SECRETS.md) for the secrets.

## Host setup

1. The `actions` user, in the `docker` group, with the public half of this
   repo's `SSH_KEY` secret (`nuniesmith/scripts`, `src/setup/generate-secrets.sh`).
2. Docker with the NVIDIA runtime.
3. sullivan's share, mounted as `actions` (`nuniesmith/scripts`, `src/smb`):

   ```bash
   sudo bash mount-smb-shares.sh --server sullivan --share media \
     --address 10.0.0.49 --user smb-oryx --uid "$(id -u actions)" --gid "$(id -g actions)"
   ```

If sullivan is down when oryx boots, nothing here starts, on purpose:
with empty folders they would mark every title as deleted. Run Media Deploy once
sullivan is back.

## Parlour's settings

They are in `docker-compose.yml`, and the secret ones in `/home/actions/media/.env`,
where Media Deploy makes them once.

**Who is asking.** Parlour takes princess's word (100.118.181.48) for which device a
request comes from. To check it, play something on a phone and open **Server →
Sessions** in Parlour. The card shows the phone's own 100.x address, with no "as
reported by proxy" note. If there is a note and it names 172.x.0.1, Tailscale hides
princess behind Docker's own address
([why](https://github.com/tailscale/tailscale/issues/10205)). Then run this on oryx:

```bash
tailscale debug prefs | grep -A3 AdvertiseRoutes   # must say null: no exit node, no subnet router
sudo tailscale set --snat-subnet-routes=false
```

Emby and Immich see the devices' own addresses from then on too. Never run it on
princess: it is an exit node, and devices going out through it would lose the internet.

**The import of Emby's watch history** needs a key. In Emby, open **Advanced → Api
Keys** and add one for Parlour. This asks for it and puts it in `.env`:

```bash
sudo -u actions bash -c 'F=/home/actions/media/.env; read -rsp "Emby API key: " K; echo
  sed -i "/^PARLOUR_EMBY_API_KEY=/d" $F; echo "PARLOUR_EMBY_API_KEY=$K" >> $F'
```

Run Media Deploy, and use **Server → Library → Emby import** in Parlour. Delete the
key in Emby once Emby is retired.

**Keep a copy of `PARLOUR_INTEGRATION_KEY`** from `.env` in a password manager. It
encrypts the API keys saved under **Server → Integrations**, and database backups
don't hold it. Without it those keys have to be entered again.

Sonarr and Radarr send `PARLOUR_WEBHOOK_TOKEN`, also from `.env`, as the header
`X-Parlour-Token` ([how](https://github.com/nuniesmith/parlour/blob/main/docs/REQUESTS.md)).

## Moving Parlour from sullivan

Export on sullivan. The files land on the share, so oryx can read them:

```bash
sudo -u actions bash -euc '
  umask 077; X=/mnt/media/backup/parlour-move; mkdir -p $X
  docker exec parlour-db pg_dump -U parlour -Fc parlour > $X/parlour.dump
  for v in artwork podcasts; do
    docker run --rm -v sullivan_parlour_$v:/from:ro postgres:17 tar -cf - -C /from . > $X/$v.tar
  done; ls -lh $X'
```

Then run Media Deploy with **restore** ticked. It replaces oryx's Parlour data,
so repeat both steps for the final move. Stop Parlour on sullivan before the
final export, or anything watched in between is lost. The export holds password
hashes: delete `parlour-move` afterwards.

## Moving Emby from sullivan

The copy keeps sullivan's server identity, users and watch history, so never
run both at once: apps can't tell them apart. Stop Emby on sullivan and export:

```bash
docker stop emby
sudo -u actions bash -euc '
  umask 077; X=/mnt/media/backup/emby-move; mkdir -p $X
  docker run --rm -v sullivan_emby_data:/from:ro postgres:17 tar -cf - --exclude=./cache -C /from . > $X/config.tar.part
  mv $X/config.tar.part $X/config.tar; ls -lh $X'
```

Run Media Deploy with **emby** set to `restore`, then check that films play from
`http://100.113.72.63:8096`. To go back, run `docker stop emby` on oryx and
`docker start emby` on sullivan. Remove Emby from sullivan's compose file only
after the move works, and delete `emby-move` then: it holds password hashes.

## Immich

The photos live on sullivan: `photos/originals` is the library from before
Immich, which Immich can only read, and `photos/immich` holds phone uploads.
The database, thumbnails and converted videos stay on oryx.

Copy the photos from freddy to sullivan. Run this on freddy; the originals
there are only read:

```bash
ssh sullivan 'df -h /mnt/media'; du -sh /mnt/1tb/photos/originals
docker run --rm -v /mnt/1tb/photos/originals:/s:ro alpine tar -cf - -C /s . |
  ssh sullivan 'docker run --rm -i -v /mnt/media/photos:/d alpine sh -c "mkdir -p /d/originals && tar -xf - -C /d/originals && chown -R $(id -u actions):$(id -g actions) /d"'
```

Then compare every byte. Both lines must be the same:

```bash
SUM='cd /s && find . -type f -exec sha256sum {} + | sort | sha256sum'
docker run --rm -v /mnt/1tb/photos/originals:/s:ro alpine sh -c "$SUM"
ssh sullivan "docker run --rm -v /mnt/media/photos/originals:/s:ro alpine sh -c '$SUM'"
```

Run Media Deploy with **immich** ticked, then straight away:

1. Open `http://100.113.72.63:2283` and create the admin account.
2. Administration → Settings → Video Transcoding → Hardware Acceleration: NVENC.
3. Administration → External Libraries: add `/photos/originals` and scan it.

Faces and search use the RTX 3080 without any setting.

## Retired services

| Service | Retired | Replaced by |
|---|---|---|
| `crypto-bot` | 2026-10-25 | The spawner-managed `crypto-regime` bot in the FKS stack. Removed from this repo so no deploy here can ever run a second trader. Its state stays on disk in `~/oryx/data/crypto-bot`. |
| `btc-recorder` | 2026-11-05 | The FKS `btc` recorder (lake `/srv/fks-lake/raw/binance/usdm/btc`), which recorded beside it from 2026-10-26. The 10-27..11-04 comparison matched every liquidation (9,373 of 9,373). Its pre-lake history (10-14..10-25) was copied into the lake with sha256 verification. The original recording stays on disk in `~/oryx/data/btc-recorder`. |

With both retired, this repo has no push-triggered deploy of its own.
`stop-standalone-crypto.yml` and `stop-btc-recorder.yml` are the one-off
workflows that stopped them (idempotent, manual dispatch).
