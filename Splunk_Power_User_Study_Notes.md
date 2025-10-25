# Splunk Core Certified Power User (SPLK-1002) - Study Notes

## 📋 Exam Overview

**Exam Code**: SPLK-1002  
**Duration**: 60 minutes (57 minutes + 3 minutes for agreement)  
**Questions**: 65 multiple-choice questions  
**Passing Score**: 700/1000  
**Level**: Entry  
**Prerequisites**: None (recommended: Splunk Fundamentals 1 & 2)  
**Cost**: $130 USD  

---

## 📚 Exam Blueprint Breakdown

| Domain | Weight | Focus Areas |
|--------|--------|-------------|
| 1.0 Transforming Commands for Visualizations | 5% | chart, timechart |
| 2.0 Filtering and Formatting Results | 10% | eval, search, where, fillnull |
| 3.0 Correlating Events | 15% | transactions, stats comparison |
| 4.0 Creating and Managing Fields | 10% | Field Extractor (FX) |
| 5.0 Field Aliases and Calculated Fields | 10% | Aliases, calculated fields |
| 6.0 Tags and Event Types | 10% | Tags, event types |
| 7.0 Macros | 10% | Basic & parameterized macros |
| 8.0 Workflow Actions | 10% | GET, POST, Search actions |
| 9.0 Data Models | 10% | Data model creation, Pivot |
| 10.0 Common Information Model (CIM) | 10% | CIM Add-On, normalization |

---

## 🔍 Domain 1: Using Transforming Commands for Visualizations (5%)

### 1.1 The `chart` Command

**Purpose**: Create tabular output and visualizations with one or two dimensions

**Basic Syntax**:
```spl
... | chart <function> [by <row-split> <column-split>]
```

**Key Concepts**:
- **Row split**: First BY clause (rows)
- **Column split**: Second BY clause (columns)
- **Limit**: Max 50,000 rows by default

**Examples**:
```spl
# Single dimension - count by status
index=web | chart count by status

# Two dimensions - status by host
index=web | chart count by status, host

# Multiple stats functions
index=web | chart avg(response_time) max(response_time) by uri

# Using OVER and BY (alternate syntax)
index=web | chart count OVER host BY status

# Span with chart
index=web | chart count span=1h by _time
```

**Common Functions with chart**:
- `count`, `dc()`, `sum()`, `avg()`, `min()`, `max()`
- `values()`, `list()`, `first()`, `last()`

**Chart Options**:
```spl
# Limit columns
| chart count by src, dest limit=20

# Use log scale
| chart count useother=false usenull=false

# Format as percentage
| chart count by category | eval percent=round(count/sum(count)*100,2)
```

### 1.2 The `timechart` Command

**Purpose**: Statistical aggregation over time (always uses _time)

**Basic Syntax**:
```spl
... | timechart [span=<time>] <function> [by <field>] [limit=<int>]
```

**Key Differences from chart**:
- Always uses `_time` as X-axis
- Better for time-series data
- Automatic time bucketing

**Examples**:
```spl
# Basic timechart - events over time
index=security | timechart count

# Custom time span
index=security | timechart span=15m count

# Split by field (max 10 series by default)
index=web | timechart span=1h count by status

# Multiple stats
index=web | timechart span=30m avg(response_time) max(response_time)

# Top N series
index=firewall | timechart span=5m count by src_ip limit=5 useother=false

# Per-hour averages
index=metrics | timechart span=1h avg(cpu_usage) by host
```

**Time Span Examples**:
| Span | Use Case |
|------|----------|
| `span=5m` | Real-time monitoring (5 minutes) |
| `span=1h` | Hourly trends |
| `span=1d` | Daily reports |
| `span=1w` | Weekly analysis |
| `span=1mon` | Monthly summaries |

**Common Pitfalls**:
- ⚠️ Don't use `BY _time` with timechart (it's automatic)
- ⚠️ Default limit is 10 series, use `limit=0` for unlimited
- ⚠️ `useother=false` excludes "OTHER" bucket

---

## 🔧 Domain 2: Filtering and Formatting Results (10%)

### 2.1 The `eval` Command

**Purpose**: Calculate expressions, create/modify fields

**Syntax**:
```spl
... | eval <field>=<expression> [, <field>=<expression>]...
```

**Common Functions**:

#### Mathematical Functions
```spl
# Basic math
| eval total_mb = bytes / 1024 / 1024
| eval percentage = (success_count / total_count) * 100
| eval duration_minutes = duration / 60

# Rounding
| eval rounded = round(value, 2)
| eval ceiling = ceil(value)
| eval floor = floor(value)

# Power and logs
| eval squared = pow(value, 2)
| eval log_value = log(value, 10)
```

#### String Functions
```spl
# Concatenation
| eval full_name = first_name." ".last_name
| eval log_path = "/var/log/".app."/error.log"

# Case conversion
| eval upper_user = upper(user)
| eval lower_host = lower(host)

# Substring extraction
| eval domain = substr(email, strpos(email, "@")+1)
| eval first_three = substr(username, 1, 3)

# String replacement
| eval cleaned = replace(raw_data, "\n", " ")
| eval masked_cc = replace(credit_card, "\d(?=\d{4})", "X")

# Length
| eval str_len = len(message)
```

#### Conditional Functions
```spl
# if statement
| eval status_text = if(status=200, "OK", "Error")

# case statement (preferred for multiple conditions)
| eval severity = case(
    error_count > 100, "Critical",
    error_count > 50, "High",
    error_count > 10, "Medium",
    error_count > 0, "Low",
    1=1, "None"
)

# Nested conditions
| eval risk = if(score > 80, "High", 
                if(score > 50, "Medium", "Low"))

# Boolean logic
| eval is_critical = if(priority="high" AND env="prod", "yes", "no")
```

#### Date/Time Functions
```spl
# Current time
| eval current = now()

# Time formatting
| eval human_time = strftime(_time, "%Y-%m-%d %H:%M:%S")
| eval date_only = strftime(_time, "%Y-%m-%d")
| eval hour = strftime(_time, "%H")

# Time calculations
| eval age_seconds = now() - _time
| eval age_hours = round((now() - _time) / 3600, 2)
| eval tomorrow = relative_time(now(), "+1d")

# Parse time strings
| eval epoch_time = strptime(time_string, "%Y-%m-%d %H:%M:%S")
```

#### Comparison Functions
```spl
# Null handling
| eval cleaned = coalesce(field1, field2, "default")
| eval has_value = if(isnotnull(important_field), "yes", "no")

# Type checking
| eval is_number = if(isnum(value), "numeric", "string")

# Validation
| eval valid_email = if(match(email, "^[^@]+@[^@]+\.[^@]+$"), "valid", "invalid")
```

