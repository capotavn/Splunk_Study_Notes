# Splunk Enterprise Security Certified Admin (SPLK-3001) - Study Notes

## 📋 Exam Overview

**Exam Code**: SPLK-3001  
**Duration**: 60 minutes (57 minutes + 3 minutes for agreement)  
**Questions**: 48 multiple-choice questions  
**Passing Score**: 700/1000  
**Level**: Professional  
**Prerequisites**: None (but Power User + Admin recommended)  
**Cost**: $130 USD  

**Required Training**: Administering Splunk Enterprise Security

---

## 📚 Exam Blueprint (12 Domains)

| Domain | Weight | Key Topics |
|--------|--------|------------|
| 1. ES Introduction | 5% | Features, concepts |
| 2. Monitoring & Investigation | 10% | Security posture, incidents, notables |
| 3. Security Intelligence | 5% | Intel tools |
| 4. Forensics & Glass Tables | 10% | Dashboards, navigation |
| 5. ES Deployment | 10% | Topology, checklist |
| 6. Installation & Configuration | 15% | Setup, users, post-install |
| 7. Validating ES Data | 10% | Data inputs, TAs |
| 8. Custom Add-ons | 5% | Add-on builder |
| 9. Tuning Correlation Searches | 10% | Scheduling, sensitivity |
| 10. Creating Correlation Searches | 10% | Custom searches, responses |
| 11. Lookups & Identity Management | 5% | Asset/identity lookups |
| 12. Threat Intelligence Framework | 5% | Threat intel, UAA |

---

## 🛡️ Domain 1: ES Introduction (5%)

### 1.1 ES Features & Concepts

**What is Enterprise Security?**
- **Premium SIEM app** built on Splunk
- **Pre-built content**: 1800+ correlation searches
- **Security frameworks**: MITRE ATT&CK, Kill Chain, CIS
- **Dashboards**: Security posture, incident review
- **Automation**: Adaptive Response Framework

**Key ES Components**:

```
ES Platform
├── Data Models (CIM-based)
├── Correlation Searches (Detections)
├── Notable Events (Alerts)
├── Incident Review Dashboard
├── Asset & Identity Framework
├── Risk Framework
├── Threat Intelligence Framework
└── Glass Tables (Investigation)
```

**ES Architecture**:
```
┌─────────────────────────────────────┐
│     Search Head (ES Installed)     │ ← ES runs here
│  - Dashboards                       │
│  - Correlation Searches             │
│  - Notable Event Management         │
└───────────┬─────────────────────────┘
            │
    ┌───────┴────────┬────────────┐
    │                │            │
┌───▼─────┐    ┌─────▼────┐  ┌───▼──────┐
│Indexer 1│    │Indexer 2 │  │Indexer 3 │ ← Store security data
│(CIM data)│   │(CIM data)│  │(CIM data)│
└──────────┘   └──────────┘  └──────────┘
    ↑               ↑             ↑
    │               │             │
┌───┴──────┐  ┌─────┴────┐  ┌────┴─────┐
│Security  │  │ Firewall │  │  Proxy   │ ← Data sources
│Logs      │  │   Logs   │  │  Logs    │
└──────────┘  └──────────┘  └──────────┘
```

**ES Dashboards Overview**:

| Dashboard | Purpose |
|-----------|---------|
| **Security Posture** | Executive view, KPIs, trends |
| **Incident Review** | Manage notable events |
| **Asset Investigator** | Asset-centric analysis |
| **Identity Investigator** | User-centric analysis |
| **Risk Analysis** | Risk scoring across assets/users |
| **Threat Activity** | Active threat campaigns |
| **Protocol Intelligence** | Network protocol analysis |
| **Access Anomalies** | Unusual access patterns |

---

## 🔍 Domain 2: Monitoring & Investigation (10%)

### 2.1 Security Posture Dashboard

**Purpose**: Executive-level security health view

**Key Panels**:
1. **Notable Events**: Count, severity, status
2. **Urgency**: High/medium/low breakdowns
3. **Top Tactics** (MITRE ATT&CK)
4. **Top Techniques** (MITRE ATT&CK)
5. **Risk Score Trends**
6. **Mean Time to Detect (MTTD)**
7. **Mean Time to Resolve (MTTR)**

