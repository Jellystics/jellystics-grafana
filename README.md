# Jellystics Grafana Dashboard

Grafana dashboard for [Jellystics](https://github.com/Jellystics/Jellystics) — Jellyfin statistics tracker.

<img width="2048" height="1222" alt="Design sans titre" src="https://github.com/user-attachments/assets/e63be0aa-c563-4e12-b6d7-eebc3457013a" />

## Prerequisites

- Jellystics running and accessible
- An API key created in Jellystics: **Settings → API Keys**

---

## Import

**Dashboards → Import → Upload JSON file** → select `dashboards/jellystics.json`

Select your Prometheus datasource and click Import.

---

## Prometheus scrape config

```yaml
scrape_configs:
  - job_name: jellystics
    static_configs:
      - targets: ['your-jellystics-host:3000']
    authorization:
      credentials: YOUR_API_KEY
    scrape_interval: 60s
```

---

## Metrics

| Metric | Type | Description |
|---|---|---|
| `jellyfin_total_plays` | counter | Total plays all time |
| `jellyfin_total_duration_seconds` | counter | Total watch time in seconds |
| `jellyfin_total_users` | gauge | Number of users |
| `jellyfin_total_libraries` | gauge | Number of libraries |
| `jellyfin_active_sessions` | gauge | Currently active sessions |
| `jellyfin_plays_by_user_total{user}` | counter | Plays per user |
| `jellyfin_hours_by_user_total{user}` | counter | Watch hours per user |
| `jellyfin_plays_by_library_total{library}` | counter | Plays per library |
| `jellyfin_plays_by_media_type_total{type}` | counter | Plays by type (Movie/Series/Audio/Other) |
| `jellyfin_plays_by_client_total{client}` | counter | Plays by client app |
| `jellyfin_plays_by_playback_method_total{method}` | counter | Direct play vs transcode |
| `jellyfin_plays_by_hour{hour}` | gauge | All-time plays per hour of day (0–23) |
| `jellyfin_plays_by_day_of_week{day}` | gauge | All-time plays per day (0=Sun…6=Sat) |
| `jellyfin_heatmap_plays{day,hour}` | gauge | All-time heatmap data |
| `jellyfin_item_play_count{name,type}` | gauge | Top 50 most played items |
| `jellyfin_completed_plays_total` | counter | Plays watched to completion (>= 90%) |
| `jellyfin_abandoned_plays_total` | counter | Plays abandoned (< 90%) |
| `jellyfin_completion_rate_percent` | gauge | Completion rate as percentage |
| `jellyfin_items_by_type_total{type}` | gauge | Library inventory by type |
| `jellyfin_unwatched_items_by_type{type}` | gauge | Unwatched items by type |
| `jellyfin_binge_sessions_total` | counter | Binge sessions (3+ episodes in one day) |
