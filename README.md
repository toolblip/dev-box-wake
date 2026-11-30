# dev-box-wake

Wakes paused cloud dev machines shortly before their scheduled jobs. One workflow per server: `wake-xx.yml` and `wake-b13.yml`, each using its own repository secret `INSTABOX_API_KEY_<MACHINE>`. Nothing else runs here.
