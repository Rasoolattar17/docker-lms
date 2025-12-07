# How to Check Logs When Data is Sent to Grafana Cloud

**Date:** November 15, 2024  
**Purpose:** Monitor Grafana Agent logs to see when data is being sent

---

## 🔍 Quick Commands

### 1. View Recent Logs

```bash
# View last 50 lines of logs
docker logs custom-grafana-agent --tail 50

# View last 100 lines
docker logs custom-grafana-agent --tail 100
```

### 2. Follow Logs in Real-Time (Recommended)

```bash
# Watch logs as they happen (live monitoring)
docker logs custom-grafana-agent -f

# Press Ctrl+C to stop
```

### 3. Filter for Data Sending Events

```bash
# See only remote_write related logs
docker logs custom-grafana-agent -f | grep -i "remote\|WAL\|scrape"

# See only successful sends
docker logs custom-grafana-agent -f | grep -i "WAL watcher\|Replaying WAL"

# See only errors
docker logs custom-grafana-agent -f | grep -i "error\|failed"
```

---

## 📊 What to Look For in Logs

### ✅ Good Signs (Data is Sending)

**1. WAL Watcher Started:**
```
msg="Starting WAL watcher" queue=...
url=https://prometheus-prod-43-prod-ap-south-1.grafana.net/api/prom/push
```

**2. Replaying WAL (Sending Queued Data):**
```
msg="Replaying WAL" queue=...
```

**3. Done Replaying (Data Sent):**
```
msg="Done replaying WAL" duration=...
```

**4. Scrape Manager Active:**
```
msg="scrape manager started"
```

### ❌ Bad Signs (Data Not Sending)

**1. Errors:**
```
level=error msg="non-recoverable error"
err="server returned HTTP status 404"
```

**2. Connection Issues:**
```
err="connection refused"
err="timeout"
```

**3. Authentication Errors:**
```
err="401 Unauthorized"
err="403 Forbidden"
```

---

## 🎯 Detailed Monitoring Commands

### Monitor Data Sending in Real-Time

```bash
# Watch for WAL operations (data sending)
docker logs custom-grafana-agent -f 2>&1 | grep -E "WAL|remote_write|scrape"
```

**What You'll See:**
- Every 15 seconds: New scrape operations
- Continuously: WAL watcher sending data
- Periodically: "Replaying WAL" when catching up

### Monitor with Timestamps

```bash
# View logs with timestamps
docker logs custom-grafana-agent -f --timestamps

# Filter with timestamps
docker logs custom-grafana-agent -f --timestamps | grep -i "WAL\|remote"
```

### Count Data Sending Events

```bash
# Count how many times data was sent (last hour)
docker logs custom-grafana-agent --since 1h 2>&1 | grep -c "Replaying WAL"

# Count scrape operations
docker logs custom-grafana-agent --since 1h 2>&1 | grep -c "scrape"
```

---

## 📝 Example Log Output

### Normal Operation (Data Sending)

```
ts=2025-11-15T08:00:00.123Z caller=dedupe.go:112 component=remote 
msg="Starting WAL watcher" queue=5cc0d7-0128ff 
url=https://prometheus-prod-43-prod-ap-south-1.grafana.net/api/prom/push

ts=2025-11-15T08:00:00.456Z caller=dedupe.go:112 component=remote 
msg="Replaying WAL" queue=5cc0d7-0128ff

ts=2025-11-15T08:00:15.789Z caller=instance.go:355 
msg="scrape manager started"

ts=2025-11-15T08:00:15.890Z caller=scrape.go:1234 
msg="Scrape completed" job=cadvisor duration=0.123s

ts=2025-11-15T08:00:15.901Z caller=scrape.go:1234 
msg="Scrape completed" job=node_exporter duration=0.045s
```

### What This Shows

- **08:00:00** - WAL watcher started (ready to send data)
- **08:00:00** - Replaying WAL (sending queued data)
- **08:00:15** - Scrape manager started (collecting metrics)
- **08:00:15** - Scraped cAdvisor (container metrics collected)
- **08:00:15** - Scraped Node Exporter (system metrics collected)

---

## 🔄 Continuous Monitoring Script

### Create a Monitoring Script

```bash
cat > /opt/moodle-manual-setup/monitor-logs.sh << 'SCRIPT'
#!/bin/bash

echo "=== Grafana Agent Log Monitor ==="
echo "Watching for data sending events..."
echo "Press Ctrl+C to stop"
echo ""

docker logs custom-grafana-agent -f 2>&1 | while read line; do
    # Highlight important events
    if echo "$line" | grep -q "WAL watcher\|Replaying WAL"; then
        echo -e "\033[32m[DATA SENDING] $line\033[0m"
    elif echo "$line" | grep -q "Scrape completed"; then
        echo -e "\033[36m[SCRAPE] $line\033[0m"
    elif echo "$line" | grep -q "error\|failed"; then
        echo -e "\033[31m[ERROR] $line\033[0m"
    else
        echo "$line"
    fi
done
SCRIPT

chmod +x /opt/moodle-manual-setup/monitor-logs.sh
```

**Run the script:**
```bash
/opt/moodle-manual-setup/monitor-logs.sh
```

---

## 📈 Advanced Log Analysis