#### Statistical Functions
```spl
# Min/Max
| eval highest = max(value1, value2, value3)
| eval lowest = min(val1, val2, val3)

# Random
| eval random_val = random()
| eval random_0_to_100 = random() % 100
```

### 2.2 The `search` and `where` Commands

**Purpose**: Filter events based on conditions

#### `search` Command

**Characteristics**:
- Can use keyword searches
- Works with wildcards
- Uses index-time fields efficiently
- Can be implicit (at start of pipeline)

**Examples**:
```spl
# Implicit search (fastest)
index=web status=200 user=admin

# Explicit search
index=web | search status=200 user=admin

# OR conditions
| search status=200 OR status=201 OR status=204
| search status IN (200, 201, 204)

# Wildcards
| search user=admin*
| search source="/var/log/*.log"

# NOT operator
| search NOT status=200
| search status!=200

# Field existence
| search error_code=*

# Numeric ranges
| search bytes>1000000
| search response_time>=500 response_time<1000
```

#### `where` Command

**Characteristics**:
- Evaluates Boolean expressions
- Must use double quotes for strings
- More flexible with calculations
- Works with eval-like functions

**Examples**:
```spl
# String comparison (requires quotes)
| where status="200"
| where user="admin" OR user="root"

# Numeric comparisons
| where bytes > 1000000
| where response_time >= 500 AND response_time < 1000

# Calculations
| where (bytes_in + bytes_out) > 1000000
| where round(cpu_usage, 0) == 100

# Functions
| where len(username) > 10
| where match(email, ".*@company\.com$")
| where isnotnull(important_field)

# Null checks
| where isnull(error_code)
| where isnotnull(user)

# Complex conditions
| where (status="200" AND bytes > 1000000) OR priority="high"
```

**Key Differences**:

| Feature | `search` | `where` |
|---------|----------|---------|
| String quotes | Optional | Required |
| Wildcards | Yes | No (use match()) |
| Field existence | field=* | isnotnull(field) |
| Calculations | Limited | Full eval support |
| Performance | Faster for simple | Better for complex |

### 2.3 The `fillnull` Command

**Purpose**: Replace null values with specified values

**Syntax**:
```spl
... | fillnull [value=<string>] [<field-list>]
```

**Examples**:
```spl
# Fill all nulls with default
| fillnull value="Unknown"

# Fill specific fields
| fillnull value="N/A" user, action, result

# Fill with 0 for metrics
| fillnull value=0 error_count, warning_count

# Fill with field-specific values
| fillnull value="No User" user 
| fillnull value=0 bytes

# Before stats/chart to prevent gaps
index=web 
| timechart span=1h count by status
| fillnull value=0
```

**Use Cases**:
1. **Data completeness** for reporting
2. **Preventing chart gaps** in timecharts
3. **Default values** for missing data
4. **Data quality** checks

**Alternative - using eval**:
```spl
# More flexible null handling
| eval user = coalesce(user, "Unknown")
| eval status = if(isnull(status), "N/A", status)
```

---

## 🔗 Domain 3: Correlating Events (15%)

### 3.1 Identify Transactions

**Purpose**: Group related events into transactions

**Key Concepts**:
- **Session ID**: Common field linking events
- **Time-based**: Events within a time window
- **Start/End patterns**: Events with defined boundaries

**Transaction Characteristics**:
```
Transaction = Multiple events grouped by:
1. Common field value (sessionid, user, IP)
2. Time constraints (maxspan, maxpause)
3. Start/End conditions (startswith, endswith)
```

### 3.2 Group Events Using Fields

**The `transaction` Command**:

**Basic Syntax**:
```spl
... | transaction <field-list> [maxspan=<time>] [maxpause=<time>]
```

**Examples**:
```spl
# Group by session ID
index=web | transaction session_id

# Group by multiple fields
index=firewall | transaction src_ip, dest_ip

# Group by user across hosts
index=app | transaction user maxspan=30m

# Complex transaction
index=web 
| transaction session_id maxspan=30m maxpause=5m
```

**Transaction Fields Created**:
- `duration`: Total time span
- `eventcount`: Number of events in transaction
- `_raw`: Combined raw events

### 3.3 Group Events Using Fields and Time

**Time Constraints**:

| Parameter | Description | Example |
|-----------|-------------|---------|
| **maxspan** | Max total duration | `maxspan=1h` |
| **maxpause** | Max gap between events | `maxpause=5m` |
| **maxevents** | Max events in transaction | `maxevents=100` |
| **startswith** | Start pattern | `startswith="login"` |
| **endswith** | End pattern | `endswith="logout"` |

**Examples**:
```spl
# User session with 30-min timeout
index=app 
| transaction user maxspan=30m maxpause=10m

# Login to logout session
index=auth 
| transaction user startswith="login" endswith="logout" maxspan=1h

# Shopping cart transaction
index=ecommerce 
| transaction cart_id 
    startswith=eval(action="add_to_cart") 
    endswith=eval(action="checkout")
    maxspan=2h maxpause=30m
```

### 3.4 Search with Transactions

**Filtering Transactions**:
```spl
# Transactions longer than 1 hour
index=web 
| transaction session_id maxspan=4h
| where duration > 3600

# Transactions with many events
index=app 
| transaction user maxspan=30m
| where eventcount > 50

# Failed transactions (no purchase)
index=ecommerce 
| transaction cart_id startswith="add_to_cart" maxspan=2h
| where eventcount > 0 AND NOT match(_raw, "purchase_complete")

# Abandoned shopping carts
index=web 
| transaction session_id maxspan=1h
| search "add_to_cart" NOT "checkout"
```

### 3.5 Report on Transactions

**Statistics on Transactions**:
```spl
# Average transaction duration
index=web 
| transaction session_id maxspan=2h
| stats avg(duration) as avg_duration, 
         max(duration) as max_duration,
         avg(eventcount) as avg_events

# Transaction counts by user
index=app 
| transaction user maxspan=30m
| stats count as transaction_count by user
| sort -transaction_count

# Long-running transactions
index=web 
| transaction session_id maxspan=4h
| where duration > 1800
| table session_id, duration, eventcount, _time
| eval duration_mins = round(duration/60, 2)

# Conversion funnel
index=ecommerce 
| transaction user_id startswith="view_product" endswith="purchase" maxspan=1d
| stats count as conversions
```

### 3.6 Determine When to Use Transactions vs. Stats

**Decision Matrix**:

