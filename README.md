# How To Secure A WordPress Site

An evolving how‑to guide for hardening a WordPress site, from server to application layers.


## Table of Contents

- [Introduction](#introduction)
  - [Guide Objective](#guide-objective)
  - [Why Secure Your WordPress Site](#why-secure-your-wordpress-site)
  - [Why This Guide](#why-this-guide)
- [Guide Overview](#guide-overview)
  - [About This Guide](#about-this-guide)
  - [My Use‑Case](#my-use-case)
  - [Contributing](#contributing)
- [Before You Start](#before-you-start)
  - [Identify Your Threat Model](#identify-your-threat-model)
  - [Security Architecture Overview](#security-architecture-overview)
- [The Basics: Core WordPress Hardening](#the-basics-core-wordpress-hardening)
  - [Keep Everything Updated](#keep-everything-updated)
  - [Remove Unused Plugins and Themes](#remove-unused-plugins-and-themes)
  - [Disable File Editor](#disable-file-editor)
  - [Hide WordPress Version](#hide-wordpress-version)
  - [Disable XML‑RPC](#disable-xmlrpc)
  - [Change Database Prefix](#change-database-prefix)
- [User & Login Security](#user--login-security)
  - [Strong Passwords](#strong-passwords)
  - [Two‑Factor Authentication (2FA)](#twofactor-authentication-2fa)
  - [Change Default Admin Username](#change-default-admin-username)
  - [Limit Login Attempts](#limit-login-attempts)
  - [Change Login URL](#change-login-url)
  - [Principle of Least Privilege](#principle-of-least-privilege)
- [Server & File Permissions](#server--file-permissions)
  - [File and Directory Permissions](#file-and-directory-permissions)
  - [Secure wp‑config.php](#secure-wp-configphp)
  - [Block PHP Execution in Uploads](#block-php-execution-in-uploads)
  - [Protect Sensitive Files](#protect-sensitive-files)
  - [Disable Directory Listing](#disable-directory-listing)
- [Network & Firewall](#network--firewall)
  - [Cloudflare WAF & Proxy](#cloudflare-waf--proxy)
  - [Server Firewall with UFW](#server-firewall-with-ufw)
  - [Nginx Rate Limiting](#nginx-rate-limiting)
  - [Security Headers](#security-headers)
- [Auditing & Monitoring](#auditing--monitoring)
  - [Wordfence Security Plugin](#wordfence-security-plugin)
  - [Activity Logging](#activity-logging)
  - [Google Search Console](#google-search-console)
- [SSL & Encryption](#ssl--encryption)
  - [Force HTTPS](#force-https)
  - [HSTS](#hsts)
- [Backup & Recovery](#backup--recovery)
  - [The 3‑2‑1 Backup Strategy](#the-321-backup-strategy)
  - [Backup Plugins](#backup-plugins)
- [The Danger Zone](#the-danger-zone)
  - [Modify Database Prefix After Installation](#modify-database-prefix-after-installation)
- [Checklist](#checklist)
- [Left Over](#left-over)
  - [Contacting Me](#contacting-me)
  - [Helpful Links](#helpful-links)
  - [License and Copyright](#license-and-copyright)

---

## Introduction

### Guide Objective

The purpose of this guide is to teach you how to systematically harden a WordPress site.

WordPress security spans many layers – server configuration, WordPress core settings, plugins and themes, user permissions, the database, backups, and monitoring. Installing a single security plugin is far from enough. This guide covers each layer to help you build a true defence‑in‑depth.

### Why Secure Your WordPress Site

WordPress powers **over 43%** of all websites on the internet. Because of that, it is the prime target for hackers. According to Sucuri’s 2025 security report, **WordPress sites account for 94% of all hacked websites**.

However, the problem is rarely WordPress itself – most site owners simply overlook basic security configurations. The majority of attacks are not targeted at you personally; they are automated scripts scanning the internet for “low‑hanging fruit” – default configurations, outdated plugins, or weak passwords.

**A real‑world example**: a business site owner used the weak password `kevin2024`. A hacker’s script cracked it in **17 minutes**, installed a malicious plugin, defaced every product page with gambling ads, and Google’s indexed pages dropped from over 2,000 to less than 50.

Hardening your site makes it an **unattractive target**.

### Why This Guide

There are countless articles about WordPress security online, but the information is scattered across different sources, each with varying depth and coverage. This guide aims to be:

- **Systematic** – from server to application, step by step.
- **Actionable** – with copy‑paste commands and code snippets.
- **Prioritised** – you know what matters most and what to do first.
- **Evolving** – like the Linux server guide, it will be updated over time.

([Table of Contents](#table-of-contents))

---

## Guide Overview

### About This Guide

This guide…

- …**is** a work in progress.
- …**focuses** on production WordPress sites, including business, e‑commerce (WooCommerce), multi‑language toolsites, etc.
- …**does not** teach you WordPress basics – we assume you already have a running WordPress site.
- …**provides** ready‑to‑use commands and code snippets.
- …**is organised by priority** – you can start with the highest‑impact items and work downwards.

### My Use‑Case

To give context, a typical setup for which this guide is written:

- A WordPress + WooCommerce site
- Possibly a Next.js toolsite as a sub‑application
- Running on a Linux VPS (Ubuntu / Debian)
- Using Nginx as the web server
- Protected by Cloudflare (CDN + WAF)
- Multi‑language support

### Contributing

You can contribute by forking the repository, submitting a pull request, or opening a [new issue](https://github.com/your-repo/issues/new) on GitHub.

([Table of Contents](#table-of-contents))

---

## Before You Start

### Identify Your Threat Model

Before you start hardening, think about your threat model:

- What type of site is it? (blog, e‑commerce, business, toolsite?)
- What are your risks? (hacking, data breach, SEO poisoning, DDoS?)
- How much convenience are you willing to trade for security?
- Do you have recovery mechanisms? (backups, secondary admin accounts?)

For **WooCommerce** and **toolsites**, the risk is not just “being hacked” – it is also **hidden link injection that triggers Google penalties**. This requires special attention.

### Security Architecture Overview

A recommended layered security architecture:

```
                 Internet
                    |
              Cloudflare CDN
          (Proxy + WAF + Rate Limit)
                    |
                Nginx
          (Rate Limit + Security Headers)
                    |
        ---------------------
        |                   |
   WordPress            Next.js Tools
        |
    PHP‑FPM
        |
     MySQL
```

Goals:

- Attackers cannot discover your real server IP.
- Even if WordPress is compromised, the server itself is not taken over.
- Even if a plugin has a vulnerability, the impact is limited.
- Data can be restored quickly.

([Table of Contents](#table-of-contents))

---

## The Basics: Core WordPress Hardening

### Keep Everything Updated

> **This is the single most important rule.** According to the WPScan vulnerability database, **95% of WordPress vulnerabilities come from plugins and themes**.

**What to do:**

1. **Enable automatic core updates** – add to `wp-config.php`:
   ```php
   define('WP_AUTO_UPDATE_CORE', true);
   ```

2. **Manually check regularly** – log into the dashboard and look for update notifications.

3. **Enable auto‑updates for trustworthy plugins** – on the plugin list page, enable “Enable auto‑updates” for plugins you trust.

**Core principle**: an unpatched known vulnerability is an open door.

([Table of Contents](#table-of-contents))

### Remove Unused Plugins and Themes

> **Deactivating is not deleting.** Deactivated plugins and themes still contain code that can be exploited.

**What to do:**

- Audit all installed plugins and themes periodically.
- Delete every plugin and theme that is not actively used (not just deactivate).
- Remove unused default themes (e.g., Twenty Twenty‑Four).

([Table of Contents](#table-of-contents))

### Disable File Editor

The built‑in file editor under “Appearance → Theme File Editor” and “Plugins → Plugin File Editor” is a double‑edged sword – if an attacker gains admin access, they can directly modify PHP source code.

**What to do:**

Add this to `wp-config.php`:

```php
define('DISALLOW_FILE_EDIT', true);
```

> **Note:** Setting `DISALLOW_FILE_MODS` to `false` still allows installation of plugins/themes from the dashboard.

([Table of Contents](#table-of-contents))

### Hide WordPress Version

The WordPress version number is printed in the source code, effectively telling attackers “which version I run and which known vulnerabilities I have”.

**What to do:**

Add this to your theme’s `functions.php`:

```php
remove_action('wp_head', 'wp_generator');

function remove_wp_version_strings($src) {
    if (strpos($src, '?ver=')) {
        $src = remove_query_arg('ver', $src);
    }
    return $src;
}
add_filter('style_loader_src', 'remove_wp_version_strings', 9999);
add_filter('script_loader_src', 'remove_wp_version_strings', 9999);
```

([Table of Contents](#table-of-contents))

### Disable XML‑RPC

XML‑RPC is heavily abused for brute‑force attacks and DDoS amplification. If you do not use the WordPress mobile app or Jetpack, disable it entirely.

**What to do:**

In `functions.php`:

```php
add_filter('xmlrpc_enabled', '__return_false');
remove_action('wp_head', 'rsd_link');
remove_action('wp_head', 'wlwmanifest_link');
```

Or, on the server side with Nginx:

```nginx
location = /xmlrpc.php {
    deny all;
}
```

([Table of Contents](#table-of-contents))

### Change Database Prefix

WordPress defaults to `wp_` as the table prefix, which means SQL injection attacks can easily guess your table names.

**What to do:**

- **During installation** – set a custom prefix in `wp-config.php`:
  ```php
  $table_prefix = 'mysec_';
  ```

- **For existing sites** – use a plugin like **Brozzme DB Prefix** or **iThemes Security** to change it.

> ⚠️ **Warning**: Changing the prefix on a live site carries risk. **Back up your database first**.

([Table of Contents](#table-of-contents))

---

## User & Login Security

### Strong Passwords

This is the most basic yet most effective defence. A strong WordPress admin password should be:

- At least **16 characters** (not 8).
- Includes uppercase, lowercase, digits, and special symbols.
- Completely random, with no personal information.

**Comparison**:

- `kevin2024` → crack time: **17 minutes**
- `kP9#mZ2$vL4@wN8&qR5!` → crack time: **2 million years**

**Recommendation**: use a password manager (1Password, Bitwarden) to generate and store passwords.

([Table of Contents](#table-of-contents))

### Two‑Factor Authentication (2FA)

Even if a password leaks, 2FA is your last line of defence. With 2FA enabled, login requires not only the password but also a 6‑digit code from your phone.

**What to do:**

1. Install **Wordfence Login Security** (free) or **WP 2FA**.
2. Go to the plugin settings, enable “Two‑Factor Authentication”.
3. Scan the QR code with Google Authenticator or Authy.
4. Every login thereafter will ask for the 6‑digit code.

**Recommendation**: enforce 2FA for **Editor** and **Administrator** roles.

([Table of Contents](#table-of-contents))

### Change Default Admin Username

Never use `admin`, `administrator`, `test`, or `root` as a username. These are the first targets of attack scripts.

**What to do:**

- If you already have `admin`, create a new administrator account and then delete the old `admin` account (make sure to reassign its content).
- Ensure the **display name** differs from the **login username** to prevent username enumeration.

([Table of Contents](#table-of-contents))

### Limit Login Attempts

Brute‑force attacks work by trying thousands of password combinations until one works. Without limiting attempts, success is only a matter of time.

**Recommended plugins**:

- **Limit Login Attempts Reloaded** – lightweight, free, set “3 failed attempts → lockout 30 minutes”.
- **Wordfence** – includes a firewall + login restrictions.

**Nginx‑level limiting**:

```nginx
location /wp-login.php {
    limit_req zone=login burst=3 nodelay;
    limit_req_status 429;
}
```

([Table of Contents](#table-of-contents))

### Change Login URL

The default login URLs `/wp-admin` and `/wp-login.php` are scanned globally. Changing them drastically reduces brute‑force attempts.

**Recommended plugins**:

- **WPS Hide Login** – lightweight, does one thing well.
- **Solid Security** (formerly iThemes Security) – more comprehensive.

**Example**: change to `/my-secret-entry-x8d92`.

([Table of Contents](#table-of-contents))

### Principle of Least Privilege

Do not give users more permissions than they need.

| Role | Use Case |
|------|----------|
| Administrator | Site owner only |
| Editor | Content managers |
| Author | Contributors |
| Contributor | Limited submissions |
| Subscriber | Read‑only |

**Audit monthly**: review the user list and remove unused accounts.

([Table of Contents](#table-of-contents))

---

## Server & File Permissions

### File and Directory Permissions

Correct file permissions are a fundamental server security measure.

| Type | Permission | Meaning |
|------|------------|---------|
| Directories | `755` | `drwxr-xr-x` |
| Files | `644` | `-rw-r--r--` |
| `wp-config.php` | `600` or `640` | most sensitive file |

**Bulk fix** (run in your WordPress root):

```bash
# Set all directories to 755
find . -type d -exec chmod 755 {} \;

# Set all files to 644
find . -type f -exec chmod 644 {} \;

# Protect wp-config.php separately
chmod 600 wp-config.php
```

([Table of Contents](#table-of-contents))

### Secure wp‑config.php

`wp-config.php` contains database credentials and authentication keys – the most sensitive file in WordPress.

**Protection measures**:

1. **File permissions** – set to `600` or `640`.

2. **Block direct browser access** – with Nginx:
   ```nginx
   location ~* /wp-config.php {
       deny all;
   }
   ```

3. **Move it one level up** – WordPress can read `wp-config.php` from the parent directory of the web root (e.g., `/var/www/wp-config.php`). It will automatically find it.

([Table of Contents](#table-of-contents))

### Block PHP Execution in Uploads

The uploads directory is a prime target – attackers try to upload a PHP file disguised as an image and then execute it.

**Nginx configuration**:

```nginx
location /wp-content/uploads/ {
    location ~ \.php$ {
        deny all;
    }
}
```

This way, even if an attacker uploads `image.php`, they cannot run it.

([Table of Contents](#table-of-contents))

### Protect Sensitive Files

Deny access to sensitive files and directories.

**Nginx**:

```nginx
location ~* /(\.git|\.env|composer\.json|wp-config\.php|\.htaccess|\.htpasswd) {
    deny all;
}

# Block backup files
location ~* \.(bak|backup|sql|tar\.gz|zip)$ {
    deny all;
}
```

([Table of Contents](#table-of-contents))

### Disable Directory Listing

Ensure directory listing is turned off to prevent attackers from seeing your file structure.

**Nginx**:
```nginx
autoindex off;
```

**Apache** (`.htaccess`):
```apache
Options -Indexes
```

([Table of Contents](#table-of-contents))

---

## Network & Firewall

### Cloudflare WAF & Proxy

If your site is not yet behind Cloudflare, strongly consider adding it.

**1. Enable Cloudflare Proxy (orange cloud)**

Set DNS records:
```
example.com      A      [server IP]    Proxy: ON
www.example.com  CNAME  example.com   Proxy: ON
```

This **hides your real server IP**, preventing attackers from bypassing Cloudflare.

**2. SSL/TLS → Full (strict)**

```
SSL/TLS → Full (strict)
```

> ⚠️ **Do not use Flexible** – it leaves the connection between Cloudflare and your server unencrypted.

**3. Enable WAF**

```
Security → WAF → Managed Rules
```

Enable:
- WordPress rules
- SQL injection protection
- XSS protection
- PHP exploit protection

**4. Bot Fight Mode**

```
Security → Bots → Bot Fight Mode
```

Prevents brute‑force, vulnerability scanners, and AI crawlers.

**5. Rate Limit**

Set a rate limit for `/wp-login.php` – e.g. **5 requests per minute per IP**.

([Table of Contents](#table-of-contents))

### Server Firewall with UFW

On the server, only open necessary ports.

**Ubuntu/Debian**:

```bash
# Install UFW
sudo apt install ufw

# Default deny all
sudo ufw default deny incoming
sudo ufw default deny outgoing

# Allow essential outbound ports
sudo ufw allow out 22/tcp comment 'SSH'
sudo ufw allow out 80/tcp comment 'HTTP'
sudo ufw allow out 443/tcp comment 'HTTPS'
sudo ufw allow out 53 comment 'DNS'
sudo ufw allow out 123 comment 'NTP'

# Enable
sudo ufw enable
```

> Adjust the SSH port if you changed it from 22.

([Table of Contents](#table-of-contents))

### Nginx Rate Limiting

Limit request rates at the Nginx level to prevent brute‑force attacks and DDoS.

```nginx
# Define limit zone
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;

# Apply to wp-login.php
location /wp-login.php {
    limit_req zone=login burst=3 nodelay;
    limit_req_status 429;
}
```

([Table of Contents](#table-of-contents))

### Security Headers

Security HTTP headers make your site more secure.

**Nginx**:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

([Table of Contents](#table-of-contents))

---

## Auditing & Monitoring

### Wordfence Security Plugin

Wordfence is widely regarded as the leading WordPress security research team, offering a comprehensive feature set:

- **Web Application Firewall (WAF)** – blocks malicious requests in real time.
- **Malware scanning** – detects file changes and malicious code.
- **Login security** – 2FA, login restrictions.
- **IP blocking** – automatically blocks malicious IPs.

**Installation**: WordPress dashboard → Plugins → Add New → search “Wordfence Security”.

([Table of Contents](#table-of-contents))

### Activity Logging

Use **WP Activity Log** to monitor every action on your site. If something abnormal happens (e.g., a non‑admin trying to change a user), you will be alerted.

**Why it matters**: many intrusions go unnoticed for a long time. An activity log helps you trace back “who, when, and what”.

([Table of Contents](#table-of-contents))

### Google Search Console

Pay attention to the **Security Issues** report in Search Console. If you see a “Hacked content” warning, act immediately.

**For SEO‑sensitive sites**: attackers may inject spammy pages (e.g., `/?page=casino`), causing Google to index garbage. Regularly check with queries like:

```
site:yourdomain.com casino
site:yourdomain.com viagra
```

([Table of Contents](#table-of-contents))

---

## SSL & Encryption

### Force HTTPS

An SSL certificate is the foundation of all security measures.

**Force HTTPS in `wp-config.php`**:

```php
define('FORCE_SSL_ADMIN', true);
```

**Force redirect in Nginx**:

```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

### HSTS

Enable HTTP Strict Transport Security:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

([Table of Contents](#table-of-contents))

---

## Backup & Recovery

### The 3‑2‑1 Backup Strategy

Backups are your last line of defence. Follow the **3‑2‑1 principle**:

- **3** copies of your data
- **2** different storage media
- **1** copy stored off‑site

**Recommended frequency**:

- Database: daily (for WooCommerce sites, multiple times per day).
- Files: weekly.

### Backup Plugins

**UpdraftPlus** is the top recommendation:
- Supports automatic backups to Google Drive, Amazon S3, Backblaze, etc.
- Scheduled backups.
- One‑click restore.

([Table of Contents](#table-of-contents))

---

## The Danger Zone

### Proceed At Your Own Risk

This section covers high‑risk operations that could make your site unusable.

**!! PROCEED AT YOUR OWN RISK !!**

### Modify Database Prefix After Installation

Changing the prefix on an existing site is risky, but it improves security.

**Use a plugin**: **Brozzme DB Prefix** or **iThemes Security**.

**Steps (with plugin)**:
1. Take a full database backup.
2. Install and activate the plugin.
3. Follow the plugin’s instructions to change the prefix.
4. Update the `$table_prefix` value in `wp-config.php`.
5. Test the site thoroughly.

([Table of Contents](#table-of-contents))

---

## Checklist

### Phase 1 (within 1 hour) 🔥 Highest priority

| Item | Done |
|------|------|
| Enable Cloudflare Proxy | ☐ |
| Enable Cloudflare WAF | ☐ |
| Enable Cloudflare Bot Fight Mode | ☐ |
| Enforce strong passwords for all users | ☐ |
| Enable 2FA (admins and editors) | ☐ |
| Change default admin username | ☐ |
| Change login URL | ☐ |
| Delete unused plugins and themes | ☐ |
| Disable file editor | ☐ |
| Hide WordPress version | ☐ |
| Disable XML‑RPC | ☐ |
| Install Wordfence | ☐ |

### Phase 2 (within half a day)

| Item | Done |
|------|------|
| Set correct file permissions (755/644) | ☐ |
| Protect wp-config.php (600) | ☐ |
| Block PHP execution in uploads | ☐ |
| Configure Nginx security headers | ☐ |
| Configure Nginx rate limiting | ☐ |
| Configure UFW firewall | ☐ |
| Configure Fail2ban | ☐ |
| SSH key authentication (disable password) | ☐ |

### Phase 3 (ongoing)

| Item | Done |
|------|------|
| Set up automated backups (3‑2‑1) | ☐ |
| Enable auto‑updates (core + trusted plugins) | ☐ |
| Install activity logging plugin | ☐ |
| Configure Google Search Console | ☐ |
| Monthly audit of user accounts | ☐ |
| Monthly audit of plugins and themes | ☐ |

([Table of Contents](#table-of-contents))

---

## Left Over

### Contacting Me

For any questions, comments, concerns, feedback, or issues, please submit a [new issue](https://github.com/your-repo/issues/new).

### Helpful Links

- [WordPress Hardening Checklist – Shield Security](https://getshieldsecurity.com/blog/wordpress-hardening/)
- [WordPress Security with Nginx – GitHub](https://github.com/hienhoceo-dpsmedia/wordpress-security-with-nginx-on-fastpanel)
- [How to Harden WordPress Without Plugins – WP Umbrella](https://wp-umbrella.com/blog/how-to-harden-wordpress-security-without-plugin/)

### License and Copyright

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

[How To Secure A WordPress Site](https://github.com/codecaven/How-To-Secure-A-WordPress-Site) by [CodeCaven](https://github.com/codecaven/) is licensed under the [MIT License](https://opensource.org/licenses/MIT).

([Table of Contents](#table-of-contents))
