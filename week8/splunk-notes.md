# Splunk Notes (Week 8)

## Lab setup

- Installed Splunk Enterprise (60-day trial license; becomes a Free license afterwards with alerting and authentication disabled).
- Uploaded the Splunk Search Tutorial sample data (`tutorialdata.zip`) to index `main` through Settings, Add Data, Upload.
- Check: `index=main sourcetype=access_combined_wcookie` returns 39,532 events (set the time range to cover Nov 2026).

![First search: stats count by status](screenshots/splunk-first-search.png)

## Commands used

### stats
- Purpose: aggregate results, optionally grouped by a field.
- Example: `index=main sourcetype=access_combined_wcookie | stats count by status`
- Result: 9 status codes, 200 is 34,282 of 39,532 events.
- When I'd use it: counting events per user, host, IP or status.

### sort
- Purpose: order results.
- Example: `... | stats count by status | sort - count` (the minus sign means descending).
- When I'd use it: ranking the noisiest sources or codes.

### top
- Purpose: most common values of a field, with count and percent.
- Example: `index=main sourcetype=access_combined_wcookie | top limit=5 clientip`
- Result: busiest client was 87.194.216.51 with 1,036 requests (2.6%).
- When I'd use it: spotting the busiest sources quickly.

![Top 5 client IPs](screenshots/splunk-top-clientip.png)

### table
- Purpose: show chosen fields as columns.
- Example: `index=main sourcetype=access_combined_wcookie status=404 | table _time clientip status`
- Result: 690 events.
- When I'd use it: clean event lists for evidence in a write-up. It lists raw events and does not aggregate.

![404 events as a table](screenshots/splunk-404-events.png)

### timechart
- Purpose: aggregate over time.
- Example: `index=main sourcetype=access_combined_wcookie status=404 | timechart span=1d count`
- When I'd use it: trends over time, such as failed logins per day.

## HTTP status codes seen

- 2xx success: 200
- 4xx client errors: 400 bad request, 403 forbidden, 404 not found, 406 not acceptable, 408 request timeout
- 5xx server errors: 500 internal error, 503 service unavailable, 505 HTTP version not supported

## Dashboard: `http_status_codes`

![http_status_codes dashboard](screenshots/splunk-dashboard.png)

| Panel | Search | Chart type | Why |
|-------|--------|------------|-----|
| HTTP Status Codes (log scale) | `... \| stats count by status` | Column chart, log Y-axis | Comparing categories; the log scale keeps small error counts visible next to the 200s |
| Top 5 client IPs | `... \| top limit=5 clientip` | Statistics table | Exact counts and percentages read best as a table |
| 404 errors over time | `... status=404 \| timechart span=1d count` | Line chart | Change over time |

### Mistake I fixed

The 404 panel first showed a flat line because I had saved it from a `table _time clientip status` search. `table` lists raw events, so the chart plotted the status value (always 404). `timechart` counts events per time bucket, which is what a trend needs.

### Reading the 404 trend

About 100 per day from Nov 23 to Nov 28. The first and last points are partial days, so they are not real drops.

## To add after the Intro to Dashboards course

- What dashboard inputs (time range pickers, filters) do
- What a drilldown is
- One best practice from the course
