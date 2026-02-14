# 🌍 CDN Cache (Edge Cache) 

## 📌 Overview

CDN cache (also called **edge cache**) stores copies of website content on geographically distributed servers so users receive data from a nearby location instead of the origin server.

If someone wakes you up and asks:

> **What is CDN cache?**

You answer:

> CDN cache (edge cache) stores copies of website content on globally distributed edge servers so users receive content from a nearby location instead of the origin server, reducing latency and improving performance.

---

## 📍 Where It Lives

CDN cache lives on **edge servers** distributed globally.

These are servers placed in multiple countries and cities close to users.

---

## 🌎 What Is an Edge Server?

An **edge server** is a CDN server located geographically close to users.

Instead of:

```
User → Origin Server (possibly far away)
```

It becomes:

```
User → Nearby Edge Server
```

This reduces physical distance, which reduces latency.

---

## 📦 What CDN Cache Stores

Mostly **static assets**, such as:

* 🖼 Images
* 🎥 Videos
* 🎨 CSS files
* ⚙️ JavaScript files
* 📄 HTML (sometimes)
* 📂 Downloadable files (PDF, ZIP)

Some CDNs can also cache:

* API responses
* Dynamic content (when configured properly)

---

## 🎯 Why CDN Cache Exists

1. ⚡ Reduce latency (distance = delay)
2. 🌍 Efficient global delivery
3. 📉 Reduce origin server load
4. 🛡 Improve availability during traffic spikes
5. 🔒 Enhance security (DDoS protection, WAF)

---

## 🔄 How It Works (Step-by-Step)

### 🥇 First Request — Cache Miss

1. User requests a website.
2. DNS routes request to nearest CDN edge.
3. Edge server does not have file.
4. Edge fetches file from origin server.
5. Edge stores (caches) the file.
6. Edge sends file to user.

This is called:

> **Cache Miss**

---

### 🥈 Subsequent Request — Cache Hit

1. Another user requests the same file.
2. Edge already has it cached.
3. File served instantly from edge.

This is called:

> **Cache Hit**

---

## 📊 Example Scenario

Origin server location: New York

User 1: India
User 2: United States

Without CDN:

* Indian user → High latency
* US user → Low latency

With CDN:

* Indian user → Served from Mumbai edge
* US user → Served from Chicago edge

Both users experience fast load times 🌍

---

## 🧠 Key Technical Concepts

### 1️⃣ Origin Server

The main server where the website is hosted.

Architecture:

```
User ↔ CDN ↔ Origin
```

CDN acts as a middle layer.

---

### 2️⃣ TTL (Time To Live)

TTL defines how long CDN stores a file.

Example:

```
Cache-Control: max-age=3600
```

Meaning:

* File cached for 1 hour
* After expiry → CDN revalidates with origin

---

### 3️⃣ Cache Hit vs Cache Miss

| Term       | Meaning                         |
| ---------- | ------------------------------- |
| Cache Hit  | File served from CDN edge       |
| Cache Miss | File fetched from origin server |

Exam favorite topic.

---

### 4️⃣ 304 Not Modified

If cached file expires:

Edge asks origin:

> Has this file changed?

If not:

```
304 Not Modified
```

Edge keeps existing copy.

---

### 5️⃣ Cache Invalidation / Purge

If a developer updates content:

CDN may still serve old version.

Solutions:

* Manual purge
* Versioned URLs
* Shorter TTL

---

## ⚠️ Important Edge Cases

### ❗ Dynamic Content

By default, CDNs cache static content.

Dynamic content examples:

* User dashboards
* Login pages
* Shopping carts

Usually NOT cached unless configured carefully.

---

### ❗ Personalized Content Risk

If CDN caches user-specific data accidentally:

User A might see User B’s data.

Very dangerous.

Solution:

```
Cache-Control: private
```

---

### ❗ Stale Content

If TTL is long:

Users may see outdated content.

Fix:

* Purge cache
* Reduce TTL

---

### ❗ CDN Failure

If CDN fails:

Traffic routes to origin server.

Risk:

* Origin overload

---

### ❗ Geographic Routing

CDNs use advanced routing methods such as:

* GeoDNS
* Anycast routing

To direct users to the nearest edge location.

---

## 🆚 Browser Cache vs CDN Cache

| Browser Cache              | CDN Cache                  |
| -------------------------- | -------------------------- |
| Stored on user's device    | Stored on CDN edge servers |
| Private per user           | Shared across users        |
| Reduces repeated downloads | Reduces geographic latency |
| Controlled by browser      | Controlled by CDN + server |

See also: **Browser Cache (Client-Side)** for the client-side cache.

Important difference:

* Browser cache → client-side
* CDN cache → network-level distributed storage

---

## 🧪 Common Interview / Exam Questions

**Q1:** Does CDN replace browser cache?
→ No. They work together.

**Q2:** Is CDN cache shared?
→ Yes, across users in that region.

**Q3:** Can CDN cache dynamic content?
→ Yes, with configuration.

**Q4:** What happens during cache miss?
→ Edge fetches from origin.

**Q5:** What is TTL?
→ Duration content remains cached before revalidation.

---

## 🔒 Security Benefits

CDNs provide:

* DDoS mitigation
* Rate limiting
* SSL termination
* Web Application Firewall (WAF)

Some CDNs (like Cloudflare) function as reverse proxies.

---

## 🏗 CDN as Reverse Proxy

Flow becomes:

```
User → CDN → Origin
```

Users never directly communicate with the origin server.

Benefits:

* Origin IP hidden
* Improved security
* Traffic filtering

---

## 📈 Performance Impact

### Without CDN

* All global traffic hits origin
* High latency for distant users
* Increased server load

### With CDN

* Traffic distributed globally
* Lower latency
* Higher scalability
* Reduced infrastructure cost

---

## ❌ Common Mistakes

* Thinking CDN replaces hosting
* Thinking CDN stores databases
* Thinking CDN only improves speed (it also improves reliability & security)
* Ignoring TTL & invalidation problems

---

## 🏁 One-Line Exam Definition

> CDN cache (edge cache) stores copies of website content on globally distributed edge servers so users receive content from a nearby location instead of the origin server, reducing latency and improving performance.

---

## 🧠 Ultra Short Version

* Lives on global edge servers
* Stores mostly static content
* Reduces distance & latency
* Works with origin server
* Uses TTL
* Cache Hit vs Cache Miss
* Shared across users
