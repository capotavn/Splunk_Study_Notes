# Splunk Enterprise Certified Architect (SPLK-2002) - Study Notes

## 📋 Exam Overview

**Exam Code**: SPLK-2002  
**Duration**: 90 minutes (87 minutes + 3 minutes for agreement)  
**Questions**: 85 multiple-choice questions  
**Passing Score**: 700/1000  
**Level**: Expert  
**Prerequisites**: Power User + Enterprise Admin  
**Cost**: $130 USD  

**Required Training**:
- Architecting Splunk Enterprise Deployments
- Troubleshooting Splunk Enterprise  
- Splunk Enterprise Cluster Administration
- Splunk Enterprise Deployment Practical Lab

---

## 📚 Exam Blueprint (20 Domains)

| Domain | Weight | Focus |
|--------|--------|-------|
| 1. Introduction | 2% | Deployment planning |
| 2. Project Requirements | 5% | Gathering requirements |
| 3. Index Design | 5% | Index planning & sizing |
| 4. Resource Planning | 7% | Hardware, storage, security |
| 5. Clustering Overview | 5% | Cluster requirements |
| 6. Forwarder Best Practices | 6% | Forwarder design |
| 7. Performance Tuning | 5% | Optimization |
| 8. Troubleshooting Tools | 5% | Diagnostic tools |
| 9. Clarifying Problems | 5% | Internal logs/indexes |
| 10. License/Crash Issues | 5% | License & crash problems |
| 11. Configuration Problems | 5% | Input issues |
| 12. Search Problems | 5% | Search troubleshooting |
| 13. Deployment Problems | 5% | Forwarding issues |
| 14. Large-scale Overview | 5% | Cluster roles |
| 15. Single-site Indexer Cluster | 5% | Cluster setup |
| 16. Multisite Indexer Cluster | 5% | Multisite config |
| 17. Cluster Management | 7% | Administration |
| 18. Search Head Cluster | 5% | SHC overview |
| 19. SHC Management | 5% | SHC admin |
| 20. KV Store | 3% | KV Store in clusters |

---

## 📐 Domain 1-2: Planning & Requirements (7%)

### 1.1 Deployment Planning Process

**Splunk Deployment Methodology (6 Steps)**:

```
1. Requirements Gathering
   ↓
2. Architecture Design
   ↓
3. Infrastructure Planning
   ↓
4. Implementation
   ↓
5. Testing & Validation
   ↓
6. Deployment & Operations
```

### 2.1 Critical Environment Information

**Discovery Questions Matrix**:

| Category | Questions | Why Important |
|----------|-----------|---------------|
| **Volume** | Daily ingestion? Peak hours? | Sizing indexers |
| **Sources** | How many? Types? Locations? | Forwarder planning |
| **Users** | How many? Concurrent? Roles? | Search head sizing |
| **Retention** | How long? Hot/warm/cold? | Storage planning |
| **Availability** | SLA requirements? RPO/RTO? | HA/DR design |
| **Performance** | Search response time? | Resource allocation |
| **Security** | Compliance? Encryption? | Security architecture |

**Volume Calculation Example**:
```
Data Sources:
- 500 servers × 5GB/day = 2.5TB/day
- 100 network devices × 500MB/day = 50GB/day
- 50 firewalls × 2GB/day = 100GB/day
Total: ~2.7TB/day → Need ~3TB/day license

With 20% growth: 3.2TB/day
Recommendation: 5TB/day license (buffer)
```

### 2.2 Requirements Checklist

**Essential Checklist**:

```
□ Data Volume
  □ Average daily ingestion
  □ Peak ingestion rate
  □ Data growth projection (3-5 years)

□ Data Sources
  □ Number and types
  □ Geographic distribution
  □ Network bandwidth

□ Users
  □ Total user count
  □ Concurrent users
  □ User roles and permissions

□ Search Requirements
  □ Real-time searches
  □ Scheduled searches
  □ Ad-hoc searches
  □ Dashboard requirements

□ Availability
  □ RPO (Recovery Point Objective)
  □ RTO (Recovery Time Objective)
  □ Uptime SLA (99.9%?)

□ Security
  □ Data encryption (at-rest, in-transit)
  □ Authentication (LDAP/SAML/MFA)
  □ Compliance (PCI-DSS, HIPAA, SOX)
  □ Data masking requirements

□ Retention
  □ Hot/Warm retention
  □ Cold retention
  □ Archive requirements
  □ Legal hold capabilities
```