**Using Security Posture**:
```spl
# Get notable events summary
| `notable`
| stats count by urgency, status
| eval urgency_order = case(
    urgency="critical", 1,
    urgency="high", 2,
    urgency="medium", 3,
    urgency="low", 4,
    urgency="informational", 5
)
| sort urgency_order

# Risk over time
| `risk_index`
| timechart span=1d sum(risk_score) by risk_object
```

### 2.2 Incident Review Dashboard

**Purpose**: Central hub for triaging and managing notable events

**Workflow**:
```
1. Notable Event Generated
   ↓
2. Analyst Reviews in Incident Review
   ↓
3. Set Status: New/In Progress/Pending/Resolved/Closed
   ↓
4. Set Disposition: True Positive/False Positive/Benign Positive
   ↓
5. Add Comments & Owner
   ↓
6. Close or Escalate
```

**Key Columns**:
- **Urgency**: Critical/High/Medium/Low/Info
- **Status**: New/In Progress/Pending/Resolved/Closed
- **Owner**: Assigned analyst
- **Rule Name**: Which correlation search triggered
- **Time**: When event occurred

**Bulk Actions**:
- Change status (multiple notables)
- Assign owner
- Suppress similar events
- Create investigation

### 2.3 Notable Events Management

**Notable Event Lifecycle**:

```
Created → Assigned → Investigated → Resolved → Closed
   ↓          ↓            ↓            ↓          ↓
[New]    [In Progress] [Pending]  [Resolved]  [Closed]
```

**Notable Event Fields**:
```spl
# Key fields in notable events
index=notable
| table _time, rule_name, search_name, urgency, status, 
        disposition, owner, src, dest, user, signature
```

**Editing Notable Events**:
```bash
# Via UI: Incident Review → Click notable → Edit

# Via search (update status):
| `notable`
| eval status="Resolved"
| outputlookup append=t incident_review_lookup
```

**Notable Event Suppression**:
```
Settings → Configuration → Incident Management → Event Suppression

Create suppression rules to reduce noise:
- By source IP
- By user
- By signature
- Time-based
```

### 2.4 Investigations

**Purpose**: Group related notables for deeper analysis

**Creating Investigations**:
1. Select notables in Incident Review
2. **Actions** → **Add to Investigation**
3. Name investigation
4. Add collaborators
5. Track progress

**Investigation Features**:
- **Timeline**: Event sequence
- **Notes**: Analyst comments
- **Attachments**: Evidence files
- **Actions**: Remediation taken
- **Collaboration**: Multi-analyst support

---

## 🕵️ Domain 3: Security Intelligence (5%)

### 3.1 Threat Intelligence Tools

**ES Threat Intelligence Features**:

| Feature | Purpose |
|---------|---------|
| **Threat Lists** | IOC management (IP, domain, hash, etc.) |
| **Threat Intelligence Downloads** | Automated feed ingestion |
| **Threat Activity Dashboard** | Active threats visualization |
| **Threat Gen** | Generate threat events for testing |

**Threat List Types**:
1. **IP Intelligence**: Malicious IPs
2. **File Intelligence**: Malware hashes (MD5, SHA1, SHA256)
3. **Email Intelligence**: Phishing senders
4. **User Intelligence**: Compromised accounts
5. **HTTP Intelligence**: Malicious URLs/domains
6. **Certificate Intelligence**: Rogue certificates
7. **Registry Intelligence**: Malicious registry keys
8. **Process Intelligence**: Suspicious processes

**Adding Threat Intelligence**:
```
Security Intelligence → Threat Intelligence → Threat Artifacts

Add single IOC or bulk upload CSV:
threat_key,description,weight,threat_collection
malicious.com,C2 server,5,malware_domains
badip.badip.badip.badip,Bot network,4,malicious_ips
```

**Threat Intelligence Searches**:
```spl
# Check if IP is in threat list
index=firewall src_ip=*
| `threatlist_all`
| search threat_match_value=src_ip
| stats count by src_ip, threat_category, threat_collection

# Top threats detected today
| `tstats` summariesonly=true count from datamodel=Threat_Intelligence
  where earliest=-24h
  by Threat_Intelligence.threat_category, Threat_Intelligence.threat_object
| sort -count
```

---

