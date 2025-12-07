# Grafana Cloud Data Sending Frequency Documentation

**Date:** November 15, 2024  
**Topic:** How often data is sent to Grafana Cloud

---

## ⏱️ Data Sending Frequency Overview

### Current Configuration

**Scrape Interval:** `15 seconds`  
**Remote Write:** **Continuous/Real-time** (as data is collected)

---

## 📊 How Data Flow Works

### Step-by-Step Process

1. **Collection (Every 15 seconds)**
   - Grafana Agent scrapes metrics from:
     - cAdvisor (container metrics)
     - Node Exporter (system metrics)
   - **Frequency:** Every 15 seconds

2. **Storage (Immediate)**
   - Collected metrics are stored in WAL (Write-Ahead Log)
   - **Frequency:** Immediately after collection

3. **Transmission (Continuous)**
   - Metrics are sent to Grafana Cloud via remote_write
   - **Frequency:** Continuously, as soon as data is available
   - **Not batched by time** - sent in real-time

---

## ⚙️ Configuration Details

### Current Settings

**File:** `grafana-agent-config.yml`

```yaml
metrics:
  global:
    scrape_interval: 15s  # ← This controls how often metrics are collected
```

### What This Means

- **Every 15 seconds:** Agent collects new metrics from targets
- **Immediately after collection:** Metrics are sent to Grafana Cloud
- **No batching delay:** Data is sent as soon as it's collected

---

## 📈 Data Sending Timeline

### Example Timeline

```
00:00:00 - Scrape metrics from cAdvisor & Node Exporter
00:00:00 - Store in WAL
00:00:00 - Send to Grafana Cloud (immediate)
00:00:15 - Scrape metrics again
00:00:15 - Store in WAL
00:00:15 - Send to Grafana Cloud (immediate)
00:00:30 - Scrape metrics again
00:00:30 - Store in WAL
00:00:30 - Send to Grafana Cloud (immediate)
... and so on
```

**Result:** Data is sent to Grafana Cloud **every 15 seconds**

---

## 🔍 Verification

### Check Scrape Interval

```bash
# View current configuration
cat /opt/moodle-manual-setup/grafana-agent-config.yml | grep scrape_interval

# Check actual scrape times in metrics
curl -s http://localhost:12345/metrics | grep scrape_interval
```

### Monitor Data Sending

```bash
# Watch samples being sent (updates every few seconds)
watch -n 5 'curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_total'
```

### Check Last Scrape Times

```bash
# View scrape targets and their last scrape time
curl -s http://localhost:12345/api/v1/targets | python3 -m json.tool | grep -A 5 "lastScrape"
```

---

## ⏰ Frequency Breakdown

| Component | Frequency | Description |
|-----------|-----------|-------------|
| **Metric Collection** | Every 15 seconds | Agent scrapes from cAdvisor & Node Exporter |
| **Data Storage** | Immediate | Stored in WAL as collected |
| **Data Transmission** | Continuous | Sent to Grafana Cloud immediately after collection |
| **Effective Send Rate** | Every 15 seconds | New data appears in Grafana Cloud every 15 seconds |

---

## 🎛️ Adjusting the Frequency

### To Change Scrape Interval

**Option 1: Change to 30 seconds (less frequent)**
```yaml
metrics:
  global:
    scrape_interval: 30s
```

**Option 2: Change to 10 seconds (more frequent)**
```yaml
metrics:
  global:
    scrape_interval: 10s
```

**Option 3: Change to 1 minute**
```yaml
metrics:
  global:
    scrape_interval: 1m
```

### After Changing Configuration

```bash
# Restart Grafana Agent to apply changes
cd /opt/moodle-manual-setup
sudo docker compose restart grafana-agent

# Verify new interval
sleep 5
curl -s http://localhost:12345/metrics | grep scrape_interval
```

---

## 📊 Impact of Different Intervals

### 15 seconds (Current)
- ✅ **Pros:** Near real-time monitoring, quick detection of issues
- ❌ **Cons:** Higher network usage, more data points

### 30 seconds
- ✅ **Pros:** Balanced, good for most use cases
- ❌ **Cons:** Slightly less real-time