---

## 💾 Domain 3-4: Index & Resource Planning (12%)

### 3.1 Index Design & Sizing

**Index Sizing Formula**:
```
Storage = Daily Volume × Retention Days × Compression Ratio
Compression Ratio typically: 10:1 to 50:1 (avg ~20:1)

Example:
100GB/day × 90 days × (1/20) = 450GB raw storage
With replication factor 3: 450GB × 3 = 1.35TB
With search factor 2: Additional 300GB (for searchable copies)
Total: ~1.7TB
```

**Index Strategy**:

| Strategy | Pros | Cons | Use Case |
|----------|------|------|----------|
| **Single Index** | Simple | Poor performance | < 50GB/day |
| **By Source Type** | Organized | Many indexes | 50-500GB/day |
| **By Department** | Clear ownership | Access control complexity | Enterprise |
| **By Retention** | Cost-effective | More management | Compliance |
| **Hybrid** | Flexible | Most complex | > 1TB/day |

**Recommended Index Design**:
```
Production Indexes:
├── network (30-day retention)
├── security (365-day retention)
├── application (90-day retention)
├── web (60-day retention)
├── database (180-day retention)
├── metrics (30-day retention)
└── audit (2555-day/7-year retention)

Internal Indexes:
├── _internal (30-day)
├── _audit (365-day)
└── _introspection (7-day)
```

### 3.2 Storage Requirements

**Storage Calculation**:

```python
# Python calculator
daily_volume_gb = 1000  # 1TB/day
retention_days = 90
compression_ratio = 20
replication_factor = 3
search_factor = 2

# Hot/Warm storage
raw_storage = (daily_volume_gb * retention_days) / compression_ratio
replicated_storage = raw_storage * replication_factor
searchable_storage = (daily_volume_gb * retention_days) / compression_ratio * search_factor

total_storage_tb = (replicated_storage + searchable_storage) / 1024

print(f"Total Storage Needed: {total_storage_tb:.2f} TB")
# Output: ~13TB for 1TB/day with RF=3, SF=2
```

**Storage Tiers**:
| Tier | Type | IOPS | Use | Cost |
|------|------|------|-----|------|
| **Hot** | NVMe SSD | 100K+ | Active indexing | $$$$$ |
| **Warm** | SSD | 50K+ | Recent searches | $$$$ |
| **Cold** | SATA/SAS | 10K+ | Older searches | $$  |
| **Frozen** | Archive/S3 | N/A | Compliance | $ |

### 4.1-4.6 Resource Planning

**Hardware Sizing Reference**:

**Indexer Sizing**:
```
Light (< 100GB/day):
- CPU: 12 cores
- RAM: 12GB
- Storage: 1TB SSD

Medium (100-500GB/day):
- CPU: 16-24 cores
- RAM: 16-32GB
- Storage: 5-10TB SSD/SAS

Heavy (500GB-1TB/day):
- CPU: 24-32 cores
- RAM: 32-64GB
- Storage: 20-50TB SSD

Very Heavy (> 1TB/day):
- CPU: 32+ cores
- RAM: 64-128GB
- Storage: 50-100TB NVMe
```

**Search Head Sizing**:
```
User Count | Concurrent | CPU | RAM | Storage
-----------|------------|-----|-----|--------
1-10       | 3          | 8   | 8GB | 100GB
10-50      | 10         | 12  | 12GB| 200GB
50-100     | 25         | 16  | 16GB| 500GB
100-500    | 50         | 24  | 32GB| 1TB
500+       | 100+       | 32+ | 64GB| 2TB+
```

**Forwarder Sizing**:
```
Universal Forwarder:
- CPU: 1 core (minimal)
- RAM: 256MB
- Throughput: 100-500GB/day per UF

Heavy Forwarder:
- CPU: 4-8 cores
- RAM: 4-8GB
- Throughput: 500GB-2TB/day per HF
```

**Network Bandwidth**:
```
Formula: (Peak GB/day ÷ 24 ÷ 3600) × 8 × 1.5 (overhead)

Example: 1TB/day peak
= (1000 ÷ 86400) × 8 × 1.5
= ~138 Mbps sustained
Recommendation: 1Gbps link (buffer for peaks)
```

**ES & ITSI Considerations**:

