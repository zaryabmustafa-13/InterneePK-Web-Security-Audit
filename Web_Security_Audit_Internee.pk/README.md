Website Security Audit – Internee.pk

Project Overview

This project was completed as part of an internship task to explore website security testing, identify potential security weaknesses, and gain practical experience with web application security tools.

The project involved a preliminary review of the publicly accessible Internee.pk website and hands-on security testing using OWASP Juice Shop in a local testing environment.

Objectives

- Review login functionality, user profiles, and accessible APIs.
- Perform automated security scanning using OWASP ZAP.
- Understand common web vulnerabilities, including SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).
- Inspect HTTP requests, responses, authentication, and session-related information.
- Document observations and provide security recommendations.

Tools and Technologies

- OWASP ZAP 2.17.1 -Automated security scanning and HTTP traffic inspection.
- OWASP Juice Shop - Intentionally vulnerable web application for practical security testing.
- Docker Desktop -Running Juice Shop locally.
- Google Chrome - Accessing the web applications and performing test interactions.
- Microsoft Word - Preparing the security audit report.

Work Performed

1. Internee.pk Preliminary Website Review

Target: "https://www.internee.pk"

- Reviewed publicly accessible website pages.
- Inspected login functionality and accessible user profile/API behavior.
- Performed a preliminary OWASP ZAP scan.
- Recorded 20 alerts:
  - 7 Medium
  - 7 Low
  - 6 Informational
- Reviewed notable Content Security Policy-related observations.
- Considered HTTP security headers, cookie/session security, and API authorization.

2. Local OWASP Juice Shop Setup

Target: "http://localhost:3000"

- Set up OWASP Juice Shop using Docker Desktop.
- Opened the application through the browser launched by OWASP ZAP.
- Used ZAP to capture and inspect application traffic.
- Registered a local test account and successfully logged in.

3. Automated Security Scanning

The local Juice Shop scan reported 21 alerts:

- 9 Medium
- 8 Low
- 4 Informational

Six alert categories were individually reviewed:

1. Content Security Policy (CSP) Header Not Set.
2. Cross-Domain Misconfiguration.
3. Server Leaks Version Information.
4. Strict-Transport-Security (HSTS) Header Not Set.
5. X-Content-Type-Options Header Missing.
6. Modern Web Application (Informational).

The remaining alerts were not individually investigated.

4. Authentication and API Testing

- Captured a failed login request and its response.
- Captured a successful login request and response.
- Inspected authentication-related HTTP headers and response data.
- Inspected the authenticated "GET /rest/user/whoami" endpoint.
- Confirmed that the authenticated test account was recognized.
- Inspected profile-related API activity.

5. SQL Injection Testing

Test input:

"' OR 1=1--"

- Entered the test input into the local Juice Shop login form.
- Submitted the request and inspected the response in ZAP.
- The application returned an invalid email or password message.
- No login bypass was observed in this documented attempt.

6. Cross-Site Scripting (XSS) Testing

Test input:

"<script>alert('XSS-Test')</script>"

- Submitted the payload through the local Juice Shop search field.
- The application returned a no-results message.
- No JavaScript alert or script execution was observed.

An additional iframe-based payload was also tried without observed execution.

7. CSRF and Session Inspection

- Updated a harmless profile field in the local test account.
- Captured and inspected the profile-update POST request.
- Reviewed Origin, Referer, Cookie, and Authorization headers.
- Looked for obvious CSRF-related fields or headers.
- Reviewed authentication and session-related information.

A controlled cross-origin CSRF exploit was not performed, and session protection could not be fully verified.

Evidence Collected

The following screenshots were saved:

Evidence| Description
01_ZAP_Invalid_Login_Request_Response.png| Failed login request and response
02_ZAP_Successful_Login_Request_Response.png| Successful login request and response
03_ZAP_Authenticated_User_WhoAmI.png| Authenticated user API response
04_ZAP_Profile_Update_CSRF_Inspection.png| Profile-update request inspection
05_ZAP_SQLi_Login_Test_Rejected.png| Rejected SQL injection login test
06_ZAP_XSS_Search_Test_No_Execution.png| XSS test with no observed execution



Key Security Recommendations

- Configure a restrictive Content Security Policy.
- Avoid unsafe inline scripts and wildcard policy directives.
- Restrict cross-origin access to trusted origins.
- Minimize server version information disclosure.
- Enable HSTS on HTTPS production websites.
- Configure "X-Content-Type-Options: nosniff".
- Use parameterized SQL queries.
- Apply proper input validation and output encoding.
- Implement and verify appropriate CSRF protections.
- Review API authorization and authentication controls.
- Protect authentication tokens and session information.

Scope and Limitations

The instructor did not provide a staging URL, test credentials, or explicit authorization for active penetration testing on Internee.pk.

Therefore:

- Internee.pk was limited to a preliminary public-site review and ZAP observations.
- Practical security testing was conducted on the separate local OWASP Juice Shop application.
- Juice Shop findings must not be considered vulnerabilities in Internee.pk.
- The documented SQL injection and XSS attempts did not demonstrate successful exploitation.
- CSRF and some session-security checks remained inconclusive.

Conclusion

This project provided practical experience in web application security assessment, automated vulnerability scanning, authentication testing, API inspection, and HTTP traffic analysis.

Using OWASP ZAP and OWASP Juice Shop helped develop an understanding of common web security risks and their mitigation.

The findings, evidence, limitations, and recommendations are documented in the accompanying Website Security Audit Report.

---

Project: Website Security Audit
Primary Website Reviewed: https://www.internee.pk
Local Testing Application: OWASP Juice Shop
Security Tool: OWASP ZAP 2.17.1