## 🔬 Domain 4: Forensics, Glass Tables & Navigation (10%)

### 4.1 Forensics Dashboards

**Available Forensic Views**:

| Dashboard | Focus | Use Case |
|-----------|-------|----------|
| **Asset Investigator** | Host-centric | Investigate compromised system |
| **Identity Investigator** | User-centric | Investigate user activity |
| **Protocol Intelligence** | Network protocols | Detect protocol abuse |
| **Access Anomalies** | Access patterns | Unusual access detection |
| **Traffic Size Analysis** | Data volumes | Data exfiltration detection |

**Using Asset Investigator**:
```
Access: Security Intelligence → Asset Investigator

Filters:
- Asset Name
- IP Address
- MAC Address
- Time Range

Panels show:
1. Asset Overview (OS, category, priority)
2. Recent Activity Timeline
3. Authentication Events
4. Network Traffic
5. Malware Events
6. Vulnerabilities
7. Risk Score
```

**Using Identity Investigator**:
```
Access: Security Intelligence → Identity Investigator

Shows for a user:
1. Identity Overview (dept, priority)
2. Authentication Activity
3. Access Activity
4. Email Activity
5. Risk Events
6. Threat Activity
```

### 4.2 Glass Tables

**What are Glass Tables?**
- **Interactive dashboards** for investigation
- **Drill-down** capabilities
- **Pivot tables** for data exploration
- **Custom filters** and grouping

**Common Glass Tables**:

```
1. Authentication Glass Table
   - Login success/failures
   - By user, source, destination
   - Time-based analysis

2. Network Glass Table
   - Traffic by protocol
   - Source/destination analysis
   - Volume trends

3. Malware Glass Table
   - Infections by host
   - Malware families
   - Detection timeline
```

**Creating Custom Glass Table**:
```
Settings → Data Enrichment → Glass Tables → New Glass Table

1. Define data source (data model)
2. Select fields to display
3. Configure drill-down actions
4. Set filters
5. Save and share
```

### 4.3 Navigation Control

**ES Navigation Menus**:

```
ES Menu Bar:
├── Security Posture (Dashboard)
├── Incident Review (Notable management)
├── Security Intelligence
│   ├── Threat Intelligence
│   ├── Protocol Intelligence
│   └── Asset/Identity Investigator
├── Audit (Activity logging)
├── Configure (Settings)
└── Content Management
```

**Access Control**:
```conf
# Configure in authorize.conf or via UI
# Settings → Access Controls → Roles

[ess_analyst]
imported_srchIndexesAllowed = main;security;network
srchIndexesDefault = main
ess_admin = disabled
ess_analyst = enabled
list_notable_events = enabled
edit_notable_events = enabled
```

**Customizing Navigation**:
```
Settings → User Interface → Navigation Menus

Edit nav XML:
<view name="incident_review" default="true" />
<collection label="Investigations">
  <view name="asset_investigator" />
  <view name="identity_investigator" />
</collection>
```

---

## 🏗️ Domain 5: ES Deployment (10%)

### 5.1 Deployment Topologies

**Topology Options**:

**1. Single Search Head** (Small):
```
   ┌──────────────┐
   │  SH with ES  │ ← All-in-one
   └──────┬───────┘
          │
    ┌─────┴─────┐
    │  Indexer  │
    └───────────┘
Use: < 25GB/day, < 10 users
```

**2. Dedicated ES Search Head** (Medium):
```
┌────────────┐      ┌────────────┐
│  ES SH     │      │  General SH│ ← Separate workloads
└─────┬──────┘      └─────┬──────┘
      └──────────┬─────────┘
                 │
         ┌───────┴────────┐
         │  Indexer Pool  │
         └────────────────┘
Use: 25-500GB/day, 10-50 users
```

**3. ES Search Head Cluster** (Large):
```
        ┌────────────┐
        │  Deployer  │
        └──────┬─────┘
               │
    ┌──────────┴──────────┐
    │   ES SH Cluster     │
    │  (3-5 members)      │
    └──────────┬──────────┘
               │
        ┌──────┴──────┐
        │   Indexer   │
        │   Cluster   │
        └─────────────┘
Use: > 500GB/day, > 50 users, HA required
```