| Use `transaction` when... | Use `stats` when... |
|---------------------------|---------------------|
| Need to see combined raw events | Only need aggregated stats |
| Events have start/end pattern | Grouping by simple fields |
| Order of events matters | Order doesn't matter |
| Need duration calculations | Need counts/sums/averages |
| Have session/workflow | Have independent events |
| < 100K events | > 100K events |

**Performance Comparison**:

```spl
# SLOW - Transaction (use for < 100K events)
index=web 
| transaction session_id maxspan=1h
| stats count by session_id

# FAST - Stats (preferred for large datasets)
index=web 
| stats count, dc(user_agent) as browsers, 
         min(_time) as start, max(_time) as end by session_id
| eval duration = end - start
```

**When to Use `stats` Instead**:
```spl
# User login count
| stats count by user  # ✅ Use stats
| transaction user  # ❌ Don't use transaction

# Calculate session duration
| stats min(_time) as start, max(_time) as end by session_id
| eval duration = end - start  # ✅ Use stats

# Count events per user per hour
| bin _time span=1h
| stats count by _time, user  # ✅ Use stats
```

**When Transaction is Necessary**:
```spl
# View the actual event sequence
| transaction user maxspan=30m
| table user, _raw  # ✅ Need full events

# Pattern matching across events
| transaction cart_id startswith="add" endswith="buy"  # ✅ Need patterns

# Events must be in specific order
| transaction request_id | search "start" AND "process" AND "complete"  # ✅ Need order
```

---

## 🏷️ Domain 4: Creating and Managing Fields (10%)

### 4.1 Field Extractor (FX) - Regex Method

**Access**: Settings → Fields → Field Extractions → New Field Extraction

**Process**:
1. Select source/sourcetype
2. Choose extraction method: **Regular Expression**
3. Highlight sample values
4. Review and name fields
5. Save extraction

**Key Concepts**:
- **Named capturing groups**: `(?<fieldname>pattern)`
- **Non-capturing groups**: `(?:pattern)`
- **Anchors**: `^` (start), `$` (end)

**Regex Patterns Examples**:
```regex
# Extract IP address
(?<ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})

# Extract email
(?<email>[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})

# Extract username after "user="
user=(?<username>\w+)

# Extract multiple fields from log
^(?<timestamp>\S+\s+\S+)\s+(?<severity>\w+)\s+(?<message>.+)$

# Extract HTTP method and URI
(?<method>GET|POST|PUT|DELETE)\s+(?<uri>/\S+)\s+HTTP

# Extract key-value pairs
(?<key>\w+)=(?<value>[^,\s]+)
```

**Best Practices**:
- Use **specific patterns** (not `.*` everywhere)
- Test with **multiple event samples**
- Name fields using **CIM field names** when possible
- Consider **performance impact**

### 4.2 Field Extractor (FX) - Delimiter Method

**Use When**: Data has consistent delimiters (CSV, TSV, space-separated)

**Common Delimiters**:
- Comma (`,`)
- Tab (`\t`)
- Pipe (`|`)
- Space (` `)
- Colon (`:`)

**Process**:
1. Select source/sourcetype
2. Choose extraction method: **Delimiters**
3. Select delimiter type
4. Preview field extraction
5. Name fields
6. Save extraction

**Example Scenarios**:
```
# CSV log format
2024-01-15,user123,login,success,10.0.0.1

Delimiter: Comma
Fields: timestamp, username, action, status, ip

# Apache Combined Log (space/quote delimited)
10.0.0.1 - user [15/Jan/2024:10:00:00] "GET /page HTTP/1.1" 200 1234

Delimiter: Space (with special handling for quotes)
Fields: clientip, user, timestamp, method, uri, protocol, status, bytes

# Pipe-delimited
ERROR|2024-01-15|Database|Connection timeout|Retry attempt 3

Delimiter: Pipe
Fields: severity, date, component, message, details
```

**Configuration Files (props.conf)**:
```conf
[my_csv_logs]
DELIMS = ","
FIELDS = "timestamp","user","action","status","ip"

[my_pipe_logs]
DELIMS = "|"
FIELDS = "severity","date","component","message"

[my_space_logs]
DELIMS = " "
FIELDS = "ip","user","timestamp","request","status","bytes"
```

**Limitations**:
- Assumes **consistent field order**
- Doesn't handle **nested structures** well
- May need **post-processing** with eval

---

## 🔄 Domain 5: Creating Field Aliases and Calculated Fields (10%)

### 5.1 Field Aliases

**Purpose**: Create alternative names for existing fields without duplicating data

**When to Use**:
- **Normalize** field names across sources
- **CIM compliance** (map to CIM fields)
- **Backward compatibility** (old → new field names)
- **Simplify** complex field names

**Creation Methods**:

#### Via UI:
```
Settings → Fields → Field Aliases → New Field Alias
```

#### Via props.conf:
```conf
[sourcetype_name]
FIELDALIAS-<alias_name> = <original_field> AS <new_field>

# Examples:
[firewall_logs]
FIELDALIAS-src = source_address AS src
FIELDALIAS-dest = destination_address AS dest
FIELDALIAS-user = username AS user

[web_logs]
FIELDALIAS-client = clientip AS src_ip
FIELDALIAS-status_code = http_status AS status

# Multiple aliases
[access_logs]
FIELDALIAS-addresses = src_addr AS src, dst_addr AS dest
FIELDALIAS-user_info = user_name AS user, user_email AS email
```

**Examples in Search**:
```spl
# Original field
... | stats count by source_address

# After alias (both work)
... | stats count by src
... | stats count by source_address  # Still works!

# CIM compliance example
[cisco_firewall]
FIELDALIAS-cim = src_address AS src, dst_address AS dest, src_port AS src_port, dst_port AS dest_port
```

**Best Practices**:
- ✅ Use for **CIM normalization**
- ✅ Create **at index time** when possible
- ✅ Document aliases in app documentation
- ❌ Don't create circular aliases
- ❌ Don't overuse (performance impact)

### 5.2 Calculated Fields

**Purpose**: Create new fields based on calculations (eval expressions)

**When to Use**:
- Convert units (bytes → MB)
- Calculate percentages
- Create categories/buckets
- Enrich data with logic

**Creation Methods**:

#### Via UI:
```
Settings → Fields → Calculated Fields → New Calculated Field
```

