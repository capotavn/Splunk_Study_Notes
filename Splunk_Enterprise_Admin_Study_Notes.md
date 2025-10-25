# Splunk Enterprise Certified Admin (SPLK-1003) - Study Notes

## 📋 Exam Overview

**Exam Code**: SPLK-1003  
**Duration**: 60 minutes (57 minutes + 3 minutes for agreement)  
**Questions**: 56 multiple-choice questions  
**Passing Score**: 700/1000  
**Level**: Professional  
**Prerequisites**: Splunk Core Certified Power User (recommended)  
**Cost**: $130 USD  

---

## 📚 Exam Blueprint Breakdown

| Domain | Weight | Key Topics |
|--------|--------|------------|
| 1.0 Splunk Admin Basics | 5% | Components identification |
| 2.0 License Management | 5% | License types, violations |
| 3.0 Configuration Files | 5% | Directory structure, precedence, btool |
| 4.0 Splunk Indexes | 10% | Index structure, buckets, retention |
| 5.0 User Management | 5% | Roles, capabilities |
| 6.0 Authentication Management | 5% | LDAP, MFA |
| 7.0 Getting Data In | 5% | Input basics, forwarders |
| 8.0 Distributed Search | 10% | Search heads, peers |
| 9.0 Getting Data In - Staging | 5% | Indexing phases |
| 10.0 Configuring Forwarders | 5% | Forwarder options |
| 11.0 Forwarder Management | 10% | Deployment server |
| 12.0 Monitor Inputs | 5% | File/directory monitoring |
| 13.0 Network and Scripted Inputs | 5% | TCP/UDP, scripts |
| 14.0 Agentless Inputs | 5% | WMI, HEC |
| 15.0 Fine Tuning Inputs | 5% | Sourcetype, encoding |
| 16.0 Parsing Phase | 5% | Line breaking, timestamps |
| 17.0 Manipulating Raw Data | 5% | Transforms, routing, masking |

---

## 🏗️ Domain 1: Splunk Admin Basics (5%)

### 1.1 Identify Splunk Components

**Core Components Architecture**:

```
                    ┌─────────────────┐
                    │  Search Head    │ ← Users search here
                    │  (Search/UI)    │
                    └────────┬────────┘
                             │
                  ┌──────────┴──────────┐
                  │                     │
         ┌────────▼────────┐   ┌───────▼────────┐
         │    Indexer 1    │   │   Indexer 2    │ ← Store & index data
         │   (Storage)     │   │   (Storage)    │
         └────────▲────────┘   └───────▲────────┘
                  │                     │
         ┌────────┴─────────────────────┘
         │
┌────────┴─────────┐
│  Forwarder      │ ← Collect data
│  (UF/HF)        │
└──────────────────┘
```

**Component Roles**:

| Component | Function | RAM | CPU | Storage |
|-----------|----------|-----|-----|---------|
| **Universal Forwarder (UF)** | Data collection & forwarding | 50-100MB | 1 core | Minimal |
| **Heavy Forwarder (HF)** | Parsing, filtering, routing | 1-2GB | 2-4 cores | Low |
| **Indexer** | Index & store data | 12GB+ | 12+ cores | High (TB) |
| **Search Head (SH)** | Search interface & dashboards | 12GB+ | 16+ cores | 100-200GB |
| **Deployment Server** | Manage forwarders centrally | 4GB | 4 cores | Low |
| **License Master** | Manage licensing | 4GB | 2 cores | Low |
| **Cluster Master** | Manage indexer cluster | 4GB | 4 cores | Low |

**Supporting Components**:
- **Deployer**: Manages search head cluster
- **Monitoring Console**: Health monitoring
- **KV Store**: NoSQL database (bundled with Splunk)

---

## 📜 Domain 2: License Management (5%)

### 2.1 Identify License Types

**Enterprise License Types**:

| License Type | Description | Use Case | Daily Limit |
|--------------|-------------|----------|-------------|
| **Enterprise** | Full features | Production deployments | Custom (GB/day) |
| **Free** | Limited features, no auth | Dev/test, single user | 500MB/day |
| **Forwarder** | For forwarders only | Data collection | Unlimited |
| **Trial** | Full features, 60 days | Evaluation | 500MB/day |
| **Developer** | Dev environments | Non-production testing | 10GB/day |

**License Pool Types**:
- **Download Pool**: Default, auto-selected
- **Auto Pool**: Automatically allocates
- **Enterprise Pool**: Manual allocation

**License Stack**:
```
License Master (License Manager)
    ↓
License Pool (auto/download)
    ↓
License Slaves (Indexers, SH)
```