**Enterprise Security (ES)**:
```
Additional Requirements on top of base:
- CPU: +25% for correlation searches
- RAM: +50% for notable events, assets, identities
- Storage: +30% for ES data models

Example: 
Base Indexer: 16 cores, 16GB RAM
With ES: 20 cores, 24GB RAM
```

**IT Service Intelligence (ITSI)**:
```
KV Store Requirements:
- Dedicated SH or SHC
- RAM: +100% (ITSI is RAM-intensive)
- CPU: +50%
- KV Store replication: 3-5 SH members

Example:
Base SH: 16 cores, 16GB
With ITSI: 24 cores, 32GB
```

---

## 🔄 Domain 5-6: Clustering & Forwarders (11%)

### 5.1 Clustering Storage Requirements

**Indexer Cluster Replication**:

```
Replication Factor (RF): Number of copies of data
Search Factor (SF): Number of searchable copies

Common Configurations:
- RF=3, SF=2 (Production - HA)
- RF=2, SF=1 (Dev/Test)
- RF=1, SF=1 (POC - No HA)
```

**Storage Calculation with Clustering**:
```
Raw Data: 1TB/day × 90 days = 90TB
Compressed (20:1): 90TB / 20 = 4.5TB

With RF=3, SF=2:
Total Copies: (RF - SF) + SF = (3 - 2) + 2 = 3 copies
- 2 copies are searchable (hot/warm)
- 1 copy is non-searchable (cold)

Storage Needed:
- Searchable: 4.5TB × 2 = 9TB (hot/warm buckets)
- Non-searchable: 4.5TB × 1 = 4.5TB (cold buckets)
Total per site: 13.5TB

With 3 Indexers in cluster:
Per indexer: 13.5TB / 3 ≈ 5TB storage
Recommendation: 8-10TB per indexer (buffer)
```

### 5.2 Search Head Clustering Requirements

**SHC Minimum Requirements**:
```
Members: 3 minimum (supports up to 5)
Deployer: 1 required
Captain: Auto-elected from members

Quorum: (n/2) + 1
- 3 members: Need 2 for quorum
- 5 members: Need 3 for quorum

Network: < 10ms latency between members
```

### 6.1 Forwarder Tier Design

**Forwarder Architecture**:

```
Option 1: Direct to Indexers (Small deployments)
[UF] → [Indexer Pool]

Option 2: Heavy Forwarders (Medium)
[UF] → [HF Pool] → [Indexer Pool]

Option 3: Regional HFs (Large/Global)
[UF Region 1] → [HF Region 1] ─┐
[UF Region 2] → [HF Region 2] ─┼→ [Indexer Cluster]
[UF Region 3] → [HF Region 3] ─┘

Option 4: With Deployment Server
               [Deployment Server]
                       ↓
[UF] → [HF] → [Indexer Cluster]
```

**Forwarder Best Practices**:
1. **Load Balancing**: Use autoLB for even distribution
2. **Acknowledgment**: Enable useACK for critical data
3. **Compression**: Enable for WAN links
4. **Queue Sizing**: Adjust for network latency
5. **SSL**: Encrypt sensitive data

### 6.2 Configuration Management

**Deployment Server Strategy**:

```
Server Classes (Logical Groups):
├── serverclass:linux_servers
│   └── apps: unix_app, splunk_uf_app
├── serverclass:windows_servers
│   └── apps: windows_app, wmi_app
├── serverclass:web_servers
│   └── apps: apache_app, nginx_app
└── serverclass:database_servers
    └── apps: database_app, oracle_app
```

**serverclass.conf Example**:
```conf
[serverClass:linux_servers]
whitelist.0 = *.example.com
blacklist.0 = test*.example.com

[serverClass:linux_servers:app:unix_app]
restartSplunkd = true
stateOnClient = enabled

[global]
excludeFromUpdate = etc/system/local
```

---

## ⚡ Domain 7: Performance Monitoring & Tuning (5%)

### 7.1 limits.conf Tuning

**Key Settings**:

```conf
[search]
# Concurrent searches
max_searches_per_cpu = 1
base_max_searches = 6
max_rt_search_multiplier = 1

# Search quotas
max_mem_usage_mb = 2000
max_rawsize_perchunk = 10000000

# Time limits
ttl = 600  # Search job TTL (seconds)
auto_cancel = 600

[scheduler]
# Scheduled search limits
max_searches_perc = 50
auto_summary_perc = 50
```

### 7.2 indexes.conf Tuning

