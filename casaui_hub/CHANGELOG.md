# Changelog

## 0.16.7 - 2026-12-15

- The hub notices a link to app.casaui.com that the network dropped without
  closing it: after two unanswered pings (about a minute and a half) it
  connects again, instead of leaving the home unreachable for minutes.
- Between attempts to reach app.casaui.com the hub waits at most a minute
  instead of five, so a home is back soon after an outage, with a random
  share of the pause so that homes do not all come back at once.

## 0.16.6 - 2026-12-14

- An add-on's web interface can be opened through app.casaui.com: the hub
  passes the add-on's session on to Home Assistant, for the add-on's own
  address only, and never in a Casa UI support visit.

## 0.16.5 - 2026-12-14

- The hub keeps one copy of each camera player file, the newest, whatever the
  query it was asked with. Casa UI 1.124.1 asks for them with a query that
  changes every hour, which would have left a new copy each hour.

## 0.16.4 - 2026-12-10

- A restart the hub asks for is not asked for a second time when the
  Supervisor answers 502 because Home Assistant was already going down (seen
  on the first automatic restart, into Casa UI 1.121.0).

## 0.16.3 - 2026-12-10

- The update status tells Casa UI that the hub restarts Home Assistant by
  itself, so Casa UI's update card shows a restart button only while the
  hub really owes one (Casa UI 1.121.0).

## 0.16.2 - 2026-12-09

- While Home Assistant restarts the hub also answers Casa UI's own camera
  socket (`/api/casaui/camera/ws`, Casa UI 1.118.0) from its go2rtc, as it
  does WebRTC Camera's; a viewer on it counts as watching a camera.

## 0.16.1 - 2026-12-09

- The hub gives the camera back to Home Assistant within 20 seconds after
  Home Assistant returns, even while a screen still watches through the
  hub (it reconnects to Home Assistant by itself). Before, it kept the
  camera for up to an hour, and a Tapo camera then gave Home Assistant no
  picture, so every other screen stayed on "Connecting".

## 0.16.0 - 2026-12-09

- A Casa UI release that needs Home Assistant to restart no longer waits for
  someone to restart it: the hub restarts Home Assistant itself, at once
  after an administrator's "Install now", otherwise at its next look (within
  a minute), never between 22:00 and 08:00, and after waiting up to 20
  minutes while someone watches a camera. The admins no longer get a
  "restart needed" notice.

## 0.15.4 - 2026-12-09

- Live cameras during a Home Assistant restart also work with WebRTC Camera
  3.7.0, which signs the camera socket together with its stream
  (`/api/webrtc/ws?url=bebe`). The stream cannot be changed after signing.

## 0.15.3 - 2026-12-09

- Tapping the notice that Casa UI support asks for access opens Settings ›
  Casa UI account, where the request is answered (with Casa UI 1.112.0 or
  newer; before that it opens Settings).

## 0.15.2 - 2026-12-09

- When Casa UI support asks for access, the home's administrators get the
  notice on their phones again: Home Assistant refused it (wrong importance
  level), so it was only visible in Casa UI's settings.

## 0.15.1 - 2026-12-08

- The health report no longer asks the Supervisor for CPU and memory, which
  an app may not read: each refusal was a warning in the Supervisor's log.

## 0.15.0 - 2026-12-08

- The Casa UI console sees how the home is doing, never its data: Home
  Assistant's version and whether it runs, the operating system and board,
  disk, CPU and memory use, the relay round trip, how often the connection
  dropped, and the internet speed. Sent every 15 minutes while the home is
  linked, and when the console asks.
- Internet speed is measured against app.casaui.com twice a day (a few
  megabytes each way), or when the console asks.

## 0.14.0 - 2026-12-08

- Casa UI support access, allowed by the home: Casa UI support can ask for
  access; an administrator allows it from Casa UI (Settings › Casa UI
  account) for 1 hour, 24 hours or 3 days, or ends it at any time. The hub
  makes a temporary Home Assistant administrator "Casa UI support" and
  deletes it when the access ends. Support sessions through the relay are
  accepted only while the access allowed in this home runs.
- Everything support does is in a log the home's administrators read in Casa
  UI: the request, who allowed it, each time support opened the home and from
  where, each Home Assistant action it took, and the end.
- The hub tells app.casaui.com its own version too.

## 0.13.0 - 2026-12-08

