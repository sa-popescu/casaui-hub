# Casa UI Hub

Casa UI Hub keeps Casa UI working while Home Assistant restarts or updates.

Without it, a restart of Home Assistant (an update, a configuration change,
a crash) takes Casa UI down with it for a minute or more: the app cannot
open, and no light can be switched. With the hub in front of Casa UI's
address:

- the app opens as usual, from the hub's copy of its files;
- nobody is signed out: the hub checks and renews sessions exactly as Home
  Assistant does, with Home Assistant's own keys, so the sessions are still
  valid when Home Assistant is back;
- lights and switches that reach Home Assistant through MQTT (Zigbee2MQTT,
  Tasmota, ESPHome over MQTT...) keep working and keep showing their real
  state, sensors and motion detectors included;
- TP-Link / Tapo plugs and Tuya local devices (switches, lights and fans:
  on and off) keep working too, with the credentials Home Assistant already
  stores, and so do lights made from one of them;
- Gree air conditioners added in Casa UI keep working too: on, off, mode
  and temperature, with their real state;
- live cameras of the WebRTC Camera integration (the streams of
  `go2rtc.yaml`, the baby monitor included) keep playing: the hub starts its
  own go2rtc and the player reconnects to it after a few seconds. When Home
  Assistant is back, whoever still watches through the hub keeps the
  picture until they reconnect; the hub's go2rtc stops once nobody uses it;
- Home Assistant's own automations that the hub can carry out keep running:
  a motion light or a button that switches a light still works (see
  Automations below);
- everything else shows its last state, or "unavailable" for devices the hub
  cannot reach, and Casa UI says that Home Assistant is restarting;
- when Home Assistant is back, Casa UI moves back to it by itself; after an
  outage longer than 5 minutes the administrators get a notification
  saying how long it lasted.

While Home Assistant runs, the hub only passes everything through.

## Setup

1. Install and start the app. It needs the MQTT broker app (Mosquitto) for
   devices; without one it still keeps the app open.
2. Point Casa UI's address at the hub instead of Home Assistant. With the
   Cloudflared app, change the additional host of Casa UI's hostname to
   `http://<hub hostname>:8099` (the hostname is on the app's Info page, for
   example `a0b1c2d3-casaui-hub`). Other reverse proxies: the same, port 8099.
3. Home Assistant must trust the hub as a proxy: Settings > System > Network
   (or `http:` in YAML) with `use_x_forwarded_for: true` and the apps'
   network `172.30.33.0/24` among `trusted_proxies`. A Cloudflare tunnel
   setup usually has this already.

Home Assistant's own address (and its companion app) is not changed.

To reach the hub on the home network without a tunnel, give port 8099 a
host port on the Network tab and open `http://<Home Assistant IP>:<port>`.

## Options

- `discovery_prefix`: the MQTT discovery prefix, `homeassistant` unless it
  was changed in the MQTT integration.
- `mqtt_host`, `mqtt_port`, `mqtt_username`, `mqtt_password`: only for a
  broker the Supervisor does not offer. Left empty, the Mosquitto app's
  settings are used.
- `local_automations`: run Home Assistant's automations that the hub can
  carry out while Home Assistant is down (on by default).
- `cameras`: play the cameras of `go2rtc.yaml` with the hub's own go2rtc
  while Home Assistant is down (on by default). On the home network they
  play over WebRTC on port 8556 (TCP and UDP) of the Home Assistant host;
  elsewhere over the websocket, as with Home Assistant.
- `health_reports`: while the home is linked, tell Casa UI support at
  app.casaui.com how the home is doing, every 15 minutes (on by default):
  Home Assistant's version and whether it runs, the operating system and
  board, disk use, the relay round trip, how often the
  connection dropped, and the internet speed (measured against
  app.casaui.com twice a day, a few megabytes each way). Never anything from
  the home's data. Turned off, the console only sees whether the home is
  connected.
- `log_level`.

## Linking the home to a Casa UI account