```conf
[index_name]
# Bucket management
maxHotBuckets = 10
maxHotIdleSecs = 86400
maxHotSpanSecs = 7776000  # 90 days
maxDataSize = auto_high_volume  # ~10GB buckets

# Search optimization
maxConcurrentOptimizes = 6
maxMemMB = 20
maxHotSpanSecs = 7776000

# Bloom filters
bloomHomePath = <path>  # Faster search startup
```

### 7.3 props.conf Tuning

```conf
[sourcetype]
# Disable line merging (faster)
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)

# Limit lookahead
MAX_TIMESTAMP_LOOKAHEAD = 32
TRUNCATE = 10000

# Efficient parsing
KV_MODE = none  # If no KV needed
ANNOTATE_PUNCT = false
```

### 7.4 Search Performance Optimization

**Fast Search Techniques**:

```spl
# ❌ SLOW
index=* status=200

# ✅ FAST
index=web sourcetype=access_combined status=200

# ❌ SLOW (subsearch)
index=web [search index=users | fields user]

# ✅ FAST (join or stats)
index=web | stats count by user

# ✅ FASTEST (tstats)
| tstats count from datamodel=Web_Traffic where status=200 by user
```

**Search Best Practices**:
1. Specify **index** first
2. Use **specific time ranges**
3. Avoid **wildcards** at start (*.log)
4. Use **tstats** for data models
5. Filter early, not late
6. Use **summary indexing** for repeated queries

---

## 🔧 Domain 8-13: Troubleshooting (30%)

### 8.1 Splunk Diagnostic Tools

**Built-in Tools**:
| Tool | Purpose | Command |
|------|---------|---------|
| **btool** | Config validation | `splunk btool <conf> list --debug` |
| **diag** | Generate diagnostic bundle | `splunk diag` |
| **Monitoring Console** | Health monitoring | Web UI |
| **Search Inspector** | Search performance | Job Inspector in UI |
| **Fishbucket** | Input tracking | `index=_thefishbucket` |

**CLI Diagnostics**:
```bash
# Generate full diagnostic
splunk diag --collect=all

# Specific component
splunk diag --collect=indexer

# With logs
splunk diag --collect=log --log-age=24

# Check license
splunk list licenser-messages

# Validate configs
splunk validate indexes
splunk validate auth
```

### 9.1 Internal Log Files

**Critical Log Files**:

| Log File | Location | Purpose |
|----------|----------|---------|
| **splunkd.log** | $SPLUNK_HOME/var/log/splunk/ | Main Splunk daemon log |
| **metrics.log** | $SPLUNK_HOME/var/log/splunk/ | Performance metrics |
| **license_usage.log** | $SPLUNK_HOME/var/log/splunk/ | License tracking |
| **scheduler.log** | $SPLUNK_HOME/var/log/splunk/ | Scheduled search activity |
| **web_service.log** | $SPLUNK_HOME/var/log/splunk/ | Web UI errors |

**Searching Internal Logs**:
```spl
# Errors in last hour
index=_internal source=*splunkd.log log_level=ERROR earliest=-1h
| stats count by component, message

# High-memory searches
index=_internal source=*metrics.log group=search_concurrency
| where mem_used > 1000
| table _time, search_id, app, user, mem_used

# License usage by index
index=_internal source=*license_usage.log type=Usage
| stats sum(b) as bytes by idx
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb

# Failed forwarders
index=_internal source=*metrics.log group=tcpin_connections
| stats latest(_time) as last_contact by hostname
| where last_contact < relative_time(now(), "-5m")
```

### 9.2 Internal Indexes

**Key Internal Indexes**:

```spl
# _internal: Splunk operational data
index=_internal
| stats count by source
| sort -count

# _audit: User activity
index=_audit action=login
| stats count by user, clientip, info
| where info="failed"

# _introspection: Resource usage
index=_introspection component=Hostwide
| eval cpu_pct = round('data.cpu_system_pct' + 'data.cpu_user_pct', 2)
| timechart avg(cpu_pct) as avg_cpu

# _configtracker: Config changes
index=_configtracker
| stats count by user, stanza_name
| sort -count
```

### 10-13: Specific Problem Types

**License Issues**:
```spl
# Check violations
index=_internal source=*license_usage.log type=RolloverSummary
| stats max(b) as max_usage by _time
| eval gb = round(max_usage/1024/1024/1024, 2)
```