### 2.2 Understand License Violations

**Violation Types**:

1. **Warning (Daily)**: 
   - Exceeded license by 1-5x for 5 of last 30 days
   - **Impact**: Warning messages only

2. **Violation (Daily)**:
   - Exceeded license by 5x+ for 5 of last 30 days
   - **Impact**: Search warnings, no blocking

3. **Enforcement**:
   - After 30 days of violation
   - **Impact**: Blocks searches until resolved

**License Usage Check**:
```spl
index=_internal source=*license_usage.log
| stats sum(b) as bytes by idx
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb

# Check daily usage
index=_internal source=*license_usage.log type="Usage"
| timechart span=1d sum(b) as bytes
| eval GB = round(bytes/1024/1024/1024, 2)

# Find top sourcetypes by volume
index=_internal source=*license_usage.log
| stats sum(b) as bytes by st
| eval mb = round(bytes/1024/1024, 2)
| sort -mb | head 20
```

**License Configuration** (server.conf):
```conf
[license]
master_uri = https://license-master:8089
active_group = Enterprise

[lmpool:auto_generated_pool_enterprise]
description = Auto-generated pool
quota = 50GB
slaves = *
```

**Resolving Violations**:
1. **Reduce ingestion**: Filter unnecessary data
2. **Upgrade license**: Purchase more capacity
3. **Optimize parsing**: Use selective indexing
4. **Archive old data**: Move to cheaper storage

---

## ⚙️ Domain 3: Splunk Configuration Files (5%)

### 3.1 Configuration Directory Structure

**Key Directories**:
```
$SPLUNK_HOME/
├── etc/
│   ├── system/
│   │   ├── default/    ← Splunk defaults (DON'T EDIT)
│   │   └── local/      ← System overrides ✓
│   │
│   ├── apps/
│   │   └── <app_name>/
│   │       ├── default/    ← App defaults (DON'T EDIT)
│   │       ├── local/      ← App overrides ✓
│   │       └── metadata/
│   │           └── default.meta
│   │
│   ├── users/
│   │   └── <username>/
│   │       └── <app_name>/
│   │           └── local/  ← User preferences
│   │
│   ├── deployment-apps/    ← Deployment server apps
│   └── slave-apps/         ← Cluster master apps
```

### 3.2 Configuration Layering

**Layering Hierarchy** (Splunk merges configs from multiple locations):
```
1. System Default     $SPLUNK_HOME/etc/system/default/
2. App Default        $SPLUNK_HOME/etc/apps/<app>/default/
3. App Local          $SPLUNK_HOME/etc/apps/<app>/local/
4. System Local       $SPLUNK_HOME/etc/system/local/
```

**Attribute-Level Merging**:
- Splunk merges at **stanza level**
- Higher precedence **overwrites** lower
- Not **merged** (completely replaced)

### 3.3 Configuration Precedence

**Precedence Order** (Highest to Lowest):
```
1. System local         /etc/system/local/          [HIGHEST]
2. App local            /etc/apps/<app>/local/
3. App default          /etc/apps/<app>/default/
4. System default       /etc/system/default/        [LOWEST]
```

**Special Cases**:
- **User context**: User-level settings override all
- **Search time**: `props.conf` on Search Head
- **Index time**: `props.conf` + `transforms.conf` on Indexers/HF