Open the app's page in Home Assistant (Settings › Apps › Casa UI Hub › Open
web UI). While the home is not linked it shows a code (valid 15 minutes, a
new one comes by itself). Tap "Open app.casaui.com with this code", create
your account or sign in, check that the fingerprint is the one the page
shows, and confirm. On a home that already has Casa UI, Settings › Casa UI
account does the same. The page refuses a code for a home that is already
linked (other people join through an invite at app.casaui.com).

Right after linking, the hub installs Casa UI. On a home that never had it,
Home Assistant restarts once, then the hub adds the Casa UI integration
itself (as Settings › Devices & services › Add integration › Casa UI would).
The page shows when it is done.

Home Assistant only sees each visitor's own address when it trusts the hub
as a proxy (Setup, step 3). Without that the hub sends no forwarding header
(Home Assistant would refuse every request) and Home Assistant sees the hub's
address instead.

## Casa UI updates

Once the home is linked to a Casa UI account (see `cloud`) and its plan is
active, the hub asks app.casaui.com for the newest Casa UI release every half
hour (and 90 s after it starts). The answer is signed by the account service
with the key that signs the licenses; the hub checks that signature with the
public key it carries, downloads the release (`casaui.zip`), checks it
against the signed SHA-256, unpacks it next to the installed
copy, checked again (Casa UI's manifest, the release's version), and swapped
in. The copy it replaces stays as `.casaui_hub/previous` (in the configuration folder, never in custom_components) until
the next update. Then Casa UI is asked to bring it into use: most releases
only reload Casa UI; when one needs Home Assistant to restart, the hub
restarts it itself: at once after an administrator's "Install now",
otherwise within a minute or so, never between 22:00 and 08:00, and after
waiting up to 20 minutes while someone watches a camera. The app, the
lights and the cameras keep working through the restart, and open Casa UI
pages reload onto the new release by themselves.

Homes get releases on one of two channels. The product owner's homes are on
**beta** and get each release as soon as it is published; every other home
is on **stable** and gets a release only after it ran fine on a beta home for
3 days and no home rolled it back.

**Automatic rollback.** After an install the hub watches the new release
start: 90 seconds after the reload (or after Home Assistant's next restart,
for a release that needs one) it asks Home Assistant for the state of Casa
UI's integration. Loaded means the release is verified, and the hub says so
to app.casaui.com with its next look. When Casa UI failed to load (a setup
error, or still retrying after 10 minutes), or Home Assistant has not come
back 15 minutes after going down, the hub puts `.casaui_hub/previous` back
(the failed copy is kept as `.casaui_hub/failed`), restarts Home Assistant
(when it is up), tells the admins, never installs that version again on this
home, and reports the rollback to app.casaui.com, which then keeps that
release off the stable channel. The watch carries on across a hub restart.

