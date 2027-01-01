# Frontier Radio API

Fork of `KIMB-technologies/Radio-API` providing a self-hosted Frontier
Silicon/Nuvola directory and shared favorites for the Auna and Hama internet
radios on the Germany home LAN and at YJ Janosch Home (China).

## Repositories and ownership

- Local repo: `/home/janosch/DEV/audio/frontier-radio-api`
- `origin`: `git@github.com:jttdev/frontier-radio-api.git`
- `upstream`: `https://github.com/KIMB-technologies/Radio-API.git`
- Keep upstream-facing application changes separable where practical.
- `php/`, `utils/`: upstream application and container source.
- `deploy/minipc-germany-01/`: production Compose stack and deployment runbook.
- `deploy/yj-janosch-home/`: second instance in CT 103 `utility-yj-janosch-home`
  (`10.18.0.13`), which pulls `table.json` and the lists from Germany every
  5 minutes. Germany is the master for favorites; runbook in its `README.md`.
  China DNS for the directory hosts is the Mihomo gw's `hosts:` block
  (`infra-configs/proxy-rules/mihomo/yj-janosch-home.yaml`), not the UDM.
- Germany DNS belongs to
  `/home/janosch/DEV/infra/infra-configs/unifi/sites/germany/main.tf`, not this
  repo. Load the `unifi-network` skill before changing it.
- CS-806 native Airable radios use the separate Python CONNECT adapter:
  `deploy/cs806/README.md` (shared favorites under Popular stations, routing,
  service installation, protocol tests). Do not register them as Frontier radios.
- Frontier podcast episode lists preserve feed order after playback, with 100
  episodes per page and a `Next Page` link. `*` marks unplayed episodes; played
  episodes stay in place. Keep responses below the firmware's 200-item limit.

## Production topology

- Host: SSH alias `minipc-germany-01`, LAN address `10.3.0.12`.
- Server checkout: `/home/janosch/frontier-radio-api`.
- Container: `minipc-germany-01-radio-api-1`.
- Boot/recovery owner: `frontier-radio-api.service`; it waits for the exact
  `10.3.0.12` address, recreates the container, and verifies the XML endpoint.
