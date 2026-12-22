# Jellystics Grafana Dashboard

Grafana dashboard for [Jellystics](https://github.com/Jellystics/Jellystics) — Jellyfin statistics tracker.

<img width="2048" height="1222" alt="Design sans titre" src="https://github.com/user-attachments/assets/e63be0aa-c563-4e12-b6d7-eebc3457013a" />

## Requirements

- Jellystics with the `jellystics_*` metrics (the metrics v2 exporter)
- Grafana 11.5 or newer, with a Prometheus datasource (Prometheus 2.33 or newer)
- An API key created in Jellystics: **Settings → API Keys**

---

## Import

**Dashboards → New → Import → Upload JSON file** → select `dashboards/jellystics.json`, pick your Prometheus datasource and click Import.

The dashboard uid is `jellystics-main-v2`; importing it again replaces the previous version. The old v1 dashboard (`jellystics-main-v1`) is not touched, you can delete it once you have switched.

Variables at the top of the dashboard:

| Variable | Use |
|---|---|
| `datasource` | Prometheus datasource |
| `user` | Filters the panels that have a `user` label (multi-select, All by default) |
| `library` | Filters the panels that have a `library` label |
| `jellystics_url` | Address of your Jellystics, used by the **Open Jellystics** link (default `http://localhost:3000`) |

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

The exporter computes its numbers from the database and keeps the result for 30 seconds, so scraping more often than every 30 s brings nothing. With a 60 s scrape interval, the time-series panels use a 5 minute minimum interval.

---

## How the metrics behave

All `jellystics_*` series are **gauges**. They are derived from the playback history (the same data and rules as the Jellystics UI), not incremented by events, so they can go **down** after a purge, a restore or a re-import.

- To chart a change over time, subtract the value one interval before: `sum(metric) - sum(metric offset $__interval)`. A purge shows as a negative bar.
- Do not use `increase()` or `rate()`: they treat a decrease as a counter reset and show a false spike. `delta(metric[$__interval])` is not exact either: it misses the change between two consecutive windows and extrapolates the rest.
- The first value of a new series (a new user or library) is not counted by the per-user and per-library panels.
- Top items, the heatmap and the hour / weekday charts are cumulated over the whole history and do not follow the dashboard time range (their titles say so).

The v1 `jellyfin_*` metrics are still exported for now, so existing dashboards and alerts keep working. The dashboard only uses the ones that have no `jellystics_*` equivalent yet (top items, heatmap, completion, binge, inventory, `jellyfin_plays_by_hour`, `jellyfin_plays_by_day_of_week`).

---

## Metrics

### Totals

| Metric | Description |
|---|---|
| `jellystics_views` | Counted views (>= 30 s watched), all time |
| `jellystics_clicks` | Playback attempts, all time |
| `jellystics_watch_seconds` | Watch time in seconds, all time |
| `jellystics_paused_seconds` | Time spent paused, all time |
| `jellystics_pauses` | Number of pauses |
| `jellystics_seeks` | Number of seeks (plays recorded by the Jellystics plugin only) |
| `jellystics_last_play_timestamp_seconds` | End of the most recent play (unix time) |
| `jellystics_playback_rows` | Rows in the playback history table |
| `jellystics_database_size_bytes` | Size of the Jellystics PostgreSQL database |

### Breakdowns

Each dimension has a `_views` and a `_watch_seconds` series.

| Metric | Label |
|---|---|
| `jellystics_user_views`, `jellystics_user_watch_seconds` | `user` |
| `jellystics_library_views`, `jellystics_library_watch_seconds` | `library` |
| `jellystics_media_type_views`, `jellystics_media_type_watch_seconds` | `type` (Movie, Series, Audio) |
| `jellystics_client_views`, `jellystics_client_watch_seconds` | `client` (top 50) |
| `jellystics_play_method_views`, `jellystics_play_method_watch_seconds` | `method` (DirectPlay, DirectStream, Transcode) |
| `jellystics_user_play_method_views` | `user`, `method` |

### Playback quality (views)

| Metric | Label | Description |
|---|---|---|
| `jellystics_origin_views` | `origin` | `local`, `remote` or `unknown` |
| `jellystics_hw_accel_views` | `hw_accel` | Hardware acceleration, `none` when not used |
| `jellystics_video_range_views` | `video_range` | SDR, HDR10, DOVI… |
| `jellystics_audio_language_views` | `language` | Audio language |
| `jellystics_subtitle_language_views` | `language` | Subtitle language, `none` when off |
| `jellystics_transcode_reason_views` | `reason` | A view can count in several reasons |
| `jellystics_bitrate_avg_bps` | `play_method` | Average stream bitrate, bit/s |
| `jellystics_source_views` | `source` | Data source: tracker, plugin or import |

Playback quality fields only exist for plays recorded since the tracking capture was introduced; older plays count as `unknown` / `none`.

### Live and exporter health

| Metric | Label | Description |
|---|---|---|
| `jellystics_live_sessions` | `user`, `client`, `play_method`, `state` | Active sessions, `state` is `playing` or `paused` |
| `jellystics_exporter_cache_age_seconds` | | Age of the snapshot served by this scrape |
| `jellystics_exporter_collect_seconds` | | Time the last snapshot took to compute |
| `jellystics_exporter_query_errors` | `section` | Failed queries in the last snapshot (0 = healthy) |

### v1 metrics (kept for compatibility)

| Metric | Description |
|---|---|
| `jellyfin_total_plays`, `jellyfin_total_duration_seconds`, `jellyfin_total_users`, `jellyfin_total_libraries` | Global totals |
| `jellyfin_active_sessions` | Currently active sessions |
| `jellyfin_plays_by_user_total{user}`, `jellyfin_hours_by_user_total{user}` | Per user |
| `jellyfin_plays_by_library_total{library}` | Per library |
| `jellyfin_plays_by_media_type_total{type}`, `jellyfin_plays_by_client_total{client}`, `jellyfin_plays_by_playback_method_total{method}` | Per type, client, method |
| `jellyfin_plays_by_hour{hour}`, `jellyfin_plays_by_day_of_week{day}`, `jellyfin_heatmap_plays{day,hour}` | Time patterns (all time; day 0 = Sunday) |
| `jellyfin_item_play_count{name,type}` | Top 50 most played items |
| `jellyfin_completed_plays_total`, `jellyfin_abandoned_plays_total`, `jellyfin_completion_rate_percent` | Completion (>= 90 % of the runtime) |
| `jellyfin_items_by_type_total{type}`, `jellyfin_unwatched_items_by_type{type}` | Library inventory |
| `jellyfin_binge_sessions_total` | Days with >= 3 episodes of one series by one user |

Most of the `_total` series are typed as counters, but all of them are recomputed from the database and can go down: treat them like gauges.

---

## Dashboard sections

Overview · Users · Content & libraries · Playback quality & transcoding · Activity (all time) · Library inventory · Exporter health.

The *Activity heatmap* is a table coloured per cell (weekday × hour), because Grafana's native heatmap panel needs a time axis and this data is categorical.