- Automatic rollback: after installing a Casa UI release the hub checks that
  Casa UI loads (after the reload, or after Home Assistant's next restart).
  If it does not, or Home Assistant stays down 15 minutes, the hub puts the
  previous copy back, restarts Home Assistant, tells the admins and never
  installs that version again on this home.
- The hub tells app.casaui.com which version runs and whether it started or
  was rolled back. Releases now come on two channels: the owner's home gets
  them first (beta); other homes get a release once it ran fine there for 3
  days (stable).
- Ready for a second signing key: the hub sends app.casaui.com the public
  keys it trusts, and accepts licenses and releases signed by any of them.
  It carries the second key (kept offline by the owner) next to the first.

## 0.12.0 - 2026-12-08

- Anyone can install the hub: it is published as prebuilt images
  (ghcr.io/sa-popescu/casaui-hub-aarch64 and -amd64) in the public app
  repository github.com/sa-popescu/casaui-hub.
- The hub's page shows a link code as soon as it opens, until the home is
  linked; no tap, no option. The `link_code` option (a code in the log) is
  gone.
- Right after linking, the hub installs Casa UI (also at night). On a home
  that never had Casa UI it restarts Home Assistant once and adds the Casa UI
  integration itself, so there is nothing to do by hand. Its page shows the
  install.
- A new Home Assistant, not set up for a reverse proxy, refused every request
  the hub passed on from app.casaui.com (it carried X-Forwarded-For). The hub
  now checks whether Home Assistant trusts it and sends that header only then.
- Installing on a home with no custom_components folder works.

## 0.11.0 - 2026-12-08

- The hub's own page in Home Assistant (Open web UI): links the home to a
  Casa UI account with a code, in English or Romanian. It is the first step
  on a new home, where Casa UI comes only once the home is linked.
- Casa UI's Settings › Casa UI account asks the hub through a bridge file
  (.casaui_hub/bridge.json in the configuration folder: the hub's address
  and a key made at each start), however Casa UI is opened.
- A code on a home that is already linked is refused: it would add a
  person, which invites at app.casaui.com do.

## 0.10.1 - 2026-12-07

- Tasks the hub starts in the background (Home Assistant back up, cameras
  taking over during a restart, closing the stand-in sessions, the update
  status, a device disconnect) are held until they finish; Python could
  otherwise drop one half way.

## 0.10.0 - 2026-12-07

- Casa UI's update card works again: the hub tells Home Assistant what it
  knows (installed, newest, waiting for 08:00, installing, error), which
  Casa UI shows as its own update entity (update.casa_ui). The status is also
  kept in .casaui_hub/updates.json in the configuration folder.
- "Install now" in Casa UI's Settings asks the hub to install the waiting
  release at once, also during the quiet hours (an administrator chose to).

## 0.9.0 - 2026-12-07

- Casa UI updates come from app.casaui.com, no longer from GitHub releases
  (Casa UI's releases are no longer built on GitHub). The hub of a linked
  home with an active plan asks for the newest release, installs it only
  when the account service's signature (the license key) and the archive's
  SHA-256 check out, and keeps the quiet hours and the backup as before.
- The `github_token` option is gone; the token saved there is dropped.

## 0.8.4 - 2026-12-07

- Tapo plugs: the hub stops reading them as soon as Home Assistant's web
  server answers again while it starts. A Tapo plug keeps one session per
  client, so the hub and Home Assistant signing in at the same time broke
  each other's session and both logged "Response status is 403" on every
  restart.

## 0.8.3 - 2026-12-07

- Casa UI updates: the copy being installed and the one it replaced are kept
  in .casaui_hub/ in the configuration folder, no longer in
  custom_components, where Home Assistant tried to load the old copy too and
  Casa UI did not start after the next restart. A hub start moves copies left
  there by 0.7.x-0.8.2 aside.

## 0.8.2 - 2026-12-06

- Casa UI account: the log says when an app opens a session through the
  relay, when it is encrypted, and why one was refused or ended. A bad
  message from one app now ends only that session.

## 0.8.1 - 2026-12-06

- Casa UI updates: the release archive is now read to the end; before, only
  its first piece was read, so every install failed the SHA256SUMS check.

## 0.8.0 - 2026-12-06

- Casa UI account: the home can be linked to an account at app.casaui.com
  and opened from anywhere through Casa UI's relay, end-to-end encrypted
  between the app and the hub. Nothing is sent until an administrator
  links the home (option `link_code`, see the documentation).
- The hub checks a signed license daily; the subscription belongs to the
  home and is shared by everyone linked to it.

## 0.7.1 - 2026-12-06

- Restarting the hub installs a waiting Casa UI release at once, also at
  night; the checks every 30 minutes still wait for the morning.

## 0.7.0 - 2026-12-06

- Casa UI updates from the private repository: with the new `github_token`
  option the hub installs new Casa UI releases itself (checked against
  their SHA256SUMS, the old copy kept aside, never at night) and asks Casa
  UI to reload. A release that needs Home Assistant to restart is announced
  to the admins instead.
- The hub's access to the configuration folder can now write, only for
  `custom_components/casaui`.

## 0.6.1 - 2026-12-06

- Cameras: when Home Assistant is back, whoever still watches through the
  hub keeps the picture; the hub's go2rtc stops once nobody watches it (at
  most an hour later), so the picture no longer drops a second time.
- A player that connects while the hub's go2rtc is still starting waits a
  few seconds for it instead of being refused.
- go2rtc's own warnings go to the hub's log (camera passwords hidden), and
  an unexpected go2rtc exit is logged. The log also says when Casa UI
  connects to the hub, when a camera socket is signed or refused, and why.
- Wi-Fi plugs (Tapo): their connections are closed when Home Assistant is
  back ("Unclosed client session" no longer logged).

## 0.6.0 - 2026-12-06

- When Home Assistant was down for more than 5 minutes, the administrators
  get a Casa UI notification once it is back: how long, since when, and
  that the hub kept things working. Short restarts stay silent. The outage
  start is kept on disk, so a hub restart does not lose it.
- The hub checks that the Supervisor's watchdog for Home Assistant is on
  (it restarts a crashed or hung Home Assistant) and warns in its log and
  health when it is off.

## 0.5.0 - 2026-12-06

- Live cameras keep playing while Home Assistant restarts: the hub starts
  its own go2rtc with the streams of `go2rtc.yaml` and answers the WebRTC
  Camera player (`/api/webrtc/ws`, signed per session); the player
  reconnects to it by itself. WebRTC on port 8556 at home. Option `cameras`
  (on by default).
- The camera players' scripts (/webrtc/, /local/*.js) are kept too, so a
  camera page opens during a restart.

## 0.4.0 - 2026-12-06

- Gree air conditioners added in Casa UI keep working while Home Assistant
  restarts: on, off, mode and temperature, with their state read every 15
  seconds. The hub uses the Gree code of the installed Casa UI integration
  and Casa UI's own settings for each unit (beeper, display light).

## 0.3.1 - 2026-12-06

- Websockets other than Home Assistant's own (/api/websocket) pass through
  again: the cameras' live view (/api/webrtc/ws) could not open through the
  hub, because the hub forwarded it as a plain request.

## 0.3.0 - 2026-12-06

- Home Assistant's own automations keep running during a restart when the
  hub can carry them out: triggered by a device the hub hears (Zigbee motion
  sensors and buttons over MQTT, Wi-Fi plugs) or by the clock, and switching
  lights, switches or fans the hub reaches. Motion lights keep working. A
  "for" wait that began during the restart is finished through Home
  Assistant once it is back. Option `local_automations` (on by default).
- The hub also takes over its devices when it starts while Home Assistant is
  down (a host reboot), after a minute.

## 0.2.1 - 2026-12-06

- The hub checks whether Home Assistant answers on /auth/providers, which needs
  no token. The old check on /api/ made Home Assistant log an invalid login
  from the hub every 5 seconds, and with IP banning on it could have banned
  the hub's address.

## 0.2.0 - 2026-12-06

- Wi-Fi plugs and switches keep working while Home Assistant restarts:
  TP-Link / Tapo (the tplink integration) and Tuya local devices (on/off of
  switches, lights and fans), with the credentials Home Assistant already
  stores, plus lights made from a switch ("Change device type of a switch").
  The hub talks to them only while Home Assistant is down and polls their
  state every 15 seconds.

## 0.1.3 - 2026-12-06

- While Home Assistant starts, it answers before Casa UI is loaded: the hub
  now keeps answering until Home Assistant says it is running, and serves the
  app's own copy instead of Home Assistant's early "not found".

## 0.1.2 - 2026-12-06

- Fixed: Home Assistant refused the hub's state and registry requests (their
  ids were sent out of order), so the hub followed no states.

## 0.1.1 - 2026-12-06

- Reads Zigbee2MQTT 2.x templates (`{% if "key" in value_json %}...`), so
  motion sensors, batteries and illuminance stay live too.
- Logs what Home Assistant refuses and how many states and devices it follows.

## 0.1.0 - 2026-12-06

- First version: the hub stands in front of Casa UI's address, passes
  everything to Home Assistant while it runs, and while it restarts serves
  the app, renews sessions, answers Home Assistant's websocket API and
  controls MQTT lights and switches.