#### Via props.conf:
```conf
[sourcetype_name]
EVAL-<new_field> = <eval_expression>

# Examples:
[web_logs]
EVAL-response_kb = round(bytes/1024, 2)
EVAL-response_mb = round(bytes/1024/1024, 2)

EVAL-is_error = if(status>=400, "true", "false")
EVAL-is_successful = if(status>=200 AND status<300, "yes", "no")

EVAL-response_category = case(
    response_time < 100, "Fast",
    response_time < 500, "Normal",
    response_time < 1000, "Slow",
    1=1, "Very Slow"
)

[firewall_logs]
EVAL-total_bytes = bytes_in + bytes_out
EVAL-bytes_per_second = round(bytes / duration, 2)

[database_logs]
EVAL-query_efficiency = round(rows_returned / query_time, 2)
EVAL-is_long_running = if(query_time > 5, "yes", "no")

[authentication_logs]
EVAL-is_suspicious = if(failed_attempts > 5, "yes", "no")
EVAL-risk_score = case(
    failed_attempts > 10, 100,
    failed_attempts > 5, 75,
    failed_attempts > 3, 50,
    1=1, 0
)
```

**Common Patterns**:

#### Unit Conversions:
```conf
EVAL-size_mb = round(bytes/1024/1024, 2)
EVAL-duration_mins = round(duration/60, 2)
EVAL-latency_ms = latency * 1000
```

#### Categorization:
```conf
EVAL-priority = case(
    severity="critical", 1,
    severity="high", 2,
    severity="medium", 3,
    severity="low", 4,
    1=1, 5
)
```

#### Boolean Flags:
```conf
EVAL-is_internal = if(match(src_ip, "^10\.|^192\.168\.|^172\.(1[6-9]|2[0-9]|3[01])\."), "yes", "no")
EVAL-is_business_hours = if(date_hour >= 9 AND date_hour < 17, "yes", "no")
```

**Field Alias vs Calculated Field**:

| Feature | Field Alias | Calculated Field |
|---------|-------------|------------------|
| Purpose | Rename existing field | Create new field via eval |
| Data duplication | No | No (computed at search-time) |
| Performance | Very light | Light to moderate |
| Use case | Normalization | Enrichment, calculations |
| Depends on | Existing field | Existing fields + logic |

---

## 🏷️ Domain 6: Creating Tags and Event Types (10%)

### 6.1 Tags

**Purpose**: Label field values with descriptive names for categorization

**Characteristics**:
- Apply to **field=value pairs**
- Multiple tags per value
- Searchable with `tag=<name>`
- Hierarchical (use `::` for hierarchy)

**Creation Via UI**:
```
Settings → Tags → New Tag
```

**Creation Via tags.conf**:
```conf
[<field>=<value>]
<tag_name> = enabled

# Examples:
[action=failure]
failed = enabled
security_event = enabled

[status=404]
client_error = enabled
http_error = enabled

[status=500]
server_error = enabled
http_error = enabled
critical = enabled

[eventtype=authentication]
security = enabled
access_control = enabled
```

**Hierarchical Tags**:
```conf
[category=network]
alert = enabled
alert::network = enabled

[category=malware]
alert = enabled
alert::malware = enabled
alert::malware::virus = enabled
```

**Using Tags in Searches**:
```spl
# Search by tag
tag=failed

# Tag with wildcards
tag=alert*
tag=alert::malware*

# Multiple tags (OR)
tag=failed OR tag=error

# Tag combinations
tag=security_event tag=failed
```

**Common Tag Patterns**:
```conf
# HTTP Status tagging
[status=200]
success = enabled
[status=201]
success = enabled
[status=400]
client_error = enabled
[status=401]
authentication_error = enabled
client_error = enabled
[status=403]
authorization_error = enabled
client_error = enabled
[status=404]
not_found = enabled
client_error = enabled
[status=500]
server_error = enabled
critical = enabled

# Action tagging
[action=allow]
permitted = enabled
[action=deny]
blocked = enabled
security_event = enabled
[action=drop]
blocked = enabled
security_event = enabled

# Severity tagging
[priority=1]
critical = enabled
urgent = enabled
[priority=2]
high = enabled
[priority=3]
medium = enabled
```

### 6.2 Event Types

**Purpose**: Categorize events based on search criteria

**Characteristics**:
- Saved searches that categorize events
- Add `eventtype=<name>` field to matching events
- Can have **priority** (higher priority = used first)
- Can have **tags** applied

**Creation Via UI**:
```
Settings → Event Types → New Event Type
```

**Creation Via eventtypes.conf**:
```conf
[eventtype_name]
search = <search_string>
priority = <number>  # 1-10, higher = more priority
tags = tag1 tag2

# Examples:
[failed_login]
search = index=security (action=failure OR result=failed) (login OR authentication)
priority = 5
tags = security authentication failed

[successful_login]
search = index=security action=success (login OR authentication)
priority = 5
tags = security authentication success

[web_errors]
search = index=web status>=400
priority = 4
tags = error web

[malware_detected]
search = index=security signature=* action=detected category=malware
priority = 8
tags = malware threat detected

[port_scan]
search = index=firewall (action=deny OR action=drop) | stats dc(dest_port) as ports by src_ip | where ports > 20
priority = 7
tags = scanning network_threat

[data_exfiltration]
search = index=firewall bytes_out > 100000000 dest_port IN (80, 443, 22, 21)
priority = 9
tags = exfiltration threat
```

**Using Event Types in Searches**:
```spl
# Search by event type
eventtype=failed_login

# Multiple event types (OR)
eventtype=failed_login OR eventtype=malware_detected

# Event types with additional filters
eventtype=web_errors user=admin

# Count by event type
index=security | stats count by eventtype

# Top event types
index=* | top eventtype

# Event types over time
index=* eventtype=* | timechart count by eventtype
```

**Best Practices**:
- ✅ Use **descriptive names**
- ✅ Keep searches **efficient** (index= first)
- ✅ Apply **relevant tags**
- ✅ Set appropriate **priority**
- ✅ Document purpose and use cases
- ❌ Don't overlap with conflicting priorities
- ❌ Avoid **overly complex** searches

### 6.3 Creating Event Types with Tags

**Combined Example**:
```conf
# eventtypes.conf
[critical_security_event]
search = index=security (severity=critical OR priority=high) (action=failure OR action=blocked)
priority = 9
tags = security critical alert

[authentication_failure]
search = index=auth action=failure failed_attempts>3
priority = 8
tags = security authentication failed suspicious

[network_anomaly]
search = index=firewall (bytes > 10000000 OR connections > 1000)
priority = 7
tags = network anomaly

# tags.conf
[eventtype=critical_security_event]
soc_alert = enabled
immediate_action = enabled

[eventtype=authentication_failure]
brute_force = enabled

[eventtype=network_anomaly]
bandwidth_abuse = enabled
```

**Searching with Combined Tags and Event Types**:
```spl
# All critical events
tag=critical

# All security-related event types
eventtype=* tag=security

# Specific combinations
eventtype=authentication_failure tag=brute_force
| stats count by user, src_ip

# Create Notable Events from event types
eventtype=critical_security_event
| eval notable=1
| collect index=notable_events
```