**4. Distributed with Distributed Search** (Enterprise):
```
     ES SH              Premium App SH
       ↓                      ↓
    Search Tier ← Distributed Search → Search Tier
       ↓                                  ↓
    Indexer Tier ←─── Data Flow ────→ Indexer Tier
       ↓                                  ↓
   [Security Data]                  [Other Data]
```

### 5.2 ES Deployment Checklist

**Pre-Installation**:
```
□ Splunk Enterprise 8.x or higher installed
□ Sufficient hardware (see sizing)
□ CIM Add-on installed (v4.x)
□ Data sources identified
□ Technology Add-ons (TAs) ready
□ User accounts planned (LDAP/SAML)
```

**Sizing Requirements**:

| Users | Daily Data | SH CPU | SH RAM | SH Storage |
|-------|-----------|--------|--------|------------|
| 10 | 50GB | 16 cores | 24GB | 200GB |
| 50 | 200GB | 24 cores | 48GB | 500GB |
| 100 | 500GB | 32 cores | 64GB | 1TB |
| 200+ | 1TB+ | 48+ cores | 128GB+ | 2TB+ |

### 5.3 Indexing Strategy for ES

**Recommended Index Strategy**:

```conf
# indexes.conf on indexers

[notable]
homePath = $SPLUNK_DB/notable/db
coldPath = $SPLUNK_DB/notable/colddb
maxTotalDataSizeMB = 50000  # 50GB
frozenTimePeriodInSecs = 31536000  # 1 year

[risk]
homePath = $SPLUNK_DB/risk/db
coldPath = $SPLUNK_DB/risk/colddb
maxTotalDataSizeMB = 10000
frozenTimePeriodInSecs = 7776000  # 90 days

[threat_activity]
homePath = $SPLUNK_DB/threat/db
coldPath = $SPLUNK_DB/threat/colddb
maxTotalDataSizeMB = 20000
frozenTimePeriodInSecs = 15552000  # 180 days

# Main security data indexes
[security]
[firewall]
[ids]
[proxy]
[endpoint]
```

**Index Acceleration**:
```
ES requires accelerated data models:
- Authentication
- Network_Traffic
- Web
- Malware
- Endpoint
- Email
- Risk
- Threat_Intelligence

Enable in: Settings → Data Models → Edit → Acceleration
```

### 5.4 ES Data Models

**Critical ES Data Models**:

```
Required Data Models:
├── Authentication (login events)
├── Network_Traffic (firewall, IDS)
├── Web (proxy, web logs)
├── Malware (AV, EDR)
├── Endpoint (host changes)
├── Email (email gateway)
├── Change (audit logs)
├── Alerts (security alerts)
├── Intrusion_Detection (IDS/IPS)
└── Vulnerabilities (scan results)

ES-Specific:
├── Risk (risk scoring)
├── Threat_Intelligence (IOCs)
└── Identity_Management (assets/identities)
```

**Data Model Acceleration Status**:
```spl
# Check acceleration
| rest /services/data/models
| search acceleration=1 title="Authentication" OR title="Network_Traffic"
| table title, acceleration, acceleration.earliest_time, 
         acceleration.cron_schedule
```

---

## 🛠️ Domain 6: Installation & Configuration (15%)

### 6.1 Prepare Splunk for ES

**Prerequisites**:
```bash
# 1. Install/Upgrade Splunk Enterprise
splunk --version  # Must be 8.0+

# 2. Install CIM Add-on
Download from Splunkbase
Install via Apps → Install app from file

# 3. Configure data models
Settings → Data Models → Enable acceleration

# 4. Set timezone
Settings → System Settings → Server Settings → General Settings
Set: UTC (recommended for security operations)
```

### 6.2 Install ES

**Installation Steps**:

```
1. Download ES from Splunkbase (requires license)
2. Install on Search Head
   Apps → Install app from file → Upload .tgz
3. Restart Splunk
4. Accept ES license
5. Run ES Setup
   ES → Configure → Initial Setup
```

**ES Setup Wizard**:
```
Step 1: Select data sources
- Choose TAs to enable
- Configure inputs

Step 2: Configure correlation searches
- Enable default searches
- Set throttling

Step 3: Configure threat intelligence
- Add threat feeds
- Configure downloads

Step 4: Configure asset/identity
- Upload asset/identity lists

Step 5: Configure email
- SMTP settings for alerts

Step 6: Configure users/roles
- Map to ES roles
```

