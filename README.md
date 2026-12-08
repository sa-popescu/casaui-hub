# Casa UI for Home Assistant

[Casa UI](https://casaui.com) is a home app on top of Home Assistant: one
address for your whole home, from anywhere, with a 30-day trial.

This repository holds only **Casa UI Hub**, the Home Assistant app (add-on)
that installs Casa UI and links your home to your Casa UI account.

## Install

[![Add this repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsa-popescu%2Fcasaui-hub)

1. Tap the button (or add `https://github.com/sa-popescu/casaui-hub` under
   Settings › Apps › App store › Repositories).
2. Install **Casa UI Hub** and start it.
3. Open it (**Open web UI**): it shows a code. Tap "Open app.casaui.com
   with this code", create your account, confirm.

The hub then installs Casa UI and adds it to Home Assistant by itself
(Home Assistant restarts once). Needs Home Assistant OS or Supervised.

Casa UI is proprietary software; see [LICENSE](LICENSE). Not affiliated
with the Open Home Foundation or Nabu Casa. Security reports:
security@casaui.com.