---

## 🔧 Domain 7: Creating and Using Macros (10%)

### 7.1 Describe Macros

**Purpose**: Reusable search snippets for consistency and efficiency

**Characteristics**:
- **Parameterized** or **non-parameterized**
- Called with backticks: `` `macro_name` ``
- Can include **full searches** or **parts of searches**
- Support **arguments**

**Use Cases**:
- Frequently used searches
- Complex SPL patterns
- Index/sourcetype standardization
- Business logic encapsulation

### 7.2 Create and Use a Basic Macro

**Creation Via UI**:
```
Settings → Advanced Search → Search Macros → New Macro
```

**Basic Macro Examples** (macros.conf):
```conf
[my_indexes]
definition = (index=web OR index=app OR index=api)
iseval = 0

[time_range_24h]
definition = earliest=-24h latest=now
iseval = 0

[failed_events]
definition = (action=failure OR result=failed OR status="error")
iseval = 0

[internal_ips]
definition = (src_ip="10.*" OR src_ip="192.168.*" OR src_ip="172.16.*")
iseval = 0

[critical_severity]
definition = (severity=critical OR severity=high OR priority=1)
iseval = 0
```

**Using Basic Macros**:
```spl
# Use macro in search
`my_indexes` `failed_events`
| stats count by user

# Multiple macros
`my_indexes` `time_range_24h` `critical_severity`
| timechart count

# In transforming commands
`my_indexes` 
| where `internal_ips`
| stats count by src_ip
```

### 7.3 Define Arguments and Variables for a Macro

**Syntax for Parameterized Macros**:
```conf
[macro_name(argument_count)]
definition = <SPL with $arg1$, $arg2$, ...>
args = arg1, arg2, ...
iseval = 0
```

**Examples**:
```conf
# Single argument macro
[search_index(1)]
definition = index=$index$ sourcetype=*
args = index
iseval = 0

[filter_by_status(1)]
definition = status=$status$
args = status
iseval = 0

[time_range(1)]
definition = earliest=-$time$ latest=now
args = time
iseval = 0

# Multiple argument macros
[search_by_time_and_index(2)]
definition = index=$idx$ earliest=-$time$ latest=now
args = idx, time
iseval = 0

[filter_range(3)]
definition = $field$ >= $min$ $field$ <= $max$
args = field, min, max
iseval = 0

[ip_in_subnet(2)]
definition = $field$ >= "$start_ip$" $field$ <= "$end_ip$"
args = field, start_ip, end_ip
iseval = 0
```

### 7.4 Add and Use Arguments with a Macro

**Complex Parameterized Macros**:
```conf
# Search with filters
[base_search(2)]
definition = index=$idx$ sourcetype=$st$ earliest=-24h
args = idx, st
iseval = 0

# User activity search
[user_activity(1)]
definition = index=app user=$user$ | stats count, dc(action) as unique_actions, values(action) as actions by _time, user
args = user
iseval = 0

# Threshold detection
[threshold_detection(2)]
definition = | stats count by $field$ | where count > $threshold$
args = field, threshold
iseval = 0

# Calculate statistics
[stats_by_field(2)]
definition = | stats count, avg($metric$) as avg_$metric$, max($metric$) as max_$metric$ by $groupby$
args = metric, groupby
iseval = 0

# Time-based grouping
[timechart_by(2)]
definition = | timechart span=$span$ count by $field$ limit=10
args = span, field
iseval = 0
```

**Using Parameterized Macros**:
```spl
# Single argument
`search_index("security")`

# Multiple arguments
`search_by_time_and_index("web", "24h")`

# With variables
`filter_range("bytes", "1000", "10000")`

# In complex searches
index=web `filter_by_status("200")` 
| `stats_by_field("response_time", "uri")`

# Nested macros
`search_index("firewall")` `filter_range("bytes", "1000", "1000000")`
| `timechart_by("1h", "action")`

# With eval
index=web 
| eval category=case(
    status>=200 AND status<300, "success",
    status>=400 AND status<500, "client_error",
    status>=500, "server_error")
| `threshold_detection("category", "100")`
```

**Eval-based Macros**:
```conf
[is_internal_ip(1)]
definition = if(match($ip$, "^10\.|^192\.168\.|^172\.(1[6-9]|2[0-9]|3[01])\."), "internal", "external")
args = ip
iseval = 1  # Important! iseval=1 for eval expressions

[risk_score(1)]
definition = case($count$ > 100, "critical", $count$ > 50, "high", $count$ > 10, "medium", 1=1, "low")
args = count
iseval = 1

[bytes_to_mb(1)]
definition = round($bytes$/1024/1024, 2)
args = bytes
iseval = 1
```

**Using Eval Macros**:
```spl
# In eval statements
index=firewall
| eval ip_type = `is_internal_ip(src_ip)`
| stats count by ip_type

# Calculate values
index=web
| eval size_mb = `bytes_to_mb(bytes)`
| stats avg(size_mb) by uri

# Risk scoring
index=security action=failure
| stats count by user
| eval risk = `risk_score(count)`
| where risk IN ("critical", "high")
```

**Best Practices**:
- ✅ Use **descriptive names**
- ✅ Document **arguments** clearly
- ✅ Test with **various inputs**
- ✅ Keep macros **simple and focused**
- ✅ Use `iseval=1` for **eval expressions**
- ❌ Don't nest macros too deeply
- ❌ Avoid **overly complex** definitions

---

## 🔗 Domain 8: Creating and Using Workflow Actions (10%)

### 8.1 Workflow Action Types

**Purpose**: Create interactive links in search results to external resources or searches

**Three Types**:
1. **GET**: Open URL with field values
2. **POST**: Submit form data
3. **Search**: Launch new Splunk search

**Access**: Settings → Fields → Workflow Actions → New Workflow Action

### 8.2 Create GET Workflow Action

**Purpose**: Open external URL with parameters from event fields

**Configuration**:
```
Label: Descriptive name shown in UI
Apply only to these fields: (optional) field-specific
Show action in: Both
Link method: Get
URI: URL with field tokens
```

**Examples**:

#### IP Address Lookup
```
Label: Lookup IP in VirusTotal
Apply to: src_ip, dest_ip, ip
URI: https://www.virustotal.com/gui/ip-address/$@field_value$
```

#### Domain Whois
```
Label: Whois Lookup
Apply to: domain
URI: https://whois.domaintools.com/$domain$
```

#### User Details in HR System
```
Label: View User Profile
Apply to: user, username
URI: https://hr.company.com/employee?id=$user$
```

