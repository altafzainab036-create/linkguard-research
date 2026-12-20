AI-Based Malicious URL Detection & Cyber Safety System
Version: 1.0
Date: 20 December 2026
Team: LinkGuard Team
1. Project Overview
LinkGuard is a web-based cybersecurity application that helps users check any suspicious link before clicking it.
  A user pastes a link received from WhatsApp, Email, SMS, or Social Media. The system analyzes the link and tells whether it is Safe or Phishing / Malicious, along with reasons and safety advice.
Tagline: Detect before you click. Stay safer online.
2. Problem Statement
1.Phishing websites create fake copies of banks, universities, and social media platforms to trick users.
2,Users share their passwords, OTPs, and personal details and get hacked.
3.Some links lead to malware websites or malicious downloads.
4.A user cannot tell just by looking whether a URL is real or fake. Having a brand name or HTTPS does not guarantee safety.
Goal: To reduce the chances of users falling for phishing and malicious-link scams.
3. Target Users
Normal users who receive links daily on WhatsApp / Email
Students
Anyone who wants to verify a link before clicking it
4. Proposed Solution
A simple website with:
INPUT -> ANALYSIS -> RESULT
INPUT: User pastes a URL
ANALYSIS: System combines URL features, ML prediction, and Threat Intelligence to check it
RESULT: User gets Risk Level, Score, Reasons, and Advice
5. Core Features (MVP)
1. URL Scanner
User pastes a URL and clicks the Scan button.
2. Phishing Detection
Identifies indicators of fake login pages and brand impersonation.
3. Risk Assessment
Result in 3 levels:
Low Risk - Green - Score 0-29
Medium Risk - Yellow - Score 30-59
High Risk - Red - Score 60-1004.
 Threat Explanation
Explains why the score was given. For example:
IP address is used
URL is too long
@ symbol is present
Suspicious words like login / bank / verify
Suspicious domain ending - .zip, .xyz, .tk, .click
5. Scan History
List of previous scans + Bar Chart - How many Low, Medium, High scans. History will be saved in MongoDB and shown in Frontend. Clear History option will also be available.
6. Report a Link
User can report a suspicious link and mention where it came from - WhatsApp, Email, SMS.
6. User Flow
User opens the website
Pastes URL in Scanner tab
Clicks Scan Link
System shows result in 1-2 seconds - Score + Risk Level + Reasons + Advice
Result is saved in History
If user wants, they can report the link from Report tab
7. Frontend Requirements - 
Tech: React.js + Tailwind CSS + Recharts
Screens / Tabs:
Scanner Tab: Heading "Check a link before you click it", Input box, Scan button, Risk Meter (Score / 100 + coloured bar), Reasons list, Advice list
History Tab: Table - Link, Score, Result, Time + Bar Chart
Report Tab: Link input + Note textarea + Send Report button
Important Note for PRD:
Frontend currently has USE_MOCK = true. In final version, set USE_MOCK = false and connect to real Backend.
Frontend is calling /api/scan, Backend is using /api/v1/scan. Before final integration, both must be made same.
8. Backend Requirements - 
Tech: Python + FastAPI + MongoDB
Safety Design:
  Backend will never visit or download the submitted URL.
Only http and https URLs will be accepted
.Localhost, .local, embedded credentials, and private IP addresses will be rejected.
If any provider fails, it will be shown as "not_configured / error", it will not be treated as a Clean result.
A Low / Unknown result does not guarantee safety.
API Endpoints:
 POST /api/v1/scan - Body: {"url": "https://example.com"} - Response will include scan_id, risk_level, risk_score, verdict, reasons, ml_result, threat_intelligence, advice, evidence_complete.
 GET /api/v1/history?limit=20 - Recent scans. If MongoDB is not configured, empty list will be returned.
 GET /health - Will show Application, Database, and Integration status, without exposing secrets.
Environment Variables:
API keys will be in .env file and .env will not be pushed to GitHub.


9. ML Requirements -
Tech: Python + Scikit-learn, Random Forest / XGBoost
Work:
 Collect labelled dataset - Legitimate + Malicious URLs
 Extract features - URL length, special characters, subdomains, domain patterns, IP usage, @, hyphens, suspicious words
 Train and evaluate model
 Provide prediction
ML Integration Contract:
  Backend expects this from ML:
 label will be only malicious or legitimate
 probability will be between 0 and 1 - probability of being malicious
 Example: label = legitimate, probability = 0.08, reasons = ["No suspicious lexical indicators found."]
 reasons will contain the features that caused this prediction
10. GenAI / Agentic Requirements -
Backend response already provides risk_level, risk_score, verdict, reasons, ml_result, threat_intelligence, advice. Member 5 will use these fields as grounded input to give user an easy explanation.
Rule: Agent will never override the threat verdict and will never claim more certainty than the evidence supports.
11. Threat Intelligence Sources
Google Safe Browsing: Check unsafe URLs list - Optional, needs verification due to deprecation
VirusTotal: Reputation check from multiple engines - Do not auto-submit sensitive URLs, only check existing report
URLhaus: Data of malware URLs
PhishTank: Community verified phishing URLs
Note: API access, quota, terms, and credentials of each service must be verified before demo.
12. Database - MongoDBScan
 History will be saved
User Reports will be saved
Minimum personal data will be kept
13. Success Criteria
Project will be considered successful if:
User can paste URL and see result within 2 seconds
Result shows Score + Reasons + Advice all three
ML model gives more than 85% accuracy
History is saved and shown correctly
Backend rejects wrong / dangerous URLs
14. Development Roadmap
Phase 1 - Planning & UI: Scope, wireframes, PRD
Phase 2 - Backend Foundation: URL validation, Scan API, MongoDB connection
Phase 3 - AI Model: Dataset, Training, Evaluation
Phase 4 - Integrations: Threat Intelligence APIs + Frontend-Backend connection
Phase 5 - Testing & Demo: Edge cases, UI improvement, Documentation, Deploy. 


16. Risks & Limitations
False Positives and False Negatives are possible. That is why we say "Score is an assessment, not a guarantee."
If ML or Threat Intelligence is not available, we will show "Insufficient evidence", not Clean.
API keys must be kept secure, .env must not be pushed to GitHub.
Private URLs must not be sent to external services without consent.
 
17. Future Work
URL details page
Favourites / Saved scans
Browser Extension
Login / Signup system
Admin panel for reported links