**Best Practices**:
- ✅ Edit **local/** directories only
- ✅ Use **app/local** for app-specific configs
- ✅ Use **system/local** for global configs
- ❌ NEVER edit **default/** directories
- ❌ Don't mix system and app configs

### 3.4 Use btool to Examine Configuration

**btool Command**:
```bash
$SPLUNK_HOME/bin/splunk btool <conf_file> list [options]
```

**Common Commands**:
```bash
# Check inputs.conf
splunk btool inputs list --debug

# Check outputs.conf
splunk btool outputs list

# Check specific stanza
splunk btool props list access_combined

# Check for conflicts
splunk btool check

# Debug mode (shows file locations)
splunk btool inputs list --debug

# Validate configuration
splunk btool props list --debug | grep -A5 "access_combined"
```

**Example Output**:
```bash
$ splunk btool inputs list monitor:///var/log/apache2/ --debug

/opt/splunk/etc/apps/webserver/local/inputs.conf    [monitor:///var/log/apache2/]
/opt/splunk/etc/apps/webserver/local/inputs.conf    disabled = false
/opt/splunk/etc/apps/webserver/local/inputs.conf    index = web
/opt/splunk/etc/system/default/inputs.conf          sourcetype = access_combined
```

**Troubleshooting with btool**:
```bash
# Find where setting comes from
splunk btool server list --debug | grep serverName

# Check all indexes
splunk btool indexes list

# Check authentication
splunk btool authentication list

# Check if config will work after restart
splunk btool check --reload-http-server
```

---

## 💾 Domain 4: Splunk Indexes (10%)

### 4.1 Index Structure

**Physical Index Structure**:
```
$SPLUNK_HOME/var/lib/splunk/
└── <index_name>/
    ├── db/                    ← Hot, Warm, Cold buckets
    │   ├── hot_v1_0/
    │   ├── db_1234567890_1234567899_0/  ← Warm
    │   └── db_1234567900_1234567999_1/  ← Cold
    │
    ├── colddb/                ← Cold bucket storage (can be separate)
    ├── thaweddb/              ← Thawed buckets (restored from archive)
    └── summary/               ← Summary data
```

**Index Components**:
- **Buckets**: Directories containing indexed data
- **Rawdata journal**: Raw event data (compressed)
- **TSIDX files**: Indexed data (bloom filters, lexicon)
- **Metadata**: Event metadata (source, sourcetype, host)

### 4.2 Types of Index Buckets

**Bucket Lifecycle**:
```
HOT → WARM → COLD → FROZEN → THAWED
 ↓      ↓      ↓       ↓        ↓
Write  Read   Read   Archive  Restore
```

| Bucket Type | Status | Searchable | Location | Description |
|-------------|--------|------------|----------|-------------|
| **Hot** | Active writing | Yes | homePath/db | Currently being written to |
| **Warm** | Read-only | Yes | homePath/db | Full, rolled from hot |
| **Cold** | Read-only | Yes | coldPath | Older data, can be on cheaper storage |
| **Frozen** | Archived | No | - | Deleted or archived to external storage |
| **Thawed** | Restored | Yes | thawedPath | Restored from frozen for investigation |

**Bucket Rolling**:
```conf
[main]
# Hot→Warm when:
maxHotBuckets = 10           # Max hot buckets
maxHotSpanSecs = 7776000     # 90 days
maxDataSize = auto           # ~750MB per bucket

# Warm→Cold when:
maxWarmDBCount = 300         # Max warm buckets

# Cold→Frozen when:
frozenTimePeriodInSecs = 188697600  # 6 years
maxTotalDataSizeMB = 500000        # 500GB total
```

### 4.3 Check Index Data Integrity

**CLI Commands**:
```bash
# Check index status
splunk list index

# Detailed index info
splunk show index <index_name>

# Check bucket status
splunk show-bucket <bucket_path>

# Verify bucket integrity
splunk validate index <index_name>

# Rebuild corrupted bucket (last resort!)
splunk rebuild <bucket_path>
```

**Search Commands**:
```spl
# Check index sizes
| rest /services/data/indexes
| table title, currentDBSizeMB, maxTotalDataSizeMB, totalEventCount

# Find indexes nearing capacity
| rest /services/data/indexes
| eval usage_pct = round((currentDBSizeMB/maxTotalDataSizeMB)*100, 2)
| where usage_pct > 80
| table title, currentDBSizeMB, maxTotalDataSizeMB, usage_pct
| sort -usage_pct

# Check bucket ages
| dbinspect index=main
| stats min(startEpoch) as oldest, max(endEpoch) as newest by state
| eval oldest_time = strftime(oldest, "%Y-%m-%d"), newest_time = strftime(newest, "%Y-%m-%d")
| table state, oldest_time, newest_time

# Check for bucket issues
index=_internal source=*splunkd.log (ERROR OR WARN) (bucket OR index)
| stats count by component, log_level, message
```

### 4.4 indexes.conf Options

**Essential Settings**:
```conf
[<index_name>]
# Storage paths
homePath = $SPLUNK_DB/$_index_name/db
coldPath = $SPLUNK_DB/$_index_name/colddb
thawedPath = $SPLUNK_DB/$_index_name/thaweddb

# Hot bucket settings
maxHotBuckets = 10
maxHotIdleSecs = 0           # Roll hot→warm after idle time
maxHotSpanSecs = 7776000     # 90 days max span

# Data retention
frozenTimePeriodInSecs = 188697600  # 6 years
maxTotalDataSizeMB = 500000         # 500GB

# Bucket size
maxDataSize = auto           # Auto-calculated (~750MB)
# maxDataSize = auto_high_volume  # For high-volume (~10GB)

# Search optimization
maxMemMB = 20               # Max memory per search
maxConcurrentOptimizes = 6  # Parallel bucket optimization
```

**Index Creation Example**:
```conf
[security]
homePath = /data/splunk/security/db
coldPath = /data/splunk/security/colddb
thawedPath = /data/splunk/security/thaweddb
maxHotBuckets = 10
maxTotalDataSizeMB = 1000000  # 1TB
frozenTimePeriodInSecs = 31536000  # 1 year
maxDataSize = auto_high_volume

[web]
homePath = $SPLUNK_DB/web/db
coldPath = $SPLUNK_DB/web/colddb
maxTotalDataSizeMB = 500000  # 500GB
frozenTimePeriodInSecs = 15552000  # 180 days

[metrics]
homePath = $SPLUNK_DB/metrics/db
coldPath = $SPLUNK_DB/metrics/colddb
datatype = metric            # For metrics data
frozenTimePeriodInSecs = 7776000  # 90 days
```

### 4.5 The Fishbucket

**Purpose**: Track file input progress to prevent duplicate indexing

**Location**: 
```
$SPLUNK_HOME/var/lib/splunk/fishbucket/
```

**How it Works**:
- Stores **CRC** (checksum) of first 256 bytes
- Tracks **file position** (seek pointer)
- Prevents **re-indexing** on restart

**Fishbucket Index**:
```spl
index=_thefishbucket
| stats count by source
```

**Reset Fishbucket** (forces re-index):
```bash
# Stop Splunk
splunk stop

# Remove fishbucket
rm -rf $SPLUNK_HOME/var/lib/splunk/fishbucket/*

# Start Splunk
splunk start

# Or via CLI (Splunk 8.0+)
splunk cmd btprobe -d $SPLUNK_HOME/var/lib/splunk/fishbucket --reset
```

**Use Cases**:
- File was **truncated** and needs re-indexing
- Testing with **same data** multiple times
- **Migration** scenarios

### 4.6 Apply Data Retention Policy

**Retention Strategies**:

1. **Time-based**:
```conf
[security]
frozenTimePeriodInSecs = 15552000  # 180 days
coldToFrozenDir = /archive/security  # Archive location
```

2. **Size-based**:
```conf
[metrics]
maxTotalDataSizeMB = 100000  # 100GB
```

3. **Combined**:
```conf
[web]
frozenTimePeriodInSecs = 7776000   # 90 days
maxTotalDataSizeMB = 500000        # 500GB
# Whichever limit hits first
```

**Archive to External Storage**:
```conf
[main]
frozenTimePeriodInSecs = 31536000  # 1 year
coldToFrozenDir = /mnt/archive/splunk/$_index_name
# Moves buckets here instead of deleting
```

**Automated Cleanup Script**:
```bash
#!/bin/bash
# Clean up old archived buckets

ARCHIVE_DIR="/mnt/archive/splunk"
RETENTION_DAYS=730  # 2 years

find $ARCHIVE_DIR -type d -name "db_*" -mtime +$RETENTION_DAYS -exec rm -rf {} \;
```

**Smart Store** (Cloud-based retention):
```conf
[main]
# Smart Store settings
remotePath = volume:s3_volume/$_index_name
# Automatically moves data to S3
```

---

## 👥 Domain 5: Splunk User Management (5%)

### 5.1 User Roles in Splunk

**Default Roles**:

| Role | Capabilities | Use Case |
|------|--------------|----------|
| **admin** | Full system access | Splunk administrators |
| **power** | Create/edit knowledge objects | Power users, analysts |
| **user** | Basic search & view dashboards | General users |
| **can_delete** | Delete indexed data | Compliance officers |

**Role Hierarchy**:
```
admin (inherits all)
  └── power (inherits user)
      └── user
```

**Key Capabilities**:

```conf
# admin
edit_user
edit_roles_grantable
install_apps
edit_indexer_discovery

# power
edit_tcp
edit_sourcetypes
schedule_search
edit_scripted

# user  
search
list_settings
```

### 5.2 Create a Custom Role

**Via UI**: Settings → Access Controls → Roles → New Role

**Via CLI** (authorize.conf):
```conf
[role_security_analyst]
# Inherit from power role
imported_roles = power

# Specific capabilities
edit_tcp = enabled
edit_sourcetypes = enabled
schedule_search = enabled
embed_report = enabled

# Index restrictions
srchIndexesAllowed = security;firewall;ids
srchIndexesDefault = security

# Search restrictions
srchJobsQuota = 10
srchDiskQuota = 10000
rtSrchJobsQuota = 3

# Time restriction
cumulativeSrchJobsQuota = 100
cumulativeRTSrchJobsQuota = 10
```

**Real-World Examples**:

```conf
# SOC Analyst Role
[role_soc_analyst]
imported_roles = power
srchIndexesAllowed = security;firewall;ids;auth;network
srchIndexesDefault = security
schedule_search = enabled
edit_tcp = disabled
install_apps = disabled

# Compliance Auditor
[role_compliance]
imported_roles = user
srchIndexesAllowed = audit;compliance
srchIndexesDefault = audit
can_delete = enabled
delete_by_keyword = enabled

# Developer Role
[role_developer]
imported_roles = power
edit_scripted = enabled
admin_all_objects = enabled
srchIndexesAllowed = *
install_apps = enabled
```

### 5.3 Add Splunk Users

**Via UI**: Settings → Access Controls → Users → New User

**Via CLI**:
```bash
# Create user
splunk add user <username> -password <password> -role <role>

# Examples
splunk add user john -password SecureP@ss123 -role power
splunk add user analyst1 -password TempPass! -role role_soc_analyst

# Edit user
splunk edit user analyst1 -role admin

# Remove user
splunk remove user analyst1

# List users
splunk list user
```

**Via REST API**:
```bash
curl -k -u admin:password https://localhost:8089/servicesNS/admin/search/authentication/users \
  -d name=newuser \
  -d password=SecurePass123 \
  -d roles=power \
  -d email=user@company.com
```

**Bulk User Import** (Python script):
```python
import splunklib.client as client

service = client.connect(host='localhost', port=8089, username='admin', password='password')

users = [
    {'name': 'analyst1', 'password': 'Pass1!', 'roles': 'role_soc_analyst'},
    {'name': 'analyst2', 'password': 'Pass2!', 'roles': 'role_soc_analyst'},
]

for user in users:
    service.users.create(user['name'], user['password'], user['roles'])
```

---

## 🔐 Domain 6: Splunk Authentication Management (5%)

### 6.1 Integrate Splunk with LDAP

**authentication.conf**:
```conf
[authentication]
authType = LDAP
authSettings = ldap_strategy

[ldap_strategy]
SSLEnabled = 1
anonymous = 0
bindDN = cn=splunk,ou=service-accounts,dc=company,dc=com
bindDNpassword = $7$encrypted_password
host = ldap.company.com
port = 636
userBaseDN = ou=users,dc=company,dc=com
userBaseFilter = (objectClass=user)
userNameAttribute = sAMAccountName
realNameAttribute = displayName
emailAttribute = mail

groupBaseDN = ou=groups,dc=company,dc=com
groupBaseFilter = (objectClass=group)
groupNameAttribute = cn
groupMemberAttribute = member
nestedGroups = 1

# Map LDAP groups to Splunk roles
[roleMap_ldap_strategy]
admin = CN=Splunk-Admins,OU=Groups,DC=company,DC=com
power = CN=Splunk-PowerUsers,OU=Groups,DC=company,DC=com
user = CN=Splunk-Users,OU=Groups,DC=company,DC=com
role_soc_analyst = CN=SOC-Analysts,OU=Groups,DC=company,DC=com
```

**Test LDAP Connection**:
```bash
splunk test authentication -debug

# Specific user test
splunk search "index=_audit action=login user=testuser"
```

**Common LDAP Issues**:
1. **Bind DN incorrect**: Check DN syntax
2. **SSL certificate**: Install CA cert in `$SPLUNK_HOME/etc/auth/`
3. **Group mapping**: Verify group DN paths
4. **Nested groups**: Enable if using AD groups

### 6.2 Other User Authentication Options

**SAML (Single Sign-On)**:
```conf
[authentication]
authType = SAML
authSettings = saml_settings

[saml_settings]
entityId = https://splunk.company.com
idpSSOUrl = https://idp.company.com/sso
idpSLOUrl = https://idp.company.com/logout
idpCertPath = /opt/splunk/etc/auth/idp-cert.pem
```

**RADIUS**:
```conf
[authentication]
authType = RADIUS
authSettings = radius_settings

[radius_settings]
host = radius.company.com
port = 1812
secret = $7$encrypted_shared_secret
timeout = 10
```

**Scripted Authentication**:
```conf
[authentication]
authType = Scripted
authSettings = script_settings

[script_settings]
scriptPath = $SPLUNK_HOME/etc/auth/scripts/custom_auth.py
```

### 6.3 Enable Multifactor Authentication (MFA)

**Duo Security Integration**:

1. **Install Duo App** from Splunkbase

2. **Configure authentication.conf**:
```conf
[authentication]
authType = Duo-MFA
authSettings = duo_settings

[duo_settings]
integrationKey = <DUO_IKEY>
secretKey = <DUO_SKEY>
apiHostname = api-xxxxx.duosecurity.com
enableMFA = 1
```

3. **Test MFA**:
   - Login via UI
   - Should prompt for Duo push/SMS

**TOTP (Time-based One-Time Password)**:
```conf
[authentication]
authType = TOTP
authSettings = totp_settings

[totp_settings]
enable = 1
issuer = Splunk-Company
algorithm = SHA1
digits = 6
period = 30
```

**Force MFA for Specific Roles**:
```conf
[roleMap_LDAP]
admin = CN=Splunk-Admins,DC=company,DC=com;forceMFA=1
```

---

## 📥 Domain 7: Getting Data In (5%)

### 7.1 Basic Input Settings

**inputs.conf Structure**:
```conf
[<input_type>://<path_or_name>]
index = <target_index>
sourcetype = <sourcetype>
source = <source_name>
host = <host_name>
disabled = false | true
```

**Common Input Types**:
```conf
# Monitor files
[monitor:///var/log/apache2/access.log]
index = web
sourcetype = access_combined
disabled = false

# Monitor directory (recursive)
[monitor:///var/log/app/]
index = application
sourcetype = app_log
recursive = true
whitelist = \.log$
blacklist = \.gz$

# TCP input
[tcp://9997]
sourcetype = syslog
index = network

# UDP input
[udp://514]
sourcetype = syslog
index = syslog
no_appending_timestamp = true

# Script input
[script://./bin/scripts/cpu_metrics.sh]
index = metrics
sourcetype = system_metrics
interval = 60
```

### 7.2 List Splunk Forwarder Types

**Forwarder Comparison**:

| Feature | Universal Forwarder | Heavy Forwarder |
|---------|---------------------|-----------------|
| **Size** | ~15MB | Full Splunk (~200MB) |
| **Parsing** | Minimal | Full parsing |
| **Filtering** | Basic | Advanced (routing) |
| **SSL** | Yes | Yes |
| **Indexing** | No | Optional (local indexing) |
| **Use Case** | Simple log forwarding | Complex parsing, routing |
| **Resource** | Very light | Moderate |

**When to Use UF**:
- Simple log collection
- Lightweight endpoints (laptops, IoT)
- No parsing needed

**When to Use HF**:
- Complex parsing before indexing
- Data filtering/routing
- Intermediate aggregation
- Load balancing

### 7.3 Configure the Forwarder

**Universal Forwarder Setup**:

1. **Install UF**:
```bash
./splunkforwarder-xxx.tgz
cd splunkforwarder
./bin/splunk start --accept-license
```

2. **Configure outputs.conf**:
```conf
[tcpout]
defaultGroup = indexer_pool

[tcpout:indexer_pool]
server = indexer1.company.com:9997, indexer2.company.com:9997
autoLBFrequency = 30
useACK = true
compressed = true

[tcpout-server://indexer1.company.com:9997]
[tcpout-server://indexer2.company.com:9997]
```

3. **Configure inputs.conf**:
```conf
[monitor:///var/log/app/]
index = application
sourcetype = app_log
```

4. **Enable SSL** (outputs.conf):
```conf
[tcpout:indexer_pool]
server = indexer1:9997
sslVerifyServerCert = true
sslRootCAPath = /opt/splunkforwarder/etc/auth/cacert.pem
sslCertPath = /opt/splunkforwarder/etc/auth/client.pem
sslPassword = $7$encrypted
```

### 7.4 Add Input to UF Using CLI

**CLI Commands**:
```bash
# Add monitor input
./splunk add monitor /var/log/apache2/access.log \
  -index web \
  -sourcetype access_combined

# Add TCP input
./splunk add tcp 9997 \
  -sourcetype syslog \
  -index network

# Add UDP input
./splunk add udp 514 \
  -sourcetype syslog

# Add script
./splunk add exec /path/to/script.sh \
  -interval 60 \
  -index metrics

# Set forward server
./splunk add forward-server indexer.company.com:9997

# List inputs
./splunk list monitor
./splunk list tcp
./splunk list forward-server

# Restart
./splunk restart
```

---

## 🔍 Domain 8: Distributed Search (10%)

### 8.1 How Distributed Search Works

**Architecture**:
```
Search Head (Coordinator)
    ↓ (sends search)
    ├─→ Indexer 1 (Search Peer)
    ├─→ Indexer 2 (Search Peer)
    └─→ Indexer 3 (Search Peer)
    ↑ (return results)
Search Head (Merges & displays)
```

**Search Flow**:
1. User submits search on **Search Head**
2. SH **distributes** search to all Search Peers
3. Each Indexer **searches local data**
4. Indexers return **partial results**
5. SH **merges** and **sorts** results
6. SH displays **final results** to user

**Search Phases**:
- **Phase 1**: Keyword search on all peers
- **Phase 2**: Field extraction and filtering
- **Phase 3**: Aggregate and report (on SH)

### 8.2 Roles of Search Head and Search Peers

**Search Head Responsibilities**:
- Receive search requests
- Parse SPL
- Distribute to peers
- Merge results
- Run dashboards
- Store knowledge objects

**Search Peer (Indexer) Responsibilities**:
- Store indexed data
- Execute searches on local data
- Return results to SH
- No dashboards/UI

**Communication**:
- Uses **port 8089** (management port)
- Requires **authentication**
- Can use **SSL**

### 8.3 Configure Distributed Search Group

**On Search Head** (distsearch.conf):
```conf
[distributedSearch]
servers = https://indexer1:8089, https://indexer2:8089, https://indexer3:8089
disabled = false
shareBundles = true

[distributedSearch:indexer_cluster]
servers = https://indexer1:8089, https://indexer2:8089
default = true
```

**CLI Setup**:
```bash
# Add search peer
./splunk add search-server https://indexer1:8089 -auth admin:password

# List search peers
./splunk list search-server

# Remove search peer
./splunk remove search-server https://indexer1:8089

# Edit search peer
./splunk edit search-server https://indexer1:8089 -disabled true

# Test connectivity
./splunk test connectivity -auth admin:password
```

**Bundle Replication**:
```conf
[replicationSettings]
maxMemoryBundleSize = 104857600  # 100MB
maxBundleSize = 104857600
concerningReplicatedFileSize = 52428800  # 50MB
replicationPolicy = idxc
```

**Search Peer Authentication**:
```bash
# Exchange keys
./splunk edit user admin -password newpassword

# Verify on SH
./splunk list search-server -auth admin:newpassword
```

### 8.4 Search Head Scaling Options

**1. Single Search Head**:
```
Pros: Simple, easy to manage
Cons: Single point of failure, limited capacity
Use: < 15 users, basic searches
```

**2. Search Head Pooling** (Deprecated):
```
Multiple independent SHs
Pros: Load distribution
Cons: No knowledge object sync, deprecated
```

**3. Search Head Clustering** (Recommended):
```
                  ┌──────────────┐
                  │   Deployer   │ ← Manages cluster
                  └──────┬───────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐     ┌────▼────┐     ┌────▼────┐
    │  SH 1   │────▶│  SH 2   │────▶│  SH 3   │ ← Captain
    │ Member  │     │ Member  │     │ (Auto)  │
    └─────────┘     └─────────┘     └─────────┘
         │               │               │
         └───────────────┴───────────────┘
                         │
                   Search Peers
```

**SHC Configuration** (server.conf):
```conf
[shclustering]
id = <unique_id>
pass_4symm_key = $7$encrypted
shcluster_label = production_shc
mgmt_uri = https://sh1.company.com:8089
replication_factor = 3
election = true

[replication_port://9000]
```

**Captain Election**:
- Automatic based on **votes**
- Requires **majority** (n/2 + 1)
- Captain manages **replication**

**Deployer Setup**:
```bash
# Initialize deployer
./splunk init shcluster-config \
  -mgmt_uri https://deployer:8089 \
  -replication_port 9000 \
  -shcluster_label production

# Push apps to cluster
./splunk apply shcluster-bundle \
  -target https://sh1:8089 \
  -auth admin:password
```

---

## 🔧 Domain 9-17: Data Input and Processing

### 9.1 Three Phases of Splunk Indexing

**Indexing Pipeline**:
```
INPUT → PARSING → INDEXING
```

**Phase 1: INPUT**
- Data ingestion
- Source identification
- Metadata assignment (source, sourcetype, host)
- TCP buffering

**Phase 2: PARSING**
- Line breaking
- Timestamp recognition
- Character encoding
- Event segmentation
- Annotate events with metadata

**Phase 3: INDEXING**
- Compression
- Write to disk (buckets)
- Build TSIDX (index files)
- Create bloom filters

**Configuration Files by Phase**:
| Phase | Config Files | Location |
|-------|--------------|----------|
| INPUT | inputs.conf | UF, HF, Indexer |
| PARSING | props.conf, transforms.conf | HF, Indexer |
| INDEXING | indexes.conf | Indexer |

### Input Configuration Examples

**Monitor Inputs** (inputs.conf):
```conf
# Basic file monitoring
[monitor:///var/log/app.log]
index = application
sourcetype = app_log
disabled = false

# Directory with whitelist/blacklist
[monitor:///var/log/apache2/]
index = web
sourcetype = access_combined
whitelist = \.(access|error)\.log$
blacklist = \.gz$|\.bz2$
recursive = true
followTail = 0

# Windows Event Log
[WinEventLog://Security]
index = windows
disabled = false
```

**Network Inputs**:
```conf
# TCP
[tcp://9997]
sourcetype = syslog
index = network
connection_host = ip

# UDP
[udp://514]
sourcetype = syslog
index = syslog
no_appending_timestamp = true
```

**Script Inputs**:
```conf
[script://./bin/get_cpu_usage.sh]
index = metrics
sourcetype = cpu_metrics
interval = 60
source = cpu_monitor
disabled = false
```

**HTTP Event Collector (HEC)**:
```conf
[http://splunk_hec]
disabled = false
port = 8088
enableSSL = 1
dedicatedIoThreads = 2

# Create token via UI or CLI
./splunk http-event-collector create hec_token \
  -uri https://localhost:8089 \
  -description "App metrics" \
  -disabled false \
  -index metrics \
  -indexes application,metrics
```

### Parsing Configuration

**props.conf** (Line Breaking):
```conf
[app_log]
# Line breaking
SHOULD_LINEMERGE = true
BREAK_ONLY_BEFORE = ^\d{4}-\d{2}-\d{2}
MAX_EVENTS = 1000
LINE_BREAKER = ([\r\n]+)\d{4}-\d{2}-\d{2}

# Timestamp recognition
TIME_PREFIX = ^
TIME_FORMAT = %Y-%m-%d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 25
TZ = UTC

# Character encoding
CHARSET = UTF-8
```

**transforms.conf** (Data Routing):
```conf
# Route to different index by content
[route_to_security]
REGEX = priority=(high|critical)
DEST_KEY = _MetaData:Index
FORMAT = security

[route_to_dev]
REGEX = env=dev
DEST_KEY = _MetaData:Index
FORMAT = dev_index

# props.conf reference
[sourcetype_name]
TRANSFORMS-routing = route_to_security, route_to_dev
```

**Masking Sensitive Data**:
```conf
# transforms.conf
[mask_ssn]
REGEX = \d{3}-\d{2}-(\d{4})
FORMAT = XXX-XX-$1
DEST_KEY = _raw

[mask_credit_card]
REGEX = (\d{4})\d{8}(\d{4})
FORMAT = $1********$2
DEST_KEY = _raw

# props.conf
[access_log]
TRANSFORMS-mask = mask_ssn, mask_credit_card
```

---

## 🚀 Exam Tips & Common Scenarios

### Common Exam Questions

**1. Configuration Precedence**:
```
Q: Where should you edit to override system defaults?
A: /etc/system/local/ (highest) or /etc/apps/<app>/local/
```

**2. Forwarder Types**:
```
Q: When to use Heavy Forwarder vs Universal Forwarder?
A: HF for complex parsing/routing, UF for simple forwarding
```

**3. Bucket Lifecycle**:
```
Q: What happens when frozenTimePeriodInSecs is reached?
A: Bucket moves to frozen (deleted or archived to coldToFrozenDir)
```

**4. btool Usage**:
```
Q: How to find which file sets a configuration?
A: splunk btool <conf> list --debug
```

**5. License Violations**:
```
Q: What happens after 30 days of license violation?
A: Search blocking is enforced
```

### Troubleshooting Scenarios

**Forwarder Not Sending Data**:
```bash
# Check outputs.conf
./splunk btool outputs list --debug

# Check splunkd.log
tail -f $SPLUNK_HOME/var/log/splunk/splunkd.log | grep -i error

# Test connection
./splunk list forward-server
```

**Index Not Receiving Data**:
```spl
# Check internal logs
index=_internal source=*metrics.log group=queue name=indexqueue
| stats avg(current_size_kb) by host

# Check inputs
index=_internal source=*splunkd.log component=TailReader
| stats count by name
```

**LDAP Authentication Failing**:
```bash
# Test LDAP
./splunk test authentication -debug

# Check logs
index=_audit action=login | stats count by user, info
```

---

## 📚 Acronyms & Key Terms

| Term | Meaning |
|------|---------|
| **UF** | Universal Forwarder |
| **HF** | Heavy Forwarder |
| **SH** | Search Head |
| **SHC** | Search Head Cluster |
| **DS** | Deployment Server |
| **LM** | License Master |
| **CM** | Cluster Master |
| **HEC** | HTTP Event Collector |
| **TSIDX** | Time-Series Index |
| **CRC** | Cyclic Redundancy Check |
| **DN** | Distinguished Name (LDAP) |
| **MFA** | Multi-Factor Authentication |

---

**Good luck with your SPLK-1003 exam! 🎯**

*Last Updated: January 2025*