### View Logs from Specific Time

```bash
# Last 10 minutes
docker logs custom-grafana-agent --since 10m

# Last hour
docker logs custom-grafana-agent --since 1h

# Since container started
docker logs custom-grafana-agent --since 0
```

### Search for Specific Events

```bash
# Find all WAL replay events
docker logs custom-grafana-agent 2>&1 | grep "Replaying WAL"

# Find all scrape completions
docker logs custom-grafana-agent 2>&1 | grep "Scrape completed"

# Find all errors
docker logs custom-grafana-agent 2>&1 | grep -i error

# Find data sending to specific URL
docker logs custom-grafana-agent 2>&1 | grep "api/prom/push"
```

### Count Events Over Time

```bash
# Count scrapes in last hour
docker logs custom-grafana-agent --since 1h 2>&1 | grep -c "Scrape completed"

# Count WAL replays (data sends)
docker logs custom-grafana-agent --since 1h 2>&1 | grep -c "Replaying WAL"

# Count errors
docker logs custom-grafana-agent --since 1h 2>&1 | grep -ci error
```

---

## 🎯 Quick Verification Commands

### Is Data Being Sent Right Now?

```bash
# Check last 20 lines for sending activity
docker logs custom-grafana-agent --tail 20 | grep -E "WAL|remote|scrape"
```

### When Was Data Last Sent?

```bash
# Find last WAL replay (data send)
docker logs custom-grafana-agent 2>&1 | grep "Replaying WAL" | tail -1

# Find last scrape
docker logs custom-grafana-agent 2>&1 | grep "Scrape completed" | tail -1
```

### Check for Recent Errors

```bash
# Last 50 lines, show only errors
docker logs custom-grafana-agent --tail 50 2>&1 | grep -i error
```

---

## 📊 Log Patterns to Understand

### Pattern 1: Normal Scrape Cycle

```
[timestamp] msg="scrape manager started"
[timestamp] msg="Scrape completed" job=cadvisor duration=X.XXXs
[timestamp] msg="Scrape completed" job=node_exporter duration=X.XXXs
```

**Frequency:** Every 15 seconds  
**Meaning:** Metrics collected successfully

### Pattern 2: Data Sending

```
[timestamp] msg="Replaying WAL" queue=...
[timestamp] msg="Done replaying WAL" duration=X.XXXs
```

**Frequency:** Continuous (as data is collected)  
**Meaning:** Data being sent to Grafana Cloud

### Pattern 3: WAL Watcher

```
[timestamp] msg="Starting WAL watcher" queue=...
[timestamp] msg="Starting scraped metadata watcher"
```

**Frequency:** Once at startup  
**Meaning:** Agent ready to send data

---

## 🔍 Troubleshooting with Logs

### Issue: No Data Sending

**Check:**
```bash
# Look for WAL watcher
docker logs custom-grafana-agent 2>&1 | grep "WAL watcher"

# If not found, agent might not be configured correctly
```

### Issue: Errors in Logs

**Check:**
```bash
# Find all errors
docker logs custom-grafana-agent 2>&1 | grep -i error | tail -20

# Check for specific error types
docker logs custom-grafana-agent 2>&1 | grep -E "404|401|403|timeout"
```

### Issue: Data Not Appearing in Grafana Cloud

**Check:**
```bash
# Verify data is being sent
docker logs custom-grafana-agent -f | grep "Replaying WAL"

# Check for connection errors
docker logs custom-grafana-agent 2>&1 | grep -i "connection\|refused\|timeout"
```

---

## 📱 Real-Time Monitoring Dashboard

### Watch Multiple Things at Once

```bash
# Terminal 1: Watch logs
docker logs custom-grafana-agent -f

# Terminal 2: Watch metrics
watch -n 2 'curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_total'

# Terminal 3: Watch container status
watch -n 5 'docker ps | grep grafana-agent'
```

---

## 🎯 One-Liner Commands

### See Data Sending Events Only

```bash
docker logs custom-grafana-agent -f 2>&1 | grep --line-buffered -E "WAL|remote_write|Replaying"
```

### See Scrape Events Only

```bash
docker logs custom-grafana-agent -f 2>&1 | grep --line-buffered "Scrape completed"
```

### See Everything Important

```bash
docker logs custom-grafana-agent -f 2>&1 | grep --line-buffered -E "WAL|Scrape|error|remote"
```

---

## 📋 Summary

### Most Useful Commands

1. **Real-time monitoring:**
   ```bash
   docker logs custom-grafana-agent -f
   ```

2. **Filter for data sending:**
   ```bash
   docker logs custom-grafana-agent -f | grep -i "WAL\|remote"
   ```

3. **Check recent activity:**
   ```bash
   docker logs custom-grafana-agent --tail 50
   ```

4. **Find errors:**
   ```bash
   docker logs custom-grafana-agent --tail 100 | grep -i error
   ```

### What to Look For

- ✅ **"Starting WAL watcher"** - Agent ready to send
- ✅ **"Replaying WAL"** - Data being sent
- ✅ **"Scrape completed"** - Metrics collected
- ❌ **"error"** or **"failed"** - Problems

---

**Last Updated:** November 15, 2024  
**Container Name:** custom-grafana-agent