#### Google Search
```
Label: Google Search
Apply to: (all fields)
URI: https://www.google.com/search?q=$@field_value$
```

#### Multiple Parameters
```
Label: Firewall Rule Lookup
Apply to: src_ip, dest_ip
URI: https://firewall.company.com/rules?src=$src_ip$&dest=$dest_ip$&port=$dest_port$
```

**Field Tokens**:
- `$field_name$` - Specific field value
- `$@field_value$` - Value of the field the action is applied to
- `$$` - Literal dollar sign

### 8.3 Create POST Workflow Action

**Purpose**: Submit form data to external system (ticketing, SOAR, etc.)

**Configuration**:
```
Label: Create ServiceNow Ticket
Link method: Post
URI: https://servicenow.company.com/api/incident
Post arguments:
  short_description=$action$ on $host$ by $user$
  urgency=high
  category=security
  source_ip=$src_ip$
```

**Examples**:

#### Create JIRA Ticket
```
Label: Create JIRA Incident
URI: https://jira.company.com/rest/api/2/issue
Post arguments:
  project=SEC
  summary=Security Alert: $signature$
  description=Source: $src_ip$, Destination: $dest_ip$, Time: $_time$
  priority=High
  issuetype=Incident
```

#### Enrich Threat Intel
```
Label: Add to Threat List
URI: https://threatintel.company.com/api/indicators
Post arguments:
  indicator=$src_ip$
  type=ip
  severity=$severity$
  source=splunk
  timestamp=$_time$
```

#### Block IP in Firewall
```
Label: Block IP Address
URI: https://firewall-api.company.com/block
Post arguments:
  ip=$src_ip$
  duration=3600
  reason=Detected by Splunk: $action$
  analyst=$current_user$
```

### 8.4 Create Search Workflow Action

**Purpose**: Launch new Splunk search with context from current event

**Configuration**:
```
Label: Descriptive name
Link method: Search
Search string: SPL with field tokens
```

**Examples**:

#### Related Events by IP
```
Label: Find Related Events by IP
Search:
index=* src_ip=$src_ip$ OR dest_ip=$src_ip$
| stats count by index, sourcetype, action
| sort -count
```

#### User Activity Timeline
```
Label: User Activity Last 24h
Search:
index=* user=$user$ earliest=-24h
| table _time, action, src_ip, dest, status
| sort -_time
```

#### Similar Security Events
```
Label: Similar Threats
Search:
index=security signature="$signature$" earliest=-7d
| stats count, dc(src_ip) as unique_ips, values(action) as actions
| sort -count
```

#### Drilldown to Raw Events
```
Label: View Raw Events
Search:
index=$index$ sourcetype=$sourcetype$ host=$host$ earliest=-5m latest=+5m
| table _time, _raw
```

#### Threat Hunting
```
Label: Hunt This IOC
Search:
index=* ($src_ip$ OR $dest_ip$ OR $file_hash$ OR $domain$) earliest=-30d
| stats count by index, sourcetype, src_ip, dest_ip, action
```

#### Statistical Analysis
```
Label: Statistical Analysis
Search:
index=$index$ sourcetype=$sourcetype$ 
| stats count, avg(bytes) as avg_bytes, max(bytes) as max_bytes by $field_name$
| sort -count
| head 20
```

**Field Tokens in Search Strings**:
```spl
# Use field values
index=web user=$user$

# Use field names
| stats count by $clicked_field$

# Time-based search
earliest=$_time$-5m latest=$_time$+5m

# Multiple fields
src_ip=$src_ip$ dest_ip=$dest_ip$ action=$action$
```

**Best Practices**:
- ✅ Use **descriptive labels**
- ✅ Test with **sample data**
- ✅ Consider **URL encoding** for special characters
- ✅ Use **field-specific** workflow actions when possible
- ✅ Document **external system requirements**
- ❌ Don't expose **sensitive data** in URLs
- ❌ Avoid **complex POST arguments** without testing
- ❌ Don't create **circular searches**

---

## 📊 Domain 9: Creating Data Models (10%)

### 9.1 Relationship Between Data Models and Pivot

**Data Models**:
- Hierarchical representation of data
- Define datasets, fields, and relationships
- Enable **Pivot** interface for non-SPL users
- Accelerate searches via **data model acceleration**

**Pivot**:
- Visual report builder using data models
- Drag-and-drop interface
- Creates charts without writing SPL
- Generates SPL in background

**Relationship**:
```
Data Model (structure) → Pivot (UI) → Reports/Dashboards
```

### 9.2 Data Model Attributes

**Three Object Types**:

#### 1. Event Objects
- Base objects from raw events
- Root of the data model

```
Constraints: index=web sourcetype=access_combined
Fields: clientip, status, method, uri, bytes
```

#### 2. Search Objects
- Results from a search
- Can be root or child

```
Constraints: index=web | stats count by status, uri
Fields: status, uri, count
```

#### 3. Transaction Objects
- Group related events
- Define transaction boundaries

```
Constraints: Transaction by session_id maxspan=30m
Fields: duration, eventcount, session_id
```

**Field Types**:
- **Auto-extracted**: From source data
- **Eval expressions**: Calculated fields
- **Lookups**: Enrichment from lookups
- **Regular expressions**: Pattern extractions

**Attributes**:
- **Display Name**: User-friendly name
- **Field Name**: Actual field name
- **Type**: string, number, boolean, ipv4, timestamp
- **Owner**: Parent object

### 9.3 Creating a Data Model

**Via UI**: Settings → Data Models → New Data Model

**Structure Example**:

```
Data Model: Web_Traffic
├── Root Event: Web_Events
│   ├── Constraints: index=web sourcetype=access_*
│   ├── Fields:
│   │   ├── clientip (Auto-extracted, IPv4)
│   │   ├── status (Auto-extracted, Number)
│   │   ├── method (Auto-extracted, String)
│   │   ├── uri (Auto-extracted, String)
│   │   ├── bytes (Auto-extracted, Number)
│   │   ├── response_time (Auto-extracted, Number)
│   │   └── is_error (Eval, Boolean)
│   │       └── Expression: if(status >= 400, 1, 0)
│   │
│   ├── Child: Successful_Requests
│   │   ├── Constraints: status >= 200 AND status < 300
│   │   └── Additional Fields: success_type
│   │
│   └── Child: Error_Requests
│       ├── Constraints: status >= 400
│       └── Additional Fields: error_category
│           └── Expression: case(
│                   status >= 500, "Server Error",
│                   status >= 400, "Client Error")
```

**Step-by-Step Creation**:

1. **Create Root Object**:
```
Name: Web_Events
Type: Event
Base Search: index=web sourcetype=access_*
```