### 6.3 ES User Accounts & Roles

**ES Roles**:

| Role | Capabilities | Use Case |
|------|--------------|----------|
| **ess_admin** | Full ES admin access | ES administrators |
| **ess_analyst** | View/edit notables, investigations | SOC analysts |
| **ess_user** | View-only access to dashboards | Management, viewers |

**Role Configuration** (authorize.conf):
```conf
[role_ess_analyst]
imported_roles = user
ess_analyst = enabled
srchIndexesAllowed = main;security;notable;risk
edit_notable_events = enabled
list_notable_events = enabled
```

**Creating ES Users**:
```
Settings → Access Controls → Users → New User

1. Username & password
2. Assign role: ess_analyst
3. Set timezone
4. Save
```

### 6.4 Post-Install Configuration

**Critical Post-Install Tasks**:

**1. Configure Data Models**:
```spl
# Validate data models
| `datamodel("Authentication", "Authentication")` 
| head 10

# Check acceleration
Settings → Data Models → [Model] → Edit → Acceleration
Enable: Yes
Earliest time: -90d
```

**2. Validate Correlation Searches**:
```
Configure → Content Management → Correlation Searches

Check:
□ Searches are enabled
□ Throttling configured
□ Notable event severity set
□ Schedule appropriate (realtime vs scheduled)
```

**3. Configure Adaptive Response**:
```
Configure → Content → Adaptive Response Actions

Available actions:
- Send email
- Run script
- Update notable
- Add to risk
- Nbtstat (Windows)
- Nslookup
- Ping
```

**4. Configure Lookups**:
```
Settings → Lookups → Lookup table files

Upload:
- asset_lookup_by_str.csv (assets)
- identity_lookup_expanded.csv (users)
- threat_list.csv (threat intel)
```

**5. Email Configuration**:
```conf
# alert_actions.conf
[email]
mailserver = smtp.company.com:587
use_ssl = 1
use_tls = 1
auth_username = splunk@company.com
auth_password = $7$encrypted
from = splunk-es@company.com
```

---

## 📊 Domain 7: Validating ES Data (10%)

### 7.1 Plan ES Inputs

**Data Source Categories**:

| Category | Examples | Priority |
|----------|----------|----------|
| **Network** | Firewall, IDS/IPS, Router | High |
| **Authentication** | AD, LDAP, SSH, VPN | Critical |
| **Endpoint** | EDR, AV, Sysmon | High |
| **Web** | Proxy, WAF, Web servers | Medium |
| **Email** | Gateway, O365, Gmail | Medium |
| **Cloud** | AWS CloudTrail, Azure AD | High |
| **Vulnerabilities** | Nessus, Qualys, Rapid7 | Medium |

**Input Planning Checklist**:
```
□ Identify all security data sources
□ Determine required Technology Add-ons
□ Map fields to CIM data models
□ Configure sourcetype routing
□ Set up data validation searches
□ Test end-to-end data flow
```

### 7.2 Configure Technology Add-ons (TAs)

**TA Configuration Process**:

**1. Install TA**:
```
Download from Splunkbase
Install on:
- Indexers (for parsing)
- Heavy Forwarders (if used)
- Search Head (for field aliases, event types)
```

**2. Common TAs for ES**:

```
Essential TAs:
├── Splunk_TA_paloalto (Palo Alto Firewall)
├── Splunk_TA_cisco-asa (Cisco ASA)
├── Splunk_TA_windows (Windows logs)
├── Splunk_TA_nix (Unix/Linux logs)
├── Splunk_TA_aws (AWS CloudTrail)
├── Splunk_TA_cim (CIM Add-on - REQUIRED)
└── Splunk_TA_o365 (Office 365)
```

**3. Validate TA Installation**:
```spl
# Check if TA is working
index=firewall sourcetype=pan:traffic
| stats count by src, dest, action
| head 10

# Verify CIM mapping
| datamodel Network_Traffic search
| search sourcetype=pan:traffic
| head 10
```

**4. Configure TA Inputs** (inputs.conf):
```conf
# On Heavy Forwarder or Indexer
[monitor:///var/log/paloalto/traffic.log]
disabled = false
index = firewall
sourcetype = pan:traffic

[tcp://514]
connection_host = ip
index = syslog
sourcetype = syslog
```