The checks every 30 minutes install nothing between 22:00 and 08:00 (Home
Assistant's time zone). Restarting the hub checks again about 90 seconds
later and installs a waiting release at once, at any hour, and so does an
administrator's "Install now" on the update card in Casa UI's Settings.

What the hub knows about the update (installed and latest version, waiting
for 08:00, installing, verified or rolled back, last error) is shown by Casa UI as the update entity
`update.casa_ui`, in Casa UI's Settings and in Home Assistant's own update
list. The hub sends it as the event `casaui_hub_updates` and keeps it in
`.casaui_hub/updates.json` in the configuration folder; "Install now" fires
`casaui_hub_update_now`. The hub's health (`/casaui_hub/health`) shows the
same.

## Automations

While Home Assistant is down, the hub runs the automations it can, from
Home Assistant's own `automations.yaml` and packages, so there is nothing to
set up twice. An automation qualifies when it is enabled in Home Assistant,
has a trigger the hub can see (the state of a device the hub hears itself,
such as a Zigbee motion sensor or button over MQTT or a Wi-Fi plug, a fixed
time, a time pattern), and switches at least one light, switch or fan the
hub reaches.

Inside such an automation the hub understands `choose`, `if`, conditions
(state, numeric state, template, time, trigger, and/or/not), `variables`,
`delay`, `stop`, and `turn_on` / `turn_off` / `toggle` of lights, switches
and fans, with templates (`states()`, `is_state()`, `state_attr()`, `now()`,
`trigger`). Other actions (a notification, a script) are skipped. Entities
the hub does not hear (helpers, for example) keep their last state.

The log lists the automations it runs each time Home Assistant goes down.
While Home Assistant runs, the hub runs nothing; the one exception is a
"for" wait that began while Home Assistant was down (no motion for a
minute, then the light goes off): Home Assistant never saw it start, so the
hub finishes it through Home Assistant, if it ends within 15 minutes.

## Security

- The hub's access to Home Assistant's configuration folder can write, for
  one purpose: installing Casa UI releases into `custom_components/casaui`
  (see Casa UI updates), next to its own `.casaui_hub/` folder (the copy
  being installed, the copy replaced, the update status). It writes nothing
  else there.
- A Casa UI release is installed only when app.casaui.com signed it (the
  license key) and the download matches the signed SHA-256. Releases are
  served only to a linked home with an active plan, on requests signed with
  the hub's own key.
- The hub reads Home Assistant's auth store (`.storage/auth`), read-only, to
  check sessions while Home Assistant is down. It never writes it, never
  creates a user or a session, and refuses what Home Assistant refuses:
  unknown or revoked sessions, expired ones, inactive users, system users,
  and users limited to the home network when they connect from outside.
- For the Wi-Fi devices it reads, also read-only, the config entries of the
  `tplink`, `tuya_local` and `switch_as_x` integrations and nothing else,
  and keeps none of it on disk. It talks to those devices only while Home
  Assistant is down.
- For Gree air conditioners it reads, read-only, Casa UI's list of units
  (`.storage/casaui.gree`: address and key of each unit) and uses the Gree
  protocol code of the Casa UI integration installed in Home Assistant
  (`custom_components/casaui/gree_protocol.py`), the same code Home Assistant
  runs. It talks to the units only while Home Assistant is down.
- For live cameras it reads `go2rtc.yaml` (read-only), passes only its
  `streams` to its own go2rtc (a private temporary file, deleted when Home
  Assistant is back) and serves them only for a signed-in session, through a
  signed address that lasts 30 seconds, as Home Assistant does. go2rtc's own
  API is reachable only inside the hub.
- Signing in with a password needs Home Assistant; only existing sessions
  continue.
- The Casa UI account: the hub's key for it is made on the device
  (`/data/cloud/identity.pem`, readable only by the hub) and never leaves
  it; the account service keeps only its public half. Every call the hub
  makes is signed with it. Unlinking deletes the key.
- The app's page (ingress) answers only Home Assistant's Supervisor, which
  lets only signed-in administrators through. Casa UI calls the hub's
  account commands with a key the hub writes at each start in
  `.casaui_hub/bridge.json` in the configuration folder (readable only by
  its owner), removed when the hub stops.
- Five failed session renewals from an address in five minutes block that
  address for five minutes.
- Without Home Assistant, the hub carries out only `turn_on`, `turn_off` and
  `toggle` for the lights, switches and fans it reaches (MQTT, TP-Link,
  Tuya local), and on/off, mode and temperature for Gree air conditioners,
  for a signed-in user or one of Home Assistant's automations.
  Everything else is refused.
- The hub keeps, in its own storage, the last states and the last replies
  Home Assistant gave to read-only requests of each user (rooms, names,
  settings), so it can show them during a restart. They are in the app's
  backups like any app data.

## What is not covered yet

- Other devices Home Assistant talks to itself (cloud devices, other
  climate devices, media): they show "unavailable" during the restart.
- Automations with other triggers (sun, zones, events, devices the hub does
  not hear) or other actions (notifications, climate, media): they pause
  during a restart.