**Crash Issues**:
```bash
# Check crash logs
cat $SPLUNK_HOME/var/log/splunk/splunkd.log | grep -i "segfault\|crash\|core dump"

# Get stack trace
cat $SPLUNK_HOME/var/log/splunk/crash-*.log
```

**Input Issues**:
```spl
# No data from source
index=_internal source=*metrics.log group=queue name=parsingqueue
| stats avg(current_size_kb) by name

# File not being monitored
index=_internal source=*splunkd.log TailReader
| search NOT "Ignoring"
| stats count by file
```

**Search Problems**:
```spl
# Long-running searches
index=_audit action=search
| where search_et > 300
| table user, search, search_et, total_run_time

# Failed scheduled searches
index=_internal source=*scheduler.log status=failure
| stats count by savedsearch_name, reason
```

**Deployment Server Issues**:
```spl
# Forwarders not checking in
index=_internal source=*deploymentserver.log
| stats latest(_time) as last_contact by clientName
| where last_contact < relative_time(now(), "-30m")
```

---

## 🏢 Domain 14-17: Indexer Clustering (22%)

### 14.1 Cluster Server Roles

**Indexer Cluster Components**:

```
┌────────────────┐
│ Cluster Master │ ← Manages cluster, coordinates
└────────┬───────┘
         │
    ┌────┴────────────────┬────────────┐
    │                     │            │
┌───▼─────┐        ┌──────▼──┐   ┌────▼─────┐
│  Peer 1 │◄──────►│  Peer 2 │◄─►│  Peer 3  │
│(Indexer)│ Repl   │(Indexer)│   │(Indexer) │
└─────────┘        └─────────┘   └──────────┘
    ↑                     ↑            ↑
    └─────────────────────┴────────────┘
              │
         Search Requests
              │
    ┌─────────▼──────────┐
    │    Search Head     │
    └────────────────────┘
```

**Role Definitions**:

| Role | Function | Count | Requirements |
|------|----------|-------|--------------|
| **Cluster Master** | Coordinate replication | 1 | 4 CPU, 4GB RAM |
| **Peer Node** | Store & search data | 3+ | Same as indexer |
| **Search Head** | Search coordinator | 1+ | Same as SH |

### 14.2 License Master in Cluster

**License Configuration**:

**On License Master**:
```conf
# server.conf
[license]
master_uri = self

[lmpool:auto_generated_pool_enterprise]
quota = 100GB
slaves = *
```

**On Cluster Master**:
```conf
# server.conf
[license]
master_uri = https://license-master:8089
```

**On Peer Nodes**:
```conf
# server.conf
[license]
master_uri = https://cluster-master:8089
```

### 15.1 Single-site Indexer Cluster Configuration

**Setup Steps**:

**1. Cluster Master Setup**:
```bash
splunk init cluster-master \
  -replication_factor 3 \
  -search_factor 2 \
  -secret your_secret_key \
  -cluster_label production_cluster

# server.conf result
[clustering]
mode = master
replication_factor = 3
search_factor = 2
pass_4SymmKey = $7$encrypted
cluster_label = production_cluster
```

**2. Peer Node Setup** (repeat for each peer):
```bash
splunk init cluster-peer \
  -mgmt_uri https://peer1:8089 \
  -replication_port 9887 \
  -secret your_secret_key \
  -master_uri https://cluster-master:8089

# server.conf result
[replication_port://9887]

[clustering]
mode = peer
master_uri = https://cluster-master:8089
pass_4SymmKey = $7$encrypted
```

**3. Search Head Setup**:
```bash
splunk init cluster-searchhead \
  -mgmt_uri https://search-head:8089 \
  -secret your_secret_key \
  -master_uri https://cluster-master:8089

# Or edit server.conf
[clustering]
mode = searchhead
master_uri = https://cluster-master:8089
pass_4SymmKey = $7$encrypted
```

**4. Verification**:
```bash
# On Cluster Master
splunk list cluster-peers
splunk show cluster-status

# Check replication
splunk show cluster-bundle-status
```

### 16. Multisite Indexer Cluster

**Multisite Architecture**:
```
Site 1 (Primary)          Site 2 (DR)
┌─────────────────┐      ┌─────────────────┐
│ Cluster Master  │◄────►│ Cluster Master  │
│ (Active)        │      │ (Standby)       │
└────────┬────────┘      └────────┬────────┘
         │                        │
    ┌────┴────┐              ┌────┴────┐
    │ Peer 1  │              │ Peer 4  │
    │ Peer 2  │              │ Peer 5  │
    │ Peer 3  │              │ Peer 6  │
    └─────────┘              └─────────┘
```

