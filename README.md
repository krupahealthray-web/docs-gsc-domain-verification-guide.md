# How to Verify Domain Ownership in Google Search Console via DNS

## Overview
Domain verification in Google Search Console (GSC) proves ownership of a root domain and all its subdomains, unlocking access to indexing reports, search performance data, and crawl error diagnostics. This guide covers verifying a domain using a DNS TXT record.

## Prerequisites
* A verified Google account with access to **Google Search Console**.
* Administrative access to your domain registrar or DNS provider (e.g., GoDaddy, Cloudflare, Namecheap).

## Step-by-Step Instructions

### 1. Generate Your DNS TXT Record in GSC
1. Open [Google Search Console](https://google.com) and select **Add property** from the top-left property dropdown.
2. Choose the **Domain** property type (not URL prefix).
3. Enter your root domain without `http://` or `www` (e.g., `example.com`) and click **Continue**.
4. Copy the generated **TXT record** string (it starts with `google-site-verification=`).

### 2. Add the TXT Record to Your DNS Provider
1. Log in to your domain registrar and navigate to your domain's **DNS Management** settings.
2. Select **Add Record** and configure the following fields:
   * **Type:** `TXT`
   * **Host / Name:** `@` (or leave blank, depending on your registrar)
   * **Value / Target:** Paste your `google-site-verification=...` string
   * **TTL:** Default (or `3600` seconds)
3. Click **Save**.

### 3. Complete Verification
1. Return to **Google Search Console** and click **Verify**.
2. Once verified, click **Go to Property** to view your dashboard.

## Troubleshooting Common Errors

| Error Message | Cause | Resolution |
| :--- | :--- | :--- |
| **Verification failed (Record not found)** | DNS changes have not propagated yet. | Wait 15–60 minutes and click **Verify** again. |
| **Invalid TXT record format** | Extra spaces or missing characters were copied. | Re-copy the exact string from GSC without trailing spaces and update the DNS record. |
