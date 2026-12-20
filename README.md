# LinkGuard - Research & Threat Intelligence
Member 1 - Research

## Project
AI Malicious URL Detector

## Objective
To research phishing and malicious URLs, identify their patterns, and provide threat intelligence to help backend validation and ML model to detect unsafe URLs.

## Dataset Source
Source: Kaggle - Malicious URLs Dataset
File Used: malicious_phish.csv
Total URLs: 651,191

## Label Rule
0 = Safe / Benign URL
1 = Malicious / Phishing / Defacement URL
Types: benign, phishing, defacement, malware

## Key Findings - Phishing URL Patterns
1. Long URL Length: Phishing URLs are usually longer than 75 characters
2. Many Dots: Too many subdomains, e.g. paypal.login.secure.verify.com
3. @ Symbol: e.g. http://google.com@phishing.com
4. IP Address: Instead of domain name, e.g. http://192.168.1.1/login
5. Suspicious Keywords: login, verify, secure, free, update, account, bank, confirm
6. HTTPS Missing: Many phishing sites use http only
7. Misspelled Domains: goggle.com, paypa1.com instead of google.com, paypal.com
8. Hyphens: Too many hyphens, e.g. paypal-secure-login.com
9. Shortened URLs: bit.ly, tinyurl used to hide real URL
10. New Domain: Phishing domains are newly registered

## Safe URL Patterns
1. Short and clean URL
2. Correct spelling, trusted domain
3. Proper HTTPS with valid certificate
4. No @, no IP address, no extra subdomains

## Features For ML & Backend
URL length, dots count, @ present, IP present, HTTPS present, suspicious keywords count, hyphen count, subdomain count

## Recommendation
If URL has 3 or more suspicious signs, mark as High Risk. If 1-2 signs, mark as Medium Risk. If 0 signs, mark as Safe.