**Multisite Configuration**:

```conf
# Cluster Master
[clustering]
mode = master
multisite = true
available_sites = site1,site2
site = site1
replication_factor = origin:2,total:3
search_factor = origin:1,total:2
site_replication_factor = origin:1,site1:1,site2:1
site_search_factor = origin:1,site1:1,site2:1
pass_4SymmKey = $7$encrypted

# Peer in Site 1
[clustering]
mode = peer
master_uri = https://cluster-master:8089
multisite = true
site = site1
pass_4SymmKey = $7$encrypted

# Peer in Site 2
[clustering]
mode = peer
master_uri = https://cluster-master:8089
multisite = true
site = site2
pass_4SymmKey = $7$encrypted
```

**Replication Factors Explained**:
```
origin:2,total:3
- origin:2 = 2 copies in originating site
- total:3 = 3 total copies across all sites

site1:1,site2:1
- At least 1 copy in each site
```

### 17. Indexer Cluster Management

**17.1 Rolling Restart**:
```bash
# Initiate rolling restart
splunk rolling-restart cluster-peers

# With searchable rolling restart
splunk rolling-restart cluster-peers -searchable true
```

**17.2 Peer Offline & Decommission**:
```bash
# Take peer offline (maintenance)
splunk offline --enforce-counts

# Decommission peer (permanent removal)
splunk remove cluster-peer -peer_name peer1

# On peer node
splunk offline
```

**17.3 Master App Bundles**:
```bash
# Deploy apps to all peers
# Place apps in: $SPLUNK_HOME/etc/master-apps/

# On Cluster Master
splunk apply cluster-bundle --answer-yes

# Check status
splunk show cluster-bundle-status
```

**17.4 Monitoring Console for Cluster**:
```
Settings → Monitoring Console → Indexer Clustering

Views:
- Indexer Clustering: Status
- Indexer Clustering: Peer Nodes
- Indexer Clustering: Master Node
- Indexer Clustering: Replication Performance
```

---

## 🔍 Domain 18-19: Search Head Clustering (10%)

### 18.1 SHC Overview & Benefits

**Benefits**:
- **High Availability**: No single point of failure
- **Load Balancing**: Distribute user requests
- **Knowledge Object Replication**: Automatic sync
- **Horizontal Scaling**: Add members as needed

**SHC vs SH Pool**:
| Feature | SH Pool (Deprecated) | SH Cluster |
|---------|---------------------|------------|
| HA | No | Yes |
| KO Sync | Manual | Automatic |
| Scaling | Limited | Dynamic |
| Captain | No | Yes |

### 18.2 Search Head Cluster Configuration

**Setup Process**:

**1. Initialize Deployer**:
```bash
splunk init shcluster-config \
  -mgmt_uri https://deployer:8089 \
  -replication_port 9100 \
  -conf_deploy_fetch_url https://deployer:8089 \
  -secret your_secret_key \
  -shcluster_label production_shc
```

**2. Initialize Each SH Member**:
```bash
# On SH1
splunk init shcluster-config \
  -mgmt_uri https://sh1:8089 \
  -replication_port 9100 \
  -replication_factor 3 \
  -conf_deploy_fetch_url https://deployer:8089 \
  -secret your_secret_key \
  -shcluster_label production_shc

splunk restart

# Repeat for SH2, SH3...
```

**3. Bootstrap Captain** (on one member):
```bash
splunk bootstrap shcluster-captain \
  -servers_list "https://sh1:8089,https://sh2:8089,https://sh3:8089" \
  -auth admin:password
```

**4. Verification**:
```bash
splunk show shcluster-status --verbose
```

### 19. SHC Management

**19.1 Deployer Operations**:
```bash
# Deploy apps to cluster
# Place apps in: $SPLUNK_HOME/etc/shcluster/apps/

splunk apply shcluster-bundle \
  -target https://sh1:8089 \
  -auth admin:password

# Check bundle status
splunk show shcluster-bundle-status
```

**19.2 Captain Transfer**:
```bash
# Manual captain transfer
splunk transfer shcluster-captain \
  -mgmt_uri https://new-captain:8089 \
  -auth admin:password

# Captain is auto-elected if current captain fails
```

