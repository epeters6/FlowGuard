# Privacy Policy for FlowGuard

**Effective Date:** June 8, 2026

FlowGuard is committed to protecting your privacy. This Privacy Policy explains how we collect, use, and safeguard your information when you use the FlowGuard Chrome Extension.

Because FlowGuard is designed as a privacy-first focus tool, our core philosophy is simple: **Your data belongs to you, and it stays on your device.**

---

## 1. Information We Collect (and Where It Stays)

### A. Local Storage (Free & Pro Users)
FlowGuard tracks the root domains of the websites you visit (e.g., `youtube.com` or `reddit.com`) to measure your active focus and distraction time. 
* **Crucially:** We NEVER track or store full URLs, search queries, page titles, or the specific content you are viewing. 
* All of this tracking data, along with your blocklist and settings, is stored **locally on your device** using Chrome’s `chrome.storage.local` API. It is not transmitted to any external database or server by default.

### B. Pro Features (AI Digest)
If you subscribe to FlowGuard Pro and manually request or trigger an AI Monday Digest, the extension will compile an anonymised summary of your week.
* **What is sent:** Only an aggregated list of root domains and total minutes spent (e.g., `{"reddit.com": 120, "github.com": 300}`). 
* **How it is processed:** This payload is sent securely to our serverless Cloudflare Worker, which instantly proxies the request to our AI provider (Anthropic) in-memory.
* **What is NOT sent:** We never send personal identifiers, IP addresses, full URLs, or account information. 
* Our backend **does not log or store** your time logs. Data exists only in-memory for the seconds it takes to generate your digest, and is immediately discarded.

### C. Payment Information (Pro Users)
Payments for FlowGuard Pro are handled securely by [ExtensionPay](https://extensionpay.com/) and Stripe. We do not collect, process, or store your credit card numbers or financial data. ExtensionPay manages your subscription status securely.

---

## 2. How We Use Your Information

The purely local data stored on your device is used exclusively to:
* Provide the core functionality of the extension (pausing distraction sites).
* Generate your local Reports dashboard, streaks, and badges.

The anonymised aggregate data sent (only if you are a Pro user utilizing the Digest feature) is used exclusively to:
* Generate your personalised AI focus coaching summary.

**We do not:**
* Sell, rent, or lease your data to third parties.
* Use your data for targeted advertising.
* Transfer your data for creditworthiness or lending purposes.

---

## 3. Third-Party Services

We utilize the following third-party services to power specific features:
* **ExtensionPay / Stripe:** For securely processing Pro upgrades.
* **Cloudflare Workers:** As a secure, serverless, logging-free proxy for AI features.
* **Anthropic:** To generate the Pro AI Digest (strictly from anonymised domain summaries).

These services have their own strict privacy policies and data protection standards.

---

## 4. Your Control and Agency

You have total control over your data:
* You can view, modify, or delete your custom blocklists at any time via the extension's Options page.
* Because all time-tracking data is stored locally, uninstalling the FlowGuard extension from your browser will permanently delete your focus logs and tracking history from your device.

---

## 5. Contact Us

If you have any questions, concerns, or feedback regarding this Privacy Policy or FlowGuard's data practices, please reach out to us by opening an issue on our GitHub repository. 
