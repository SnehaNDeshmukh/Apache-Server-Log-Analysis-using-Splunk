# Apache Server Log Analysis using Splunk

<img width="1679" height="393" alt="image" src="https://github.com/user-attachments/assets/7fe30694-4cbb-47a6-9178-036f5ba81de8" />

A hands-on cybersecurity project focused on **ingesting, parsing, and analyzing Apache access logs in Splunk** to detect common web attacks such as **Brute Force**, **SQL Injection (SQLi)**, **Local File Inclusion (LFI)**, **Directory Traversal**, **Cross-Site Scripting (XSS)**, and **Reconnaissance / Admin Path Scanning**.

---

## 📌 Project Overview

This project demonstrates how to use **Splunk Enterprise** as a **SIEM / log analysis platform** to monitor web server activity and identify suspicious behavior from Apache access logs.

The lab uses a **JSON-formatted Apache access log dataset** and applies **SPL (Search Processing Language)** queries to extract meaningful detections from raw web traffic.

---

## 🎯 Objectives

* Ingest Apache access logs into Splunk
* Configure JSON parsing for automatic field extraction
* Build SPL queries to detect web-based attacks
* Separate legitimate traffic from malicious requests
* Practice SIEM-based threat hunting and security monitoring

---

## 🛠️ Tech Stack

* **SIEM Platform:** Splunk Enterprise
* **Log Source:** Apache Access Logs
* **Log Format:** JSON / JSONL
* **Query Language:** SPL (Search Processing Language)
* **Use Case:** Web Attack Detection / Threat Hunting / SOC Analysis

---

## 📂 Dataset Used

* **File Name:** `apache_mixed_access_full.jsonl`
* **Source Type:** `_json`
* **Index Used:** `apache_access`

> Note: A dedicated index was created to keep Apache web log data separated from other logs for cleaner analysis.

---

## 🚀 Project Workflow

### 1. Add Data in Splunk

* Open **Splunk Web**
* Navigate to **Settings → Add Data**
* Choose **Upload**
* Select the file: `apache_mixed_access_full.jsonl`

### 2. Configure Source Type

* Set **Source Type = `_json`**
* This allows Splunk to automatically extract fields from JSON logs

### 3. Create / Select Index

* Create a dedicated index: **`apache_access`**
* This helps keep project logs organized

### 4. Verify Data Ingestion

Use the following query to confirm logs are indexed correctly:

```spl
index=apache_access | head 5
```

---

## 🔎 Key Fields Extracted

Since the dataset uses `_json`, Splunk automatically extracts important fields such as:

* `ip`
* `timestamp`
* `method`
* `uri`
* `status`
* `user_agent`
* `referrer`
* `bytes`
* `protocol`

These fields are essential for writing efficient detection queries.

---

## 🛡️ Detection Use Cases & SPL Queries

### 1) Brute Force Login Attempts

Repeated failed login attempts against authentication endpoints can indicate password guessing or credential stuffing.

```spl
index=apache_access (uri="/login.php" OR uri="/wp-login.php" OR uri="*/login.php" OR uri="*/wp-login.php") (status=401 OR status=403)
| stats count AS attempts by ip, uri, user_agent
| sort -attempts
```

**Detects:**

* Multiple failed login attempts
* Repeated requests from same IP
* Suspicious tools like `curl`, `python-requests`, or scanners

---

### 2) SQL Injection (SQLi) Attempts

Attackers may inject SQL payloads into request parameters to bypass authentication or retrieve database data.

```spl
index=apache_access (uri="*' OR '1'='1*" OR uri="*UNION SELECT*")
| stats count by ip, uri, user_agent
```

**Detects:**

* Authentication bypass attempts
* Database extraction payloads
* Malicious query string manipulation

---

### 3) Local File Inclusion (LFI) / Directory Traversal

Attackers may try to access sensitive system files or climb directories using traversal sequences.

```spl
index=apache_access (uri="*/etc/passwd*" OR uri="*../*")
| stats count by ip, uri
```

**Detects:**

* Attempts to access `/etc/passwd`
* Directory traversal patterns (`../`)
* File exposure probing

---

### 4) Cross-Site Scripting (XSS) Attempts

XSS payloads are often injected via URL parameters using raw or URL-encoded script tags.

```spl
index=apache_access (uri="*<script>*" OR uri="*%3Cscript%3E*")
| stats count by ip, uri, user_agent
```

**Detects:**

* Raw `<script>` payloads
* URL-encoded XSS payloads
* Suspicious JavaScript injection attempts

---

### 5) Reconnaissance & Admin Path Scanning

Attackers often scan for exposed admin panels or hidden paths before attempting exploitation.

```spl
index=apache_access (uri="/admin" OR uri="/phpmyadmin" OR uri="/wp-admin")
| stats count by ip, uri, status
```

**Detects:**

* Scanning for admin interfaces
* Recon against sensitive endpoints
* Response codes to understand access success/failure

---

## 🧠 Legitimate vs Malicious Traffic

### Legitimate Traffic Indicators

* Standard browser user agents (Chrome, Firefox, Edge)
* Search engine crawlers (Googlebot, Bingbot)
* Expected navigation behavior
* Normal status codes and page flow

### Malicious Traffic Indicators

* Repeated failed logins
* SQL payloads in URLs
* Directory traversal attempts
* XSS payloads in request parameters
* Recon against admin paths
* Suspicious user agents such as:

  * `curl`
  * `python-requests`
  * `sqlmap`
  * Custom scanners / bots

---

## 📊 Project Results

Using Splunk SPL queries, the project successfully identified:

* **Brute Force Login Attempts**
* **SQL Injection Attempts**
* **Local File Inclusion / Directory Traversal Attempts**
* **Cross-Site Scripting (XSS) Attempts**
* **Reconnaissance & Admin Path Scanning**

This demonstrates how **web server logs can be transformed into actionable security detections** inside a SIEM platform.

---

## 💡 Key Learning Outcomes

* Hands-on experience with **Splunk data ingestion**
* Understanding of **JSON source type parsing**
* Practical use of **SPL for security detections**
* Exposure to **SOC workflows** and **SIEM-based threat hunting**
* Improved knowledge of **web application attack patterns**

---

## 🔮 Future Enhancements

* Build Splunk dashboards for each attack category
* Create real-time alerts for brute force or repeated scans
* Add correlation rules for multi-stage attack detection
* Track top attacker IPs over time using `timechart`
* Integrate with additional web logs / WAF logs for richer analysis

---

## 🎓 Use Cases

This project is ideal for:

* Cybersecurity students
* SOC Analyst beginners
* Blue Team practice labs
* SIEM learning projects
* Threat hunting portfolio projects
* Web security log analysis demonstrations

---

## 🤝 Connect With Me

If you found this project helpful, feel free to connect and collaborate on:

* Cybersecurity Projects
* Splunk / SIEM Labs
* Threat Hunting
* SOC Analysis
* AI + Cybersecurity

---

## ⭐ Support

If you like this project:

* Give it a **Star ⭐** on GitHub
* Fork it for your own learning
* Share feedback or improvements

---

## 📜 License

This project is for **educational and learning purposes**.

You can customize this project for:

* Academic submissions
* Cybersecurity portfolio projects
* Practice labs and demos

