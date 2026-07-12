# Web Application Security Assessment Report

## Task
FUTURE_CS_01 - Web Application Security Assessment

## Target
OWASP Juice Shop Demo

## Assessment Type
Passive and non-destructive security assessment

## Tools Used
- Nmap
- OWASP ZAP
- curl
- Firefox Developer Tools

## Scope

The assessment was limited to public-facing functionality and passive, non-destructive security testing.

The following activities were performed:
- Basic network exposure analysis
- HTTP response header analysis
- Passive vulnerability scanning
- Browser-based inspection of cookies, storage, and response headers

No exploitation, brute force, login bypass, denial-of-service testing, or destructive activity was performed.


## Methodology

The assessment followed a read-only approach:

1. Verified the target and assessment scope.
2. Collected HTTP response headers using curl.
3. Performed limited network exposure analysis using Nmap.
4. Browsed public functionality through the OWASP ZAP proxy.
5. Reviewed passive scan alerts without running active scans.
6. Cross-checked selected findings using Firefox Developer Tools.
7. Classified findings based on observed evidence and potential business impact.


## Executive Summary

A passive and non-destructive security assessment was conducted on the OWASP Juice Shop demo application.

The assessment identified four reportable security observations. Two were classified as Medium risk and two as Low risk.

The main concerns were the absence of a Content Security Policy, an overly permissive cross-origin resource sharing policy, missing HTTP Strict Transport Security, and disclosure of private network information.

No exploitation was performed. The findings are based on HTTP header analysis, limited network exposure analysis, OWASP ZAP passive scanning, and browser-based verification.


## Findings Overview

| ID | Finding | Risk |
|---|---|---|
| F-01 | Content Security Policy Header Not Set | Medium |
| F-02 | Overly Permissive CORS Policy | Medium |
| F-03 | HSTS Header Not Set | Low |
| F-04 | Private IP Address Disclosure | Low |

## F-01: Content Security Policy Header Not Set

**Risk Level:** Medium

### Description
The application response did not include a Content-Security-Policy (CSP) header. CSP helps control which sources the browser is allowed to load scripts, styles, images, and other resources from.

### Business Impact
Without a properly configured CSP, the impact of certain client-side attacks, such as cross-site scripting (XSS), may be greater because the browser has fewer restrictions on where content can be loaded or executed from.

### Evidence
The missing CSP header was observed in the HTTP response header analysis and was also identified by the OWASP ZAP passive scanner with Medium risk and High confidence.

Evidence files:
- evidence/headers/04_missing_security_headers.png
- evidence/zap/06_zap_csp_missing.png
- evidence/headers/10_devtools_response_headers.png

### Remediation
Implement a restrictive Content-Security-Policy header based on the application's legitimate resource requirements. Start with a tested policy, restrict script and object sources, and avoid unnecessarily broad source allowances.

## F-02: Overly Permissive CORS Policy

**Risk Level:** Medium

### Description
The application response included the header Access-Control-Allow-Origin: *, which allows requests from any origin to access resources where cross-origin sharing is permitted.

### Business Impact
An overly broad CORS policy may allow untrusted websites to read application responses from a user's browser. The actual impact depends on the sensitivity of the affected endpoints and whether credentials or sensitive information are involved.

### Evidence
The wildcard CORS policy was observed in the HTTP response headers, confirmed through Firefox Developer Tools, and reported by the OWASP ZAP passive scanner.

Evidence files:
- evidence/zap/08_zap_cors_misconfiguration.png
- evidence/headers/10_devtools_response_headers.png
- evidence/headers/response_headers_200.txt

### Remediation
Replace the wildcard origin policy with a restrictive allowlist of trusted origins where cross-origin access is required. Review sensitive endpoints separately and permit only the minimum necessary methods, headers, and origins.
## F-03: HSTS Header Not Set

**Risk Level:** Low

### Description
The application response did not include the Strict-Transport-Security (HSTS) header. HSTS instructs supported browsers to access the application only through HTTPS for a defined period.

### Business Impact
Without HSTS, users may have less protection against certain protocol downgrade and SSL stripping scenarios, particularly during an initial connection made over an untrusted network.

### Evidence
The missing HSTS header was observed during HTTP response header analysis and was also identified by the OWASP ZAP passive scanner with Low risk and High confidence.

Evidence files:
- evidence/headers/04_missing_security_headers.png
- evidence/zap/07_zap_hsts_missing.png
- evidence/headers/response_headers_200.txt

### Remediation
Configure the Strict-Transport-Security header with an appropriate max-age value after confirming that the application and required subdomains fully support HTTPS. Consider includeSubDomains and preload only after evaluating their operational impact.
## F-04: Private IP Address Disclosure

**Risk Level:** Low

### Description
A publicly accessible application response contained references to private IP addresses and internal service ports.

### Business Impact
Disclosure of internal network information may provide unnecessary details about internal addressing or application architecture. This information could assist an attacker during reconnaissance, although the disclosure alone does not prove that the internal services are externally reachable.

### Evidence
The OWASP ZAP passive scanner identified private network references in the response from the application configuration endpoint.

Evidence file:
- evidence/zap/09_zap_private_ip_disclosure.png

### Remediation
Remove internal IP addresses, hostnames, and unnecessary infrastructure details from publicly accessible responses and configuration data. Use public-facing service references where required and review application responses for unintended internal information exposure.
## Network Exposure Observation

A limited Nmap service detection scan of the top 100 common ports identified several publicly reachable services associated with the target hostname.

The scan reported ports 21, 80, 443, and 8080 as open. Because the target is hosted behind external platform and routing infrastructure, these results should be treated as exposure observations and not as confirmed vulnerabilities in the underlying application.

Evidence files:
- evidence/nmap/05_nmap_basic_scan.png
- evidence/nmap/basic_scan.txt
## Conclusion

The assessment identified four reportable security observations: two Medium-risk findings and two Low-risk findings.

The highest-priority recommendations are to implement an appropriate Content Security Policy and restrict unnecessary wildcard cross-origin access. HSTS configuration and removal of internal network references should also be reviewed.

The assessment was passive and non-destructive. No vulnerabilities were exploited, and no active scanning, brute force, authentication bypass, or denial-of-service testing was performed.

## Limitations

This assessment was limited to publicly accessible functionality, passive scanning, HTTP header analysis, browser inspection, and limited network exposure analysis.

The results represent observations made during the assessment period and do not constitute a complete penetration test or guarantee that all vulnerabilities have been identified.