- HTTP and HTTPS bind only to `10.3.0.12`; no DNS service runs on the mini-PC.
- Management UI: `http://10.3.0.12/gui/`.
- Every radio that browses a directory uses one shared GUI profile and
  therefore receives the same favorites. The Skytune unit is the exception: it
  browses nothing and holds its own synced copy of the list (see "Skytune
  radios"). Do not commit GUI codes or radio auth tokens.
- `CONF_FORCE_LANGUAGE: ger` serves the directory in German to every radio.
  The devices ask for English (`dlang=eng`) whatever language their own UI is
  set to, so without it the menu renders in English.
- Runtime state is file-backed JSON under ignored
  `deploy/minipc-germany-01/data/`; cached logos and generated TLS material live
  under ignored `deploy/minipc-germany-01/media/`. Never commit either directory.

The Germany UDM resolves only these compiled-in directory hosts to
`10.3.0.12`:

- `auna.wifiradiofrontier.com`
- `auna2.wifiradiofrontier.com`
- `hama.wifiradiofrontier.com`
- `hama2.wifiradiofrontier.com`
- `pri.logon.wifiradiofrontier.com`
- `airable.wifiradiofrontier.com`
- `www.mediayou.net` (MediaYou favorites only; keep `data2.mediayou.net` public)

Do not override `time.wifiradiofrontier.com` or
`update.wifiradiofrontier.com`; the radios still use the public services for
time and firmware updates.

## Known radios

| Device | Radio ID / Wi-Fi MAC | Current IP | Protocol |
| --- | --- | --- | --- |
| Auna NE-6146T11 | `00226141ED60` / `00:22:61:41:ed:60` | `10.3.101.133` | legacy XML, `/setupapp/fs/`, `fver=4` |
| Auna NE-6146T11 | `002261963228` / `00:22:61:96:32:28` | `10.3.101.29` | legacy XML, `/setupapp/fs/`, `fver=4` |
| Hama DIT2000M | `002261336690` / `00:22:61:33:66:90` | `10.3.103.49` | legacy XML, `/setupapp/hama/`, `fver=6`, `ven=hama12` |
| Auna IR-130 (`10009125`) | `ACA2132A1A7A` / `ac:a2:13:2a:1a:7a` | `10.3.101.111` | MediaYou, `/embedded/GetMyMediaU_sn4.asp` |
| Auna IR-130 (`10009125`, Skytune) | `28A1EBFD12B8` / `28:a1:eb:fd:12:b8` | `10.3.101.7` | Skytune, device-local presets, no portal |
| Auna Radio Gaga (`10022781`) | `00226126DD38` / `00:22:61:26:dd:38` | `10.3.103.224` | legacy XML, `/setupapp/auna/`, `fver=4`, `ven=una1` |
| Auna Radio Gaga (`10022781`) | `002261F9D326` / `00:22:61:f9:d3:26` | `10.3.103.214` | legacy XML, `/setupapp/auna/`, `fver=4`, `ven=una1` |
| Auna Worldwide Stereo (`10031867`) | `00226156CA74` / `00:22:61:56:ca:74` | `10.3.103.10` | legacy XML, `/setupapp/auna/`, `fver=6`, `ven=una10` |
| Auna, no model number on the device (YJ Janosch Home) | `002261E53A24` (unverified) / `00:22:61:e5:3a:24` | `10.18.1.100` (fixed lease) | legacy XML, `/setupapp/grandtradestar/` (hosts `grandtradestar{,2}.wifiradiofrontier.com`) |
| Auna Harvard IR (YJ Janosch Home) | `4C09FA2A6D32` / `4c:09:fa:2a:6d:32` | `10.18.1.101` (fixed lease) | Airable JSON, firmware `ir-cui-FS2340-0000-0154_V4.5.14.294626-1A14`, DHCP hostname `Harvard` |

`10.3.x.x` addresses are the Germany LAN, `10.18.x.x` YJ Janosch Home. A radio
that starts out at YJ Janosch Home registers there first, under a local code
that the next Germany sync wipes. It is therefore registered on the Germany
instance as well, by replaying its own request against `10.3.0.12`, and then
merged into the shared profile through the GUI, so both instances know it. For a
legacy-XML radio the replay is its `loginXML.asp?mac=` request. For an Airable
JSON radio it is any request with `Authorization: base64("<RID>:x")`: only the
part before the colon is read (`Auth::getRadioID()`), and the RID is the
12-hex Wi-Fi MAC, uppercased.

Two NE-6146T11 units and two Radio Gaga units are in service; the pair-mates
are identical in protocol and differ only by identity. The two Radio Gagas sit
at adjacent addresses, `10.3.103.224` and `10.3.103.214`, so read an IP twice
before filtering on it. Neither Radio Gaga's radio ID was read off its device
screen; both are the Wi-Fi MAC, which is the pattern every other row follows,
because a legacy-XML registration transmits only the `mac=` token. The NE-6146T11 reports firmware
`ir-mmi-FS2026-0500-0429` / `2.9.10.EX63197-1A1`. The Hama reports
`3.139-gb28882e8`. IPs are operational observations; verify them in UniFi
before filtering logs or captures. The legacy XML protocol carries no model
string — only `ven` and `fver` — so a model name generally has to be read off
the device information screen or matched from the Auna article number. The
exception is the NE-6146T11, which announces a DHCP hostname of
`NE-6146T11 <radio-id>`: UniFi therefore names the model and the radio ID
together, without touching the device. Other models do not — the Worldwide
Stereo appears only as `InternetRadio` with the Frontier Silicon OUI.

The legacy-XML Auna models use two different vendor paths — the NE-6146T11
takes `/setupapp/fs/`, the Radio Gaga and the Worldwide Stereo
`/setupapp/auna/` — so a log filter written for one will silently miss the
other. All paths are served by the same host records, which are already
redirected, so a further Auna model needs no DNS work.

Anchor `ven` matches: `ven=una1` is a prefix of `ven=una10`, so a substring
filter for the Radio Gaga also catches the newer model and an exact-match
filter for `una1` silently drops it. Grep for `ven=una1&` / `ven=una1$` or the
full `ven=una10` when separating the two.

The article number does not determine the protocol. Two units carry Auna
article `10009125`: the older one speaks MediaYou, the newer one ships Skytune
firmware and has no MediaYou menu at all. They are told apart by Wi-Fi OUI —
`ac:a2:13` for the MediaYou unit, `28:a1:eb` (Etek Technology) for the Skytune
one, which announces the DHCP hostname `iRadio-<last-6-hex>`. Identify a new
radio from what it actually requests, not from the article number.

## Skytune radios

Skytune is the successor to the MediaYou/mediaU portal on the Magic Systech
family. There is nothing to redirect: the firmware keeps its favorites in a
device-local preset store instead of fetching a directory, so it never
contacts this server for browsing and no DNS record applies to it. The store
is edited over plain HTTP on the radio itself, which serves a frameset
"DEVICE MANAGEMENT" UI on port 80:

- `GET /cgi-bin/EN/cgi?CL=0` lists presets; each row's name and URL sit in
  `readonly` inputs, so read them from the raw HTML, not the rendered text.
- `POST /cgi-bin/EN/cgi?CA=0;CI=<index>` appends one preset
  (`channel_name`, `channel_url`; 47 and 255 characters).
- `GET /cgi-bin/EN/cgi?CD=0;CI=<index>` deletes one preset. Indices are
  0-based and the list closes up after each delete, so repeatedly deleting
  index 0 empties it.

`deploy/minipc-germany-01/sync-skytune-presets.sh <radio-ip> <serial>` mirrors
the shared list onto such a radio; re-run it on the host serving the radio
(the mini-PC, or CT 103 with `RADIO_API_BASE`/`RADIO_API_DATA` at YJ Janosch
Home, see `deploy/yj-janosch-home/README.md`) after every favorites change, since the device holds its own copy and nothing syncs it
back. The radio displays presets in stored order, so the script sorts them
case-insensitively by name. Stations flagged `proxy` are pointed at
`mediayou.php?action=stream`, which needs the radio's serial in
`CONF_MEDIAYOU_DEVICES` even though it never browses the MediaYou directory;
the rest get the same direct stream URLs the Frontier radios use. Station IDs
in those proxy URLs come from the position in the stored list, so re-run the
script after reordering `radios_2.json`, not just after adding a station.

## Identity model

Do not conflate these identifiers:

- Radio ID: the 12-hex value shown in the device information screen.
- Physical MAC: the hyphenated/colon-separated Wi-Fi interface address.
- Legacy XML `mac=` parameter: a 28–40-hex authentication token generated by
  the radio; it is neither of the above. Discover it from a real request and
  do not commit it.
- Newer Airable JSON devices use `rid=`.
- GUI code: the five-character local profile/login code generated when an
  identity first reaches Radio-API.

The short-lived “Access Code” displayed by original Airable/Nuvola firmware
belongs to the upstream portal and is not the Radio-API GUI code. A device's
previous association with the original portal does not matter after the exact
directory hostname is redirected locally.

Magic Systech/MediaYou radios are separate from both Frontier protocols. Their
`SER2` value is the 12-hex physical Wi-Fi MAC. Map it to a shared profile with
`CONF_MEDIAYOU_DEVICES`; do not add it to the Frontier identity table. Skytune
radios reuse that same 12-hex Wi-Fi MAC as their serial, but only to authorize
the stream proxy — they generate no GUI code and get no `table.json` entry,
because they never register.

To put another device on the shared favorites, let it register locally, log
into its newly generated GUI code, then use the supported GUI **Merge** form
to merge it into the existing shared profile. Do not edit the identity data
files manually.

## Current shared favorites

The live GUI/runtime data is the source of truth; verify it before making a
scripted update. Changing this list also means re-running
`sync-skytune-presets.sh`, which does not follow along on its own. The current
baseline is:

Every station carries vendored artwork from
`deploy/minipc-germany-01/station-logos/`. The two TLS-only streams need
`proxy=yes`; so does AsiaFM, which is proxied only to drop its ICY metadata
(see the `nometa` invariant below). Everything else reaches its stream over
plain HTTP.

| ID | Name | Proxy | Stream URL |
| --- | --- | --- | --- |
| 1000 | AsiaFM Cantonese | yes | `http://yyt.asiafm.net:8000/asiafm` |
| 1001 | Radio Swiss Jazz | no | `http://stream.srg-ssr.ch/srgssr/rsj/aac/192` |
| 1002 | KCEA 89.1 Big Band | no | `http://streaming.rubinbroadcasting.com/kcea` |
| 1003 | Die Maus | no | `http://wdr-diemaus-live.icecast.wdr.de/wdr/diemaus/live/mp3/128/stream.mp3` |
| 1004 | WDR 2 Rheinland | no | `http://wdr-wdr2-rheinland.icecast.wdr.de/wdr/wdr2/rheinland/mp3/128/stream.mp3` |
| 1005 | WDR COSMO | no | `http://wdr-cosmo-live.icecast.wdr.de/wdr/cosmo/live/mp3/128/stream.mp3` |
| 1006 | Superfly FM | no | `http://web.stream.superfly.fm/superfly-live/stream/mp3` |
| 1007 | SomaFM Seven Inch Soul | no | `http://ice3.somafm.com/7soul-128-mp3` |
| 1008 | Solar Radio | no | `http://listen-msmn.sharp-stream.com/solarhigh.mp3` |
| 1009 | Starpoint Radio | no | `http://stream2.hippynet.co.uk:8084/stream.mp3` |
| 1010 | GOODLIFE | yes | `https://gestream.fr/g-radio-hd.mp3` |
| 1011 | The Face Radio | yes | `https://the-face-radio.radiocult.fm/stream` |
| 1012 | Radio Swiss Pop | no | `http://stream.srg-ssr.ch/srgssr/rsp/aac/192` |
| 1013 | WEFUNK Radio | no | `http://s-09.wefunkradio.com:8000/wefunk64.mp3` |
| 1014 | hr1 | no | `http://dispatcher.rndfnk.com/hr/hr1/rheinmain/high` |
| 1015 | 1LIVE | no | `http://wdr-1live-live.icecast.wdr.de/wdr/1live/live/mp3/128/stream.mp3` |
| 1016 | Radio Swiss Classic | no | `http://stream.srg-ssr.ch/srgssr/rsc_de/aac/192` |
| 1017 | TOGGO Radio | no | `http://radio.toggo.de/live/mp3-192` |
| 1018 | Radio TEDDY | no | `http://streamtdy.ir-media-tec.com/live/mp3-128/web/play.mp3` |
| 1019 | SomaFM Space Station Soma | no | `http://ice3.somafm.com/spacestation-128-mp3` |
| 1020 | SomaFM Mission Control | no | `http://ice3.somafm.com/missioncontrol-128-mp3` |

Station IDs are list indices plus 1000 and can change if the stored list is
reordered.

## Station-management invariants

- Use the GUI where possible. A radio-list POST replaces the entire list;
  scripted updates must submit every existing row plus the new/changed rows,
  or they silently delete the omitted stations.
- Put shared stations in a category named exactly `Favoriten` (or the English
  `Favorites`). That category is promoted to the radio's top level. This
  deployment uses `Favoriten`, because the category name is data and is not
  translated — unlike the surrounding menu, which `CONF_FORCE_LANGUAGE`
  handles. Keep every row on one spelling. A list mixing both promotes only
  `Favoriten` to the top level, leaving the `Favorites` rows reachable just one
  level deeper under `Radiosender`, while MediaYou puts both under a single
  folder — so the two protocols disagree about what "favorites" contains.
- Use short ASCII display names for maximum firmware and GUI compatibility.
  `Inner::filterName()` strips characters outside its limited Unicode range;
  Chinese station names can be lost.
- HTTP MP3/AAC streams normally work direct (`proxy=no`). Use the Radio-API
  proxy for HTTPS streams that legacy firmware cannot negotiate.
- The Docker NGINX proxy forwards the physical radio's user agent upstream.
  Some providers reject `NSPlayer/8.0.0.3801`; Qingting's AsiaFM MP3 endpoint
  returns HTTP 403 for it even though ordinary curl succeeds. AsiaFM's current
  direct AAC endpoint above accepts it.
- Test the exact radio user agent and require actual audio bytes, not only a
  nominal HTTP status. A timeout after receiving bytes is expected for an
  endless stream:

  ```bash
  ssh -o BatchMode=yes minipc-germany-01 \
    "curl -sSL -A 'NSPlayer/8.0.0.3801' --max-time 5 -o /dev/null \
    -w '%{http_code} %{content_type} %{size_download}\n' '<stream-url>'"
  ```

- Do a GET test; many Icecast/Shoutcast servers return 400 to HEAD requests.
- NGINX's internal stream proxy does not chase upstream redirects, so a
  redirecting URL must never be combined with `proxy=yes`. Prefer the reverse:
  a plain-`http://` entry point with `proxy=no`, which lets the radio follow
  the 302 itself. SRG is the worked example — `http://stream.srg-ssr.ch/srgssr/
  rsj/aac/192` redirects to a rotating `livestreaming-node-N` over plain HTTP
  and needs no proxy, which beats pinning a node that later disappears. Never
  leave a 302 response counted as “working.”
- ARD/WDR streams must stay `proxy=no` and keep their plain-`http://`
  `icecast.wdr.de` entry point. They answer with a single 302 to a
  per-request, token-signed `*.rndfnk.com` node; the radio follows that hop
  itself and the whole chain stays HTTP, so no TLS is needed. The SRG trick of
  pinning the resolved node does not transfer here — the token expires. The
  `icecastssl.wdr.de` variants work in curl but add a TLS hop for no benefit.
- A `logo` value that does not start with `http` renders the generic
  `media/default.png`, so every station without artwork looks identical.
  Prefer the original Frontier 150x150 assets — they are drawn for these
  displays. They cannot be linked directly:
  `assets.wifiradiofrontier.com` is a CNAME to `airable.wifiradiofrontier.com`,
  which the UDM overrides to `10.3.0.12`, so the whole LAN — including the
  container that would cache the logo — resolves the asset CDN to this server
  and gets a 303. Vendor the PNG under `deploy/minipc-germany-01/station-logos/`
  and point `logo` at `http://10.3.0.12/station-logos/<file>.png`. The upstream
  directory is still live and serves the artwork and station metadata to a
  synthetic `mac`; lookup recipe and provenance in that directory's README.
- A station may set `nometa` to suppress its ICY metadata, for streams whose
  now-playing text the firmware cannot render — CJK titles on a font that lacks
  the glyphs, or metadata that is malformed at source. `stream.php` then routes
  it to the `/proxy-nometa/` location, which clears the `Icy-MetaData` request
  header so the upstream never interleaves metadata, and hides `icy-metaint`.
  The display falls back to the station name from the directory. It only takes
  effect together with `proxy=yes`, since the stripping happens in the proxy,
  and it is per station: other proxied stations keep their now-playing text.
  AsiaFM is the live example — it sends truncated multi-byte UTF-8 in
  `StreamTitle` that no client can decode.
- HTTPS proxying requires both `proxy_ssl_server_name on` and
  `proxy_ssl_name`; preserve the SNI handling in `utils/nginx.conf`.

## Onboarding and diagnosis

1. Confirm the device and current IP in UniFi.
2. Have the user open Internet Radio → Station List while watching logs:

   ```bash
   ssh -o BatchMode=yes minipc-germany-01 \
     'docker logs -f --since 1m minipc-germany-01-radio-api-1 2>&1'
   ```

3. If it still goes upstream, capture only that client's DNS and HTTP(S)
   traffic on its serving AP to learn the exact compiled-in hostname. Add a
   temporary AP public key only for the capture and remove it immediately.
4. Add only the verified hostname as a UniFi A record to `10.3.0.12`; do not
   guess vendor hosts or redirect the entire parent domain.
5. Reopen Station List so Radio-API registers the real XML token/RID and
   exposes a local GUI code.
6. Merge the new local profile into the shared profile through the GUI.
7. Verify the physical device—not a simulated curl—fetches `Favoriten`,
   searches a station ID, and starts playback.

For an empty favorites list, first verify the physical request path. The Auna
uses `pri.logon.wifiradiofrontier.com`, while the Hama uses the `hama`/`hama2`
hosts. Correct data under an identity that never reaches this server has no
effect.

A radio that reaches this server but is not yet merged shows a characteristic
log signature: `loginXML.asp?token=0` immediately followed by
`Search.asp?sSearchtype=3&Search=<16-digit id>`, repeating. That long numeric
is an upstream Frontier station ID left in the device's stored presets; the
local directory has no such ID and answers `Kein Eintrag zu dieser ID gefunden!`
(`No item found for this ID!` without `CONF_FORCE_LANGUAGE`; local station IDs
are the 1000–2999 range). It means the identity registered under
its own empty profile — merge it, then re-save the presets on the device,
because the old preset slots keep pointing at the dead upstream IDs.

Step 6 can be driven without a browser, since `CONF_ALLOWED_DOMAIN=all` leaves
the GUI on a plain session cookie. This still goes through the supported merge
form and `Id::mergeRadios()`, not a hand-edit of `table.json`:

```bash
ssh -o BatchMode=yes minipc-germany-01 '
  J=$(mktemp)
  curl -sS -c "$J" -b "$J" -X POST -d "code=<NEW_CODE>" "http://10.3.0.12/gui/?login" -o /dev/null
  curl -sS -c "$J" -b "$J" -X POST -d "active=yes" -d "code=<SHARED_CODE>" \
    "http://10.3.0.12/gui/?merge" | grep -oE "color:(green|red);\">[^<]*"
  rm -f "$J"'
```

Expect `Merge set!`. Confirm by fetching `?go=initial` as the new device's
`mac=` token: the last menu entry must read `GUI-Code: <SHARED_CODE>`, which is
the cheapest proof that the identity now resolves to the shared profile.

## Deploy and verify

Deploy tracked changes only through git: commit and push locally, then pull
and rebuild on the mini-PC. Never copy tracked source files directly.

```bash
ssh -o BatchMode=yes minipc-germany-01 '
  cd /home/janosch/frontier-radio-api &&
  git pull --ff-only &&
  docker compose -f deploy/minipc-germany-01/compose.yaml build radio-api &&
  sudo deploy/minipc-germany-01/install-service.sh
'
```

After application changes, check both the legacy XML paths and the newer
Airable JSON path. After DNS changes, run `make plan-germany` from
`/home/janosch/DEV/infra/infra-configs/unifi` and require a no-op plan after
apply. Basic production checks:

```bash
dig @10.3.0.1 hama.wifiradiofrontier.com A +short
dig @10.3.0.1 pri.logon.wifiradiofrontier.com A +short
curl -fsS http://10.3.0.12/setupapp/iden/asp/BrowseXML/loginXML.asp?token=0
ssh -o BatchMode=yes minipc-germany-01 \
  'systemctl is-active frontier-radio-api.service frontier-radio-api-health.timer &&
   docker ps --filter name=minipc-germany-01-radio-api-1'
```

See `deploy/minipc-germany-01/README.md` for the canonical deployment runbook.