**19.3 Member Addition/Removal**:
```bash
# Add new member (already initialized)
# Captain automatically detects and replicates

# Remove member gracefully
splunk remove shcluster-member \
  -mgmt_uri https://old-member:8089 \
  -auth admin:password

# Force removal (if member is down)
splunk remove shcluster-member \
  -mgmt_uri https://old-member:8089 \
  -force \
  -auth admin:password
```

---

## 💾 Domain 20: KV Store in Clusters (3%)

### 20.1 KV Store Collection Management

**KV Store in SHC**:
- Automatically **replicated** across members
- **Captain** manages replication
- Uses **MongoDB** internally

**Configuration** (server.conf):
```conf
[kvstore]
port = 8191
serverName = sh1.company.com

[replication_port://8191]
```

**KV Store Operations**:
```bash
# Check KV Store status
splunk show kvstore-status

# List collections
splunk list kvstore-collections

# Backup KV Store
splunk backup kvstore

# Restore KV Store
splunk restore kvstore <backup-file>
```

**Using KV Store in Searches**:
```spl
# Read from KV Store
| inputlookup my_collection

# Write to KV Store
<search> | outputlookup my_collection

# Update existing entries
<search> | outputlookup my_collection append=true
```

---

## 🎯 Exam Tips & Key Scenarios

### High-Frequency Topics

1. **Sizing Calculations** (expect 3-5 questions)
2. **Cluster Configuration** (RF, SF, multisite)
3. **Troubleshooting** (logs, metrics, diag)
4. **Performance Tuning** (limits.conf, props.conf)
5. **Best Practices** (forwarder design, index strategy)

### Common Exam Traps

**❌ Wrong**:
```
RF=3 means 3 indexers needed
Single-site needs origin parameter
Captain is manually assigned
```

**✅ Correct**:
```
RF=3 means 3 copies, need at least 3 indexers
origin is for multisite only
Captain is auto-elected by vote
```

### Calculation Practice

**Practice Problem 1**:
```
Scenario:
- 800GB/day ingestion
- 180-day retention
- RF=3, SF=2
- Compression: 15:1

Calculate storage needed per indexer (4 indexers):

Solution:
Raw: 800GB × 180 = 144TB
Compressed: 144TB / 15 = 9.6TB
With RF=3: 9.6TB × 3 = 28.8TB total
Per indexer: 28.8TB / 4 = 7.2TB
Add 30% buffer: 7.2TB × 1.3 = ~10TB per indexer
```

**Practice Problem 2**:
```
Users: 100 concurrent
Search types: 60% dashboard, 30% ad-hoc, 10% scheduled
SLA: < 5sec for dashboards

Calculate SH sizing:

Base: 16 cores, 16GB for 50 users
For 100 users: 24 cores, 32GB
With dashboards (RAM intensive): 32GB RAM
Final: 24 cores, 32GB RAM, 500GB storage
```

### Decision Trees

**Forwarder Selection**:
```
Need parsing/routing? 
├─ Yes → Heavy Forwarder
└─ No → Universal Forwarder
```

**Clustering Decision**:
```
Need HA?
├─ Yes → How many sites?
│   ├─ 1 site → Single-site cluster (RF=3, SF=2)
│   └─ 2+ sites → Multisite cluster
└─ No → Standalone indexers
```

---

## 📚 Acronyms & Advanced Terms

| Term | Full Form | Meaning |
|------|-----------|---------|
| **RF** | Replication Factor | Number of data copies |
| **SF** | Search Factor | Searchable copies |
| **CM** | Cluster Master | Indexer cluster coordinator |
| **SHC** | Search Head Cluster | HA search heads |
| **ITSI** | IT Service Intelligence | APM solution |
| **ES** | Enterprise Security | SIEM solution |
| **HEC** | HTTP Event Collector | API-based ingestion |
| **SmartStore** | - | S3-based storage tier |
| **DSP** | Data Stream Processor | Stream processing |

---

## 🔗 Reference Materials

**Official Documentation**:
- Capacity Planning Manual
- Distributed Deployment Manual
- Clustering Manual
- Performance Tuning Guide

**Sizing Tools**:
- Splunk Sizing Calculator (online)
- Hardware Reference Guide
- Indexer Cluster Sizing Worksheet

---

**Good luck with SPLK-2002 - The expert-level challenge! 🏆**

*Last Updated: January 2025*