---

## 🔧 Domain 8: Custom Add-ons (5%)

### 8.1 Design Custom Add-on

**When to Create Custom TA**:
- Vendor has no official TA
- Custom application logs
- Proprietary data format
- Special parsing requirements

### 8.2 Add-on Builder

**Using Splunk Add-on Builder**:

```
Install: Download from Splunkbase
Access: Apps → Splunk Add-on Builder

Steps:
1. New Add-on
   - Name: TA-custom-app
   - Display name
   - Author

2. Data Input
   - Type: File monitoring / Modular input / Script
   - Define parameters

3. Field Extraction
   - Use UI to extract fields
   - Generate regex automatically

4. CIM Mapping
   - Map to CIM data model
   - Create field aliases

5. Validate
   - Test with sample data
   - Check CIM compliance

6. Package & Export
   - Build .tgz file
   - Deploy to environment
```

**Example Custom TA Structure**:
```
TA-custom-app/
├── default/
│   ├── app.conf
│   ├── inputs.conf
│   ├── props.conf
│   ├── transforms.conf
│   └── eventtypes.conf
├── metadata/
│   └── default.meta
└── README/
    └── inputs.conf.spec
```

---

## 🔎 Domain 9-10: Correlation Searches (20%)

### 9.1 Correlation Search Basics

**What is a Correlation Search?**
- **Scheduled search** that detects security events
- Generates **notable events** when triggered
- Can trigger **adaptive response** actions
- Maps to **MITRE ATT&CK** framework

**Correlation Search Anatomy**:
```spl
# Example: Excessive failed logins
`tstats` summariesonly=true count from datamodel=Authentication 
where Authentication.action=failure 
by Authentication.src, Authentication.user 
| `drop_dm_object_name("Authentication")` 
| where count > 10
| eval urgency="high"
| `notable("Brute Force", "Access", "high")`
```

### 9.2 Configure Scheduling & Sensitivity

**Scheduling Options**:

| Schedule Type | Use Case | Latency |
|---------------|----------|---------|
| **Real-time** | Critical threats | Seconds |
| **Continuous** (every 5m) | High priority | Minutes |
| **Hourly** | Medium priority | 1 hour |
| **Daily** | Low priority, reports | 24 hours |

**Configuring Schedule**:
```
Configure → Content Management → Correlation Searches
→ Select search → Edit

Schedule:
- Cron: */5 * * * * (every 5 minutes)
- Earliest: -10m (look back 10 min)
- Latest: now
```

**Throttling**:
```
Throttle settings:
- Suppress: 1 hour
- Group by: src_ip (don't repeat for same IP)

Prevents alert fatigue!
```

### 9.3 Tune Correlation Searches

**Tuning Parameters**:

**1. Threshold Adjustment**:
```spl
# Before tuning (too sensitive)
| where count > 3  # Triggers too often

# After tuning
| where count > 10  # Better threshold
```

**2. Time Window**:
```spl
# Narrow window (more precise)
earliest=-5m latest=now

# Wider window (catch slow attacks)
earliest=-1h latest=now
```

**3. Whitelisting**:
```spl
# Exclude known good IPs
| where NOT cidrmatch("10.0.0.0/8", src_ip)
| where NOT src_ip IN ("trusted_scanner.com", "backup_server.com")
```

**4. Environmental Context**:
```spl
# Only alert on production systems
| lookup asset_lookup asset as dest output priority
| where priority="critical" OR priority="high"
```

### 10.1 Create Custom Correlation Search

**Creating New Correlation Search**:

```
Configure → Content Management → Create New Content → Correlation Search

1. Search SPL:
| tstats summariesonly=true count from datamodel=Network_Traffic
where Network_Traffic.bytes_out > 1000000000 
by Network_Traffic.src, Network_Traffic.dest, Network_Traffic.app
| `drop_dm_object_name("Network_Traffic")`
| where bytes_out > 1000000000

2. Configure:
- Title: Large Data Exfiltration Detected
- Description: Detects > 1GB data transfer
- Security Domain: Network
- Severity: High
- MITRE ATT&CK: T1048 (Exfiltration Over Alternative Protocol)

3. Schedule:
- Run every: 10 minutes
- Earliest: -15m
- Throttle: 1 hour, group by src

4. Adaptive Response:
- Action: Send email
- Action: Update risk score (+50)

5. Notable Event:
- Title: Large Data Transfer - $src$ to $dest$
- Description: $src$ transferred $bytes_out$ bytes to $dest$
```

