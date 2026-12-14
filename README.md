# dev-box-wake

Wakes paused cloud dev machines, either for a scheduled job or on demand.

- `box-wake.yml` — on demand and the only one mba uses. `gh workflow run box-wake.yml -f machine=xx|b13`. No cron, so nothing resumes by itself.
- `wake-xx.yml`, `wake-b13.yml` — the older per-server files that resume 20 min before each box's scheduled tasks. Both are **disabled**; leave them that way unless the boxes run schedules again.

Each server has its own repository secret `INSTABOX_API_KEY_<MACHINE>`, restricted to Machines Read and Write. Nothing else runs here.