2. **Add Auto-Extracted Fields**:
```
clientip → Display: Client IP → Type: IPv4
status → Display: HTTP Status → Type: Number
method → Display: HTTP Method → Type: String
uri → Display: Request URI → Type: String
bytes → Display: Response Size → Type: Number
```

3. **Add Calculated Fields**:
```
Field: response_mb
Expression: round(bytes/1024/1024, 2)
Type: Number

Field: is_error
Expression: if(status >= 400, 1, 0)
Type: Boolean

Field: request_type
Expression: case(
    method IN ("GET", "HEAD"), "Read",
    method IN ("POST", "PUT", "PATCH"), "Write",
    method IN ("DELETE"), "Delete",
    1=1, "Other")
Type: String
```

4. **Create Child Objects**:
```
Child: Fast_Requests
Parent: Web_Events
Constraint: response_time < 1000

Child: Slow_Requests
Parent: Web_Events
Constraint: response_time >= 1000
```

**Data Model Acceleration**:
```
Settings → Data Models → [Select Model] → Edit → Acceleration

Enable: Yes
Acceleration Time Range: 7 days
Summary Range: 1 month
```

**Benefits of Acceleration**:
- **10-100x faster** searches on large datasets
- Uses **tsidx** files (like indexes)
- Automatic **summary generation**
- Background **scheduled process**

**Using Data Models in Searches**:

```spl
# Basic datamodel search
| datamodel Web_Traffic Web_Events search

# With filters
| datamodel Web_Traffic Web_Events search 
| search status=200

# Stats with datamodel (faster)
| datamodel Web_Traffic Web_Events search
| stats count by method, status

# tstats (fastest - uses acceleration)
| tstats count from datamodel=Web_Traffic.Web_Events by Web_Events.method, Web_Events.status

# With summariesonly (use only accelerated data)
| tstats summariesonly=true count from datamodel=Web_Traffic.Web_Events 
  where Web_Events.status=200 
  by Web_Events.method
```

**Complete Example - Security Data Model**:

```
Data Model: Security_Events

Root: Authentication
├── Constraints: index=security tag=authentication
├── Fields:
│   ├── user (Auto, String)
│   ├── src (Auto, IPv4)
│   ├── dest (Auto, String)
│   ├── action (Auto, String)
│   └── risk_score (Eval, Number)
│       └── Expression: case(
│               action="failure" AND match(src, "^(?!10\.|192\.168\.)"), 100,
│               action="failure", 50,
│               1=1, 0)
├── Child: Successful_Auth
│   └── Constraints: action=success
└── Child: Failed_Auth
    ├── Constraints: action=failure
    └── Child: External_Failed_Auth
        └── Constraints: NOT match(src, "^10\.|^192\.168\.")

Root: Network_Traffic
├── Constraints: index=firewall OR index=network
└── Fields:
    ├── src_ip (Auto, IPv4)
    ├── dest_ip (Auto, IPv4)
    ├── bytes_in (Auto, Number)
    ├── bytes_out (Auto, Number)
    ├── total_bytes (Eval, Number)
    │   └── Expression: bytes_in + bytes_out
    └── is_large_transfer (Eval, Boolean)
        └── Expression: if(bytes_in + bytes_out > 1000000000, 1, 0)
```

---

## 🌐 Domain 10: Using the Common Information Model (CIM) Add-On (10%)

### 10.1 Describe the Splunk CIM

**Purpose**: Standardize field names across different data sources

**Key Concept**: "Normalize once, use everywhere"

**CIM Benefits**:
- **Consistency** across diverse data sources
- **Interoperability** between apps (ES, ITSI, etc.)
- **Reusability** of searches and dashboards
- **Scalability** as new data sources are added

**CIM Structure**:
```
Data Models (pre-built)
├── Authentication
├── Change
├── Malware
├── Network Traffic
├── Web
├── Email
├── Endpoint
├── Intrusion Detection
├── Updates
└── Vulnerabilities
```

### 10.2 Knowledge Objects Included with CIM Add-On

**Components**:

1. **Data Models** (20+ pre-built)
2. **Tags** for data classification
3. **Event Types** for categorization
4. **Field Aliases** for normalization
5. **Field Extractions** for parsing
6. **Lookups** for enrichment

**Example Data Models**:

#### Authentication Data Model
```
Fields:
- user (username)
- src (source IP/host)
- dest (destination system)
- action (success/failure)
- app (application name)
- signature (authentication method)
```

#### Network_Traffic Data Model
```
Fields:
- src_ip, src_port, src_mac
- dest_ip, dest_port, dest_mac
- bytes_in, bytes_out
- packets_in, packets_out
- protocol, transport
- action (allowed/blocked)
```

#### Web Data Model
```
Fields:
- src (client IP)
- dest (server)
- http_method (GET, POST, etc.)
- uri, uri_path, uri_query
- status (HTTP status code)
- bytes (response size)
- http_user_agent
- http_referrer
```

#### Malware Data Model
```
Fields:
- src (infected host)
- dest (malware C2 server)
- file_name, file_hash
- signature (malware name)
- action (blocked/allowed/detected)
- vendor_product (AV vendor)
```

### 10.3 Use the CIM Add-On to Normalize Data

**Installation**: Splunkbase → Splunk Common Information Model

**Normalization Process**:

#### Step 1: Identify Source Data
```
Your Data:
index=firewall sourcetype=cisco_asa
Fields: source_address, destination_address, source_port, destination_port
```

#### Step 2: Map to CIM Fields
```
CIM Network_Traffic Model requires:
src_ip, dest_ip, src_port, dest_port, action
```

#### Step 3: Create Field Aliases (props.conf)
```conf
[cisco_asa]
# Map to CIM fields
FIELDALIAS-src = source_address AS src_ip
FIELDALIAS-dest = destination_address AS dest_ip
FIELDALIAS-src_port = source_port AS src_port
FIELDALIAS-dest_port = destination_port AS dest_port

# Map action field
EVAL-action = case(
    action_cisco="permit", "allowed",
    action_cisco="deny", "blocked",
    1=1, "unknown"
)

# Tag for CIM
eventtypes = firewall_traffic
```

#### Step 4: Apply CIM Tags (tags.conf)
```conf
[eventtype=firewall_traffic]
network = enabled
communicate = enabled
```

**Real-World Examples**:

#### Example 1: Windows Authentication Logs
```conf
[WinEventLog:Security]
# EventCode 4624 = Successful login
# EventCode 4625 = Failed login

# CIM Authentication fields
FIELDALIAS-user = Account_Name AS user
FIELDALIAS-src = Source_Network_Address AS src
FIELDALIAS-dest = Computer AS dest

EVAL-action = case(
    EventCode=4624, "success",
    EventCode=4625, "failure",
    1=1, "unknown"
)

EVAL-app = "Windows"
EVAL-signature = case(
    EventCode=4624, "Successful Login",
    EventCode=4625, "Failed Login"
)

# Tag as authentication
eventtypes = windows_authentication

# tags.conf
[eventtype=windows_authentication]
authentication = enabled
default = enabled
```

#### Example 2: Apache Web Logs
```conf
[access_combined]
# Fields: clientip, status, method, uri, bytes, useragent, referer

# CIM Web fields
FIELDALIAS-src = clientip AS src
FIELDALIAS-http_method = method AS http_method
FIELDALIAS-uri_path = uri AS uri_path
FIELDALIAS-status = status AS status
FIELDALIAS-bytes = bytes AS bytes
FIELDALIAS-http_user_agent = useragent AS http_user_agent
FIELDALIAS-http_referrer = referer AS http_referrer

EVAL-action = case(
    status>=200 AND status<300, "success",
    status>=400, "failure",
    1=1, "unknown"
)

EVAL-http_method = upper(method)

# Tag as web
eventtypes = apache_web

# tags.conf
[eventtype=apache_web]
web = enabled
```

#### Example 3: Palo Alto Firewall
```conf
[pan:traffic]
# Native fields: src_ip, dst_ip, src_port, dst_port, action, bytes_sent, bytes_received

# CIM Network_Traffic fields
FIELDALIAS-dest_ip = dst_ip AS dest_ip
FIELDALIAS-dest_port = dst_port AS dest_port
FIELDALIAS-bytes_in = bytes_received AS bytes_in
FIELDALIAS-bytes_out = bytes_sent AS bytes_out

EVAL-action = case(
    action="allow", "allowed",
    action="deny", "blocked",
    action="drop", "blocked",
    1=1, "unknown"
)

EVAL-vendor_product = "Palo Alto Firewall"

# Tag
eventtypes = palo_alto_traffic

# tags.conf
[eventtype=palo_alto_traffic]
network = enabled
communicate = enabled
```

**Using CIM-Normalized Data**:

```spl
# Search across ALL authentication sources
| datamodel Authentication search
| stats count by user, src, action
| where action="failure"

# Search multiple firewall vendors
| datamodel Network_Traffic search
| stats sum(bytes_in) as total_in, sum(bytes_out) as total_out by src_ip, dest_ip
| eval total_mb = round((total_in + total_out) / 1024 / 1024, 2)

# Web activity across different web servers
| datamodel Web search
| stats count by http_method, status, uri_path
| where status >= 400

# Accelerated search with tstats
| tstats count from datamodel=Authentication 
  where Authentication.action=failure 
  by Authentication.user, Authentication.src
| where count > 10
```

**CIM Validation**:

```spl
# Check CIM field coverage
| datamodel Authentication search
| stats dc(user) as users, dc(src) as sources, dc(action) as actions

# Find sources NOT using CIM
index=security tag=authentication
| stats count by sourcetype, user, src, action
| where isnull(user) OR isnull(src) OR isnull(action)

# CIM compliance check
| rest /services/data/models
| search title="Authentication"
| table title, acceleration, acceleration.earliest_time
```

**Best Practices**:
- ✅ Use **CIM field names** consistently
- ✅ Map **all required fields**
- ✅ Apply **appropriate tags**
- ✅ Test with **accelerated searches**
- ✅ Document **field mappings**
- ❌ Don't create **conflicting field names**
- ❌ Don't skip **required CIM fields**

---

## 🎯 Exam Tips & Common Pitfalls

### ❌ Common Mistakes to Avoid

1. **chart vs timechart confusion**
   ```spl
   # ❌ WRONG
   | timechart count BY _time  # redundant
   
   # ✅ CORRECT
   | timechart count  # _time is automatic
   ```

2. **search vs where**
   ```spl
   # ❌ WRONG
   | where status=200  # Missing quotes
   
   # ✅ CORRECT
   | where status="200"
   | search status=200  # No quotes needed
   ```

3. **Transaction overuse**
   ```spl
   # ❌ SLOW
   | transaction user | stats count by user
   
   # ✅ FAST
   | stats count by user
   ```

4. **Macro syntax**
   ```spl
   # ❌ WRONG
   my_macro  # Missing backticks
   
   # ✅ CORRECT
   `my_macro`
   ```

5. **Field extraction regex**
   ```regex
   # ❌ WRONG (greedy)
   user=(.*)
   
   # ✅ CORRECT (non-greedy)
   user=(?<user>[^\s,]+)
   ```

### 📝 Key Concepts to Remember

1. **Order matters**: `search index=web | where status="200"` faster than `where status="200" | search index=web`
2. **Stats vs Transaction**: Use stats for aggregation, transaction for viewing related events
3. **Eval vs Calculated Fields**: Eval at search-time, calculated fields at search-time but pre-defined
4. **Tags vs Event Types**: Tags label field values, event types categorize entire events
5. **Data Models**: Enable Pivot, require CIM normalization for best results

### 🎓 Study Strategy

1. **Practice SPL daily** (1-2 hours)
2. **Build data models** from scratch
3. **Create workflow actions** for common tasks
4. **Master regex** for field extraction
5. **Understand CIM** deeply
6. **Use Splunk docs** during exam (allowed!)

---

## 📚 Acronyms & Glossary

| Acronym | Full Form | Meaning |
|---------|-----------|---------|
| **SPL** | Search Processing Language | Splunk's query language |
| **CIM** | Common Information Model | Standardized data model |
| **FX** | Field Extractor | UI tool for field creation |
| **UF** | Universal Forwarder | Lightweight log forwarder |
| **HF** | Heavy Forwarder | Forwarder with parsing |
| **SH** | Search Head | Search interface component |
| **IDX** | Indexer | Data storage component |
| **KO** | Knowledge Object | Saved searches, dashboards, etc. |
| **ES** | Enterprise Security | Splunk's SIEM app |
| **ITSI** | IT Service Intelligence | Monitoring app |
| **KV Store** | Key-Value Store | NoSQL database in Splunk |

---

## 🔗 Additional Resources

- **Splunk Docs**: https://docs.splunk.com
- **Splunk Answers**: https://community.splunk.com
- **Free Training**: https://education.splunk.com
- **Boss of the SOC**: Practice datasets
- **Splunk Blogs**: https://www.splunk.com/en_us/blog
- **Regex Tester**: https://regex101.com

---

**Good luck with your SPLK-1002 exam! 🚀**

*Last Updated: January 2025*