### 10.2 Adaptive Response Actions

**Available Actions**:

| Action | Purpose | Use Case |
|--------|---------|----------|
| **Email** | Send alert | Notify SOC |
| **Run Script** | Execute code | Auto-remediation |
| **Update Notable** | Change status | Automation |
| **Add to Risk** | Increase risk score | Risk-based alerting |
| **Ping** | Test connectivity | Network reachability |
| **Nslookup** | DNS lookup | Domain investigation |
| **Nbtstat** | NetBIOS info | Windows host info |

**Configuring Adaptive Response**:
```
In Correlation Search → Adaptive Response:

1. Select action: Send Email
   - To: soc@company.com
   - Subject: ES Alert - $name$
   - Message: See notable event for details

2. Select action: Add to Risk
   - Risk object: src_ip
   - Risk score: 50
   - Risk message: Large data transfer detected
```

### 10.3 Search Export/Import

**Exporting Correlation Searches**:
```
Configure → Content Management → Correlation Searches
→ Select searches → Export

Creates: correlation_searches.csv
```

**Importing**:
```
Configure → Content Management → Import
→ Upload CSV → Import
```

**Bulk Management**:
```csv
search_name,disabled,schedule,cron_schedule
"Brute Force",0,"*/5 * * * *","*/5 * * * *"
"Data Exfiltration",0,"*/10 * * * *","*/10 * * * *"
```

---

## 📋 Domain 11: Lookups & Identity Management (5%)

### 11.1 ES-Specific Lookups

**Critical ES Lookups**:

| Lookup | Purpose | Fields |
|--------|---------|--------|
| **asset_lookup_by_str** | Asset inventory | asset, ip, mac, priority, category |
| **identity_lookup_expanded** | User directory | identity, email, dept, manager |
| **threat_list** | Threat intelligence | threat_key, description, weight |
| **notable_event_suppressions** | Alert suppression | src, dest, signature, duration |

**Asset Lookup Format** (CSV):
```csv
asset,ip,mac,nt_host,dns,category,priority,owner,city,country
web01,10.1.1.10,00:11:22:33:44:55,WEB01,web01.company.com,web_server,critical,IT,NYC,USA
db01,10.1.1.20,00:11:22:33:44:56,DB01,db01.company.com,database,high,IT,NYC,USA
```

**Identity Lookup Format**:
```csv
identity,email,prefix,nick,first,last,category,priority,bunit,dept,manager,startDate,endDate
jdoe,jdoe@company.com,Mr,John,John,Doe,user,medium,Corporate,IT,jsmith,2020-01-01,2099-12-31
```

### 11.2 Configure Lookup Lists

**Uploading Asset/Identity Lists**:

```
Configure → Data Enrichment → Asset and Identity Management

1. Upload Asset List:
   - Click "Asset Lookup"
   - Upload CSV
   - Map fields
   - Save

2. Upload Identity List:
   - Click "Identity Lookup"
   - Upload CSV
   - Map fields
   - Save

3. Verify:
| inputlookup asset_lookup_by_str
| stats count by category, priority

| inputlookup identity_lookup_expanded
| stats count by dept, priority
```

**Dynamic Lookups** (Auto-update):
```conf
# transforms.conf
[asset_lookup_by_str]
filename = asset_lookup_by_str.csv
case_sensitive_match = false

# savedsearches.conf (populate from CMDB)
[Update Asset Lookup]
cron_schedule = 0 2 * * *
dispatch.earliest_time = -24h
dispatch.latest_time = now
enableSched = 1
search = | inputlookup cmdb_assets 
        | outputlookup asset_lookup_by_str
```

---

## 🎯 Domain 12: Threat Intelligence Framework (5%)

### 12.1 Configure Threat Intelligence

**Threat Intel Sources**:

**1. Manual Upload**:
```
Security Intelligence → Threat Intelligence → Threat Artifacts

Add IOC:
- Type: IP, Domain, File Hash, Email, URL
- Value: 192.168.1.100
- Description: Known C2 server
- Weight: 5 (1-10 scale)
- Category: malware
```

