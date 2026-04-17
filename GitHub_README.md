# 👾 Aditya Gudla — Penetration Tester / AppSec Engineer

> *"I find the vulnerabilities before attackers do — in your web apps, APIs, and mobile surfaces."*

---

## 🔎 Who I Am

Security Engineer at **Tata Consultancy Services** with 1.5 years of hands-on experience conducting Web Application, API, and Android Mobile Penetration Testing for clients in banking, fintech, and e-commerce.

My testing is **manual and methodology-driven** — I follow OWASP Testing Guide and PTES standards, using tools as force multipliers. I focus on what automated scanners miss: logic flaws, chained attack paths, authentication breakdowns, and access control failures.

---

## 🛠️ Technical Focus

| Domain | Skills |
|---|---|
| **Web AppSec** | OWASP Top 10, SQLi, XSS, CSRF, IDOR, SSRF, Broken Access Control |
| **API Security** | OWASP API Top 10, JWT attacks, OAuth misconfig, BOLA, Mass Assignment |
| **Mobile (Android)** | MobSF, static/dynamic analysis, insecure storage, session flaws |
| **VAPT & Reporting** | CVSS scoring, PoC documentation, remediation guidance, retesting |
| **Tools** | Burp Suite Pro, OWASP ZAP, Postman, Nmap, MobSF, Jadx, Wireshark |
| **Languages** | Python, Java, Bash |

---

## 💼 Experience

**Penetration Tester / Security Engineer — TCS** *(Nov 2024 – Present)*
- Web AppSec assessments across 10+ banking & e-commerce clients (OWASP Top 10)
- API security testing: JWT flaws, BOLA, rate limiting, excessive data exposure
- Android mobile assessments using MobSF + manual analysis
- CVSS-rated reports; 90%+ critical issue closure rate within SLA
- Stakeholder-facing vulnerability walkthroughs and retesting validation

---

## 📂 Notable Findings (Anonymized)

### 🔴 JWT Algorithm Confusion → Full Auth Bypass (CVSS 9.8)
RS256→HS256 algorithm confusion allowed forged tokens accepted as valid. Full account takeover on a fintech API.
`Burp Suite · Python · jwt.io`

### 🔴 BOLA on Order API → Mass PII Exposure (CVSS 9.1)
Sequential order IDs with no ownership validation. 100K+ customer records exposed.
`Burp Suite Intruder · Postman · OWASP API1:2023`

### 🟠 Hardcoded API Keys + Insecure Storage in Banking APK (CVSS High)
Live payment gateway key in APK + plaintext session tokens in SharedPreferences.
`MobSF · Jadx · ADB`

---

## 🎓 Education & Certifications

- **B.Tech CSE (Information Security)** — VIT, 2024 | CGPA: 8.25
- Mastering Penetration Testing – *EC-Council*
- Cyber Threat Intelligence & Hunting (SIEM/IBM QRadar) – *Externship*
- Cyber Security Management – *ANZ*
- Google Cloud Computing Foundations – *Google*

---

## 📈 Currently Working On

- [ ] eJPT Certification (eLearnSecurity)
- [ ] HackerOne Bug Bounty Profile
- [ ] TryHackMe / HackTheBox write-ups (coming soon)
- [ ] Burp Suite Certified Practitioner prep

---

## 📬 Contact

- 📧 adityagudla11@gmail.com
- 💼 [linkedin.com/in/gudlaaditya](https://linkedin.com/in/gudlaaditya)

---

*Break things. Fix things. Repeat.*