### 1 minute
- ✅ **Pros:** Lower network usage, fewer data points
- ❌ **Cons:** Less real-time, slower issue detection

### 5 minutes
- ✅ **Pros:** Very low network usage
- ❌ **Cons:** Not suitable for real-time monitoring

---

## 🔄 Remote Write Behavior

### How Remote Write Works

1. **No Batching by Time**
   - Data is NOT accumulated and sent in batches
   - Each scrape result is sent immediately

2. **WAL (Write-Ahead Log)**
   - Metrics are stored in WAL first
   - WAL ensures data isn't lost if transmission fails
   - Failed sends are retried automatically

3. **Queue Management**
   - If Grafana Cloud is temporarily unavailable
   - Data is queued in WAL
   - Automatically sent when connection is restored

### Check Queue Status

```bash
# Check pending samples (should be 0 if sending successfully)
curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_pending

# Check if data is backing up
curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_in_total
```

---

## 📈 Data Volume Estimation

### Current Setup (15-second interval)

**Per Minute:**
- 4 scrapes (60 seconds / 15 seconds = 4)
- ~2,000-5,000 samples per scrape
- **Total: ~8,000-20,000 samples per minute**

**Per Hour:**
- 240 scrapes (60 minutes * 4 scrapes)
- **Total: ~480,000-1,200,000 samples per hour**

**Per Day:**
- 5,760 scrapes (24 hours * 240 scrapes)
- **Total: ~11.5M-28.8M samples per day**

### Network Usage

- **Per scrape:** ~50-200 KB
- **Per minute:** ~200-800 KB
- **Per hour:** ~12-48 MB
- **Per day:** ~288 MB - 1.15 GB

---

## 🎯 Best Practices

### Recommended Intervals

| Use Case | Recommended Interval | Reason |
|----------|---------------------|--------|
| **Production Monitoring** | 15-30 seconds | Balance between real-time and resource usage |
| **Development/Testing** | 30-60 seconds | Lower resource usage |
| **Long-term Trends** | 1-5 minutes | Focus on trends, not real-time |
| **High-frequency Systems** | 10-15 seconds | Need quick detection |

### Current Recommendation

**15 seconds is good for:**
- ✅ Production Moodle monitoring
- ✅ Real-time alerting
- ✅ Quick issue detection
- ✅ Container and system metrics

**Consider increasing to 30 seconds if:**
- Network bandwidth is limited
- You want to reduce Grafana Cloud usage
- Real-time monitoring isn't critical

---

## 🔍 Monitoring Data Sending

### Real-time Monitoring

```bash
# Watch samples being sent in real-time
watch -n 2 'echo "Samples sent: $(curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_total | awk \"{print \\$2}\")" && echo "Failed: $(curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_failed_total | awk \"{print \\$2}\")" && echo "Pending: $(curl -s http://localhost:12345/metrics | grep prometheus_remote_storage_samples_pending | awk \"{print \\$2}\")"'
```

### Check Scrape Frequency

```bash
# Monitor last scrape times
watch -n 5 'curl -s http://localhost:12345/api/v1/targets | python3 -c "import sys,json; d=json.load(sys.stdin); [print(f\"{t[\"labels\"][\"job\"]}: {t[\"lastScrape\"]}\") for t in d[\"data\"][\"activeTargets\"]]"'
```

---

## 📝 Summary

### Current Configuration

- **Collection Frequency:** Every 15 seconds
- **Sending Frequency:** Every 15 seconds (immediate after collection)
- **Total Data Points:** ~8,000-20,000 samples per minute
- **Network Usage:** ~200-800 KB per minute

### Key Points

1. ✅ Data is collected every **15 seconds**
2. ✅ Data is sent to Grafana Cloud **immediately** after collection
3. ✅ No batching delay - real-time transmission
4. ✅ Failed sends are automatically retried
5. ✅ Data is stored in WAL for reliability

### To Change Frequency

Edit `grafana-agent-config.yml`:
```yaml
scrape_interval: 30s  # Change this value
```

Then restart:
```bash
sudo docker compose restart grafana-agent
```

---

**Last Updated:** November 15, 2024  
**Current Interval:** 15 seconds  
**Status:** ✅ Active and sending data
