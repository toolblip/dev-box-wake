# dev-box-wake

Wakes a paused cloud dev machine shortly before its scheduled jobs. The only workflow is `.github/workflows/wake-xx.yml`. It uses one repository secret, `INSTABOX_API_KEY_<MACHINE>` (one per server), and does nothing else.