**2. Bulk Upload** (CSV):
```csv
threat_key,description,weight,threat_collection,category
192.168.1.100,C2 Server,5,malware_ips,botnet
evil.com,Phishing domain,4,phishing_domains,phishing
abc123def456,Ransomware hash,5,malware_hashes,ransomware
```

**3. Automated Feeds**:
```
Configure → Data Enrichment → Threat Intelligence Downloads

Add feed:
- Name: AlienVault OTX
- URL: https://otx.alienvault.com/api/...
- Interval: Daily
- Format: STIX/CSV/JSON
```

**Using Threat Intel in Searches**:
```spl
# Check if IPs match threat list
index=firewall src_ip=*
| lookup threatlist_all threat_key AS src_ip OUTPUT threat_category
| where isnotnull(threat_category)
| stats count by src_ip, threat_category

# Enrich with threat intel
index=proxy
| `threatlist_all`
| search threat_match_field=*
| stats count by threat_category, url
```

### 12.2 User Activity Analysis (UAA)

**What is UAA?**
- **Behavioral analysis** of user activity
- Detects **anomalies** and **insider threats**
- Uses **machine learning** (if UBA add-on installed)

**Configuring UAA**:
```
Configure → User Activity Monitoring

Enable:
□ Track authentication activity
□ Monitor data access
□ Detect anomalous behavior
□ Risk scoring for users
```

**UAA Searches**:
```spl
# Users with multiple failed logins
| `tstats` summariesonly=true count from datamodel=Authentication
where Authentication.action=failure
by Authentication.user, Authentication.src
| `drop_dm_object_name("Authentication")`
| where count > 5

# User accessing unusual systems
| `tstats` summariesonly=true values(Authentication.dest) as dest_list
from datamodel=Authentication
by Authentication.user
| `drop_dm_object_name("Authentication")`
| mvexpand dest_list
| lookup user_baseline user dest OUTPUT expected
| where isnull(expected)
```

---

## 🎯 Exam Tips & Common Scenarios

### High-Frequency Topics

1. **Notable event workflow** (status, disposition)
2. **Correlation search creation** (SPL, scheduling, throttling)
3. **Asset/Identity management** (lookup formats)
4. **Data model requirements** (CIM compliance)
5. **Threat intelligence** (IOC types, usage)

### Common Exam Questions

**Q1**: "What is the correct notable event lifecycle?"
```
A: New → In Progress → Resolved → Closed
```

**Q2**: "Which field is required in asset_lookup_by_str?"
```
A: asset, ip (at minimum)
```

**Q3**: "How to prevent duplicate notables for same IP?"
```
A: Use throttling with "group by src_ip"
```

**Q4**: "What's the difference between status and disposition?"
```
A: Status = workflow stage (New/In Progress/Resolved/Closed)
   Disposition = outcome (TP/FP/Benign Positive)
```

### ES Administration Checklist

**Daily**:
```
□ Review notable events in Incident Review
□ Check security posture dashboard
□ Monitor ES system health
□ Review new threat intel
```

**Weekly**:
```
□ Tune correlation searches (reduce FPs)
□ Update asset/identity lookups
□ Review MTTD/MTTR metrics
□ Analyze risk trends
```

**Monthly**:
```
□ Audit ES user access
□ Review and optimize data models
□ Update threat intelligence feeds
□ Generate compliance reports
```

---

## 📚 Acronyms & Key Terms

| Term | Full Form | Meaning |
|------|-----------|---------|
| **ES** | Enterprise Security | Splunk SIEM app |
| **CIM** | Common Information Model | Data standardization |
| **TA** | Technology Add-on | Data parsing app |
| **IOC** | Indicator of Compromise | Threat indicator |
| **MTTD** | Mean Time to Detect | Average detection time |
| **MTTR** | Mean Time to Resolve | Average resolution time |
| **UAA** | User Activity Analysis | Behavioral analytics |
| **UBA** | User Behavior Analytics | ML-based anomaly detection |
| **MITRE ATT&CK** | - | Threat framework |

---

**Good luck with your SPLK-3001 ES Admin exam! 🛡️**

*Last Updated: January 2025*
