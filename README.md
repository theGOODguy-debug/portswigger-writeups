# PortSwigger Web Security Academy — Lab Write-ups

My write-ups for the [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs, solved on **Kali Linux** with **Burp Suite**. Each PDF documents one lab: goal, the vulnerability context, the step-by-step approach, the key payload, issues encountered, result, and the security takeaway (including the correct defence).

> These labs are PortSwigger's own deliberately-vulnerable training environments. The write-ups are for learning and portfolio purposes.

## Progress

| Topic | Labs documented | Status |
|-------|----------------|--------|
| SQL Injection | 18 | ✅ Complete |
| Cross-Site Scripting (XSS) | 33 | ✅ Complete |
| Access Control | 13 | ✅ Complete |
| Authentication | 14 | ✅ Complete |
| **Total** | **78** | 🚀 More topics in progress |

## SQL Injection

| # | Lab | Difficulty |
|---|-----|-----------|
| 1 | WHERE clause — retrieval of hidden data | Apprentice |
| 2 | Login bypass | Apprentice |
| 3 | UNION attack — determining number of columns | Practitioner |
| 4 | UNION attack — finding a column containing text | Practitioner |
| 5 | UNION attack — retrieving data from other tables | Practitioner |
| 6 | UNION attack — multiple values in a single column | Practitioner |
| 7 | Blind — conditional responses | Practitioner |
| 8 | Blind — conditional errors | Practitioner |
| 9 | Blind — time delays | Practitioner |
| 10 | Blind — time delays and information retrieval | Practitioner |
| 11 | Blind — out-of-band interaction | Practitioner |
| 12 | Blind — out-of-band data exfiltration | Practitioner |
| 13 | Querying DB type and version (MySQL / Microsoft) | Practitioner |
| 14 | Querying DB type and version (Oracle) | Practitioner |
| 15 | Listing database contents (non-Oracle) | Practitioner |
| 16 | Listing database contents (Oracle) | Practitioner |
| 17 | Filter bypass via XML encoding | Practitioner |
| 18 | Visible error-based SQL injection | Practitioner |

## Cross-Site Scripting (XSS)

Reflected (1–11), Stored (12–14), DOM-based (15–27), and advanced / sandbox / CSP (28–33).

| # | Lab | Difficulty |
|---|-----|-----------|
| 1 | Reflected into HTML context, nothing encoded | Apprentice |
| 2 | Reflected into attribute, angle brackets encoded | Apprentice |
| 3 | Reflected, most tags and attributes blocked | Practitioner |
| 4 | Reflected, all tags blocked except custom | Practitioner |
| 5 | Reflected into JS string, angle brackets encoded | Practitioner |
| 6 | Reflected into JS string, quote and backslash escaped | Practitioner |
| 7 | Reflected into JS string, escape-the-escape | Practitioner |
| 8 | Reflected into template literal | Practitioner |
| 9 | Reflected with some SVG markup allowed | Practitioner |
| 10 | Reflected, event handlers and href blocked | Expert |
| 11 | Reflected in a JS URL, some characters blocked | Expert |
| 12 | Stored into HTML context, nothing encoded | Apprentice |
| 13 | Stored into anchor href attribute | Apprentice |
| 14 | Stored into onclick event | Practitioner |
| 15 | DOM — document.write sink (location.search) | Apprentice |
| 16 | DOM — innerHTML sink (location.search) | Apprentice |
| 17 | DOM — document.write sink inside select element | Practitioner |
| 18 | DOM — jQuery selector sink (hashchange) | Practitioner |
| 19 | DOM — web messages | Practitioner |
| 20 | DOM — web messages and a JavaScript URL | Practitioner |
| 21 | DOM — web messages and JSON.parse | Practitioner |
| 22 | DOM-based open redirection | Practitioner |
| 23 | DOM-based cookie manipulation | Practitioner |
| 24 | DOM — AngularJS expression | Practitioner |
| 25 | Reflected DOM XSS | Practitioner |
| 26 | DOM — jQuery anchor href sink | Apprentice |
| 27 | Stored DOM XSS | Practitioner |
| 28 | Reflected XSS in canonical link tag | Practitioner |
| 29 | Exploiting XSS to bypass CSRF defenses | Practitioner |
| 30 | Exploiting DOM clobbering to enable XSS | Practitioner |
| 31 | Clobbering DOM attributes to bypass HTML filters | Practitioner |
| 32 | AngularJS sandbox escape without strings | Expert |
| 33 | Protected by CSP, with CSP bypass | Expert |

## Access Control

| # | Lab | Difficulty |
|---|-----|-----------|
| 1 | Unprotected admin functionality | Apprentice |
| 2 | Unprotected admin functionality, unpredictable URL | Apprentice |
| 3 | User role controlled by request parameter | Apprentice |
| 4 | User role modifiable in user profile (mass assignment) | Apprentice |
| 5 | User ID controlled by request parameter (IDOR) | Apprentice |
| 6 | User ID with unpredictable user IDs | Apprentice |
| 7 | User ID with data leakage in redirect | Apprentice |
| 8 | User ID with password disclosure | Apprentice |
| 9 | Insecure direct object references | Apprentice |
| 10 | URL-based access control circumvented | Practitioner |
| 11 | Method-based access control circumvented | Practitioner |
| 12 | Multi-step process, no access control on one step | Practitioner |
| 13 | Referer-based access control | Practitioner |

## Authentication

Username enumeration (1–4), brute-force / credential logic flaws (5, 9, 12, 13), 2FA (6, 8, 14), and password reset (7, 11).

| # | Lab | Difficulty |
|---|-----|-----------|
| 1 | Username enumeration via different responses | Apprentice |
| 2 | Username enumeration via subtly different responses | Practitioner |
| 3 | Username enumeration via response timing | Practitioner |
| 4 | Username enumeration via account lock | Practitioner |
| 5 | Broken brute-force protection, IP block | Practitioner |
| 6 | 2FA simple bypass | Apprentice |
| 7 | Password reset broken logic | Apprentice |
| 8 | 2FA broken logic | Practitioner |
| 9 | Brute-forcing a stay-logged-in cookie | Practitioner |
| 10 | Offline password cracking | Practitioner |
| 11 | Password reset poisoning via middleware | Practitioner |
| 12 | Password brute-force via password change | Practitioner |
| 13 | Broken brute-force protection, multiple credentials per request | Expert |
| 14 | 2FA bypass using a brute-force attack | Expert |

---

*Tools: Kali Linux · Burp Suite · ffuf · john · Python · Firefox / Chrome. Each write-up ends with the correct defence for the vulnerability.*
