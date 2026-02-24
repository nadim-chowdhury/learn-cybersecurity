# ক্লাস ১৩: Writing Burp Suite Extensions — Bambda Filters, BApp Development, Python/Java 🔌

> **লেভেল:** Expert | **সময়:** ৮ ঘণ্টা | **পূর্বশর্ত:** Burp Suite পরিচয়, Java/Python basics

---

## 🎯 এই ক্লাসে যা শিখব

- Burp Extension architecture বোঝা
- Montoya API (modern Burp extension API) দিয়ে Java extension
- Python extension — Jython দিয়ে
- Bambda filters — inline Java lambdas for HTTP history
- Custom Scanner checks লেখা
- HTTP request/response interceptor
- Passive + Active scan checks
- Real-world automation: token extractor, auth bypass detector

---

## 🏗️ Burp Extension Architecture

```
Burp Suite
├── Extension API (Montoya API — since 2023)
│   ├── http()          → intercept/modify HTTP
│   ├── scanner()       → add scan checks
│   ├── proxy()         → proxy hooks
│   ├── sitemap()       → sitemap access
│   ├── intruder()      → intruder hooks
│   └── userInterface() → add UI tabs/menus
│
├── Extension Types:
│   ├── Java JAR        → fastest, full API access
│   ├── Python (.py)    → Jython (older API only)
│   └── Ruby (.rb)      → JRuby (older API only)
│
└── Extension Entry Point:
    └── public class MyExtension implements BurpExtension {
            void initialize(MontoyaApi api) { ... }
        }
```

---

## ☕ Java Extension — Montoya API (Modern)

```java
// ═══════════════════════════════════════════════
// PROJECT SETUP (Maven)
// ═══════════════════════════════════════════════
// pom.xml:
/*
<dependency>
    <groupId>net.portswigger.burp.extensions</groupId>
    <artifactId>montoya-api</artifactId>
    <version>2023.10</version>
    <scope>provided</scope>
</dependency>
*/

// ═══════════════════════════════════════════════
// BASIC EXTENSION: HTTP Interceptor + Logger
// ═══════════════════════════════════════════════

package com.example.burpext;

import burp.api.montoya.BurpExtension;
import burp.api.montoya.MontoyaApi;
import burp.api.montoya.http.handler.*;
import burp.api.montoya.http.message.HttpRequestResponse;
import burp.api.montoya.http.message.requests.HttpRequest;
import burp.api.montoya.http.message.responses.HttpResponse;
import burp.api.montoya.logging.Logging;

public class MyExtension implements BurpExtension {

    private MontoyaApi api;
    private Logging logging;

    @Override
    public void initialize(MontoyaApi api) {
        this.api = api;
        this.logging = api.logging();

        // Set extension name
        api.extension().setName("My Custom Extension");
        logging.logToOutput("[+] Extension loaded!");

        // Register HTTP handler
        api.http().registerHttpHandler(new MyHttpHandler());
    }

    // HTTP Handler: intercept every request/response
    class MyHttpHandler implements HttpHandler {

        @Override
        public RequestToBeSentAction handleHttpRequestToBeSent(HttpRequestToBeSent request) {
            // Log all requests to target
            if (request.url().contains("target.com")) {
                logging.logToOutput("[REQ] " + request.method() + " " + request.url());

                // Add custom header to every request:
                HttpRequest modified = request.withHeader("X-Custom-Header", "BurpExtension");
                return RequestToBeSentAction.continueWith(modified);
            }

            // Don't modify other requests:
            return RequestToBeSentAction.continueWith(request);
        }

        @Override
        public ResponseReceivedAction handleHttpResponseReceived(HttpResponseReceived response) {
            // Log responses with interesting status codes:
            int status = response.statusCode();
            if (status == 403 || status == 401) {
                logging.logToOutput("[!] Auth required: " + response.initiatingRequest().url());
            }

            // Search for secrets in response body:
            String body = response.bodyToString();
            if (body.contains("password") || body.contains("api_key") || body.contains("secret")) {
                logging.logToOutput("[SECRET FOUND] " + response.initiatingRequest().url());
                logging.logToError("POTENTIAL SECRET: " + response.initiatingRequest().url());
            }

            return ResponseReceivedAction.continueWith(response);
        }
    }
}
```

---

## 🔍 Custom Passive Scanner Check

```java
// ═══════════════════════════════════════════════
// PASSIVE SCANNER: Find JWT tokens in responses
// ═══════════════════════════════════════════════

import burp.api.montoya.scanner.audit.insertionpoint.AuditInsertionPoint;
import burp.api.montoya.scanner.audit.issues.*;
import burp.api.montoya.scanner.*;
import java.util.List;
import java.util.ArrayList;
import java.util.regex.*;

public class JwtScanner implements ScanCheck {

    private MontoyaApi api;
    private static final Pattern JWT_PATTERN =
        Pattern.compile("eyJ[A-Za-z0-9_-]+\\.eyJ[A-Za-z0-9_-]+\\.[A-Za-z0-9_-]+");

    public JwtScanner(MontoyaApi api) {
        this.api = api;
    }

    @Override
    public AuditResult passiveAudit(HttpRequestResponse baseRequestResponse) {
        List<AuditIssue> issues = new ArrayList<>();
        String responseBody = baseRequestResponse.response().bodyToString();

        Matcher matcher = JWT_PATTERN.matcher(responseBody);
        while (matcher.find()) {
            String jwt = matcher.group();

            // Decode JWT header + payload (base64):
            String[] parts = jwt.split("\\.");
            String header  = new String(java.util.Base64.getUrlDecoder().decode(padBase64(parts[0])));
            String payload = new String(java.util.Base64.getUrlDecoder().decode(padBase64(parts[1])));

            // Check for "alg":"none" vulnerability:
            if (header.contains("\"none\"") || header.contains("\"HS256\"")) {
                if (header.contains("\"none\"")) {
                    issues.add(AuditIssue.auditIssue(
                        "JWT 'none' Algorithm Vulnerability",
                        "Response contains a JWT using 'none' algorithm: " + jwt.substring(0, 50) + "...",
                        "Test for authentication bypass by forging tokens with 'none' algorithm.",
                        baseRequestResponse.request().url(),
                        AuditIssueSeverity.HIGH,
                        AuditIssueConfidence.FIRM,
                        null, null, AuditIssueSeverity.HIGH,
                        List.of(baseRequestResponse)
                    ));
                }
                api.logging().logToOutput("[JWT] Found at: " + baseRequestResponse.request().url());
                api.logging().logToOutput("[JWT] Header: " + header);
                api.logging().logToOutput("[JWT] Payload: " + payload);
            }
        }

        return AuditResult.auditResult(issues);
    }

    @Override
    public AuditResult activeAudit(HttpRequestResponse req, AuditInsertionPoint insertionPoint) {
        return AuditResult.auditResult(List.of()); // passive only
    }

    @Override
    public ConsolidationAction consolidateIssues(AuditIssue newIssue, AuditIssue existingIssue) {
        return ConsolidationAction.KEEP_BOTH;
    }

    private String padBase64(String s) {
        return s + "=".repeat((4 - s.length() % 4) % 4);
    }
}

// Registration in initialize():
// api.scanner().registerScanCheck(new JwtScanner(api));
```

---

## 🐍 Python Extension (Jython)

```python
# ═══════════════════════════════════════════════
# PYTHON EXTENSION — Jython (older Burp API)
# ═══════════════════════════════════════════════
# Setup: Burp → Extensions → Python environment → select jython.jar

from burp import IBurpExtender, IHttpListener, IScannerCheck
from burp import IScanIssue
import re
import json
import base64

class BurpExtender(IBurpExtender, IHttpListener, IScannerCheck):

    def registerExtenderCallbacks(self, callbacks):
        self._callbacks = callbacks
        self._helpers   = callbacks.getHelpers()

        callbacks.setExtensionName("Auth Token Hijacker")
        callbacks.registerHttpListener(self)
        callbacks.registerScannerCheck(self)

        print("[*] Auth Token Hijacker loaded!")
        self.tokens_found = []

    # ─────────────────────────────────────
    # HTTP LISTENER: intercept all traffic
    # ─────────────────────────────────────
    def processHttpMessage(self, toolFlag, messageIsRequest, messageInfo):
        if not messageIsRequest:
            # Analyze response:
            response = messageInfo.getResponse()
            if response is None:
                return

            analyzed = self._helpers.analyzeResponse(response)
            body_offset = analyzed.getBodyOffset()
            body = response[body_offset:].tostring()

            # Extract Bearer tokens:
            tokens = re.findall(r'Bearer\s+([A-Za-z0-9\-_\.]+)', body)
            for token in tokens:
                if token not in self.tokens_found:
                    self.tokens_found.append(token)
                    print("[TOKEN] Found Bearer: {}".format(token[:50]))

            # Extract JSON with access_token key:
            try:
                json_data = json.loads(body)
                if 'access_token' in json_data:
                    print("[ACCESS_TOKEN] {}".format(json_data['access_token'][:80]))
                if 'refresh_token' in json_data:
                    print("[REFRESH_TOKEN] {}".format(json_data['refresh_token'][:80]))
            except:
                pass

    # ─────────────────────────────────────
    # ACTIVE SCAN: IDOR test on numeric IDs
    # ─────────────────────────────────────
    def doActiveScan(self, baseRequestResponse, insertionPoint):
        issues = []

        if insertionPoint.getInsertionPointType() != insertionPoint.INS_PARAM_URL:
            return issues

        param_value = insertionPoint.getBaseValue()

        # Only test numeric parameters (likely IDs):
        try:
            numeric_val = int(param_value)
        except ValueError:
            return issues

        # Try adjacent IDs:
        for test_val in [str(numeric_val - 1), str(numeric_val + 1), "1", "0"]:
            checkRequest = insertionPoint.buildRequest(self._helpers.stringToBytes(test_val))
            checkResponse = self._callbacks.makeHttpRequest(
                baseRequestResponse.getHttpService(), checkRequest
            )
            response_bytes = checkResponse.getResponse()
            if response_bytes:
                analyzed = self._helpers.analyzeResponse(response_bytes)
                if analyzed.getStatusCode() == 200:
                    print("[IDOR?] ID {} returned 200!".format(test_val))
                    # Could add real issue creation here

        return issues

    def doPassiveScan(self, baseRequestResponse):
        return []

    def consolidateDuplicateIssues(self, existingIssue, newIssue):
        return 0
```

---

## 🪄 Bambda Filters (Burp Suite 2023+)

```java
// ═══════════════════════════════════════════════
// BAMBDA FILTERS — Inline Java Lambdas
// ═══════════════════════════════════════════════
// Access: HTTP History → Filter bar → "Open Filter Settings" → "Use Bambda"

// 1. Show only responses with API keys:
requestResponse.response().bodyToString().contains("api_key") ||
requestResponse.response().bodyToString().contains("apikey") ||
requestResponse.response().bodyToString().contains("access_token")

// 2. Filter: requests with Authorization header:
requestResponse.request().hasHeader("Authorization")

// 3. Show only POST requests to /api/ endpoints:
requestResponse.request().method().equals("POST") &&
requestResponse.request().path().contains("/api/")

// 4. Find responses with error messages (for debugging):
requestResponse.response().statusCode() >= 500 ||
requestResponse.response().bodyToString().toLowerCase().contains("exception") ||
requestResponse.response().bodyToString().toLowerCase().contains("traceback")

// 5. Find JWT tokens in responses:
requestResponse.response().bodyToString().matches(".*eyJ[A-Za-z0-9_-]+\\.eyJ[A-Za-z0-9_-]+\\..*")

// 6. Filter out static files (images, CSS, JS):
!requestResponse.request().path().matches(".*\\.(png|jpg|gif|css|js|woff|ico|svg)$")

// 7. Show only authenticated requests (has session cookie):
requestResponse.request().hasHeader("Cookie") &&
requestResponse.request().header("Cookie").value().contains("session")

// 8. Find potential SSRF endpoints:
requestResponse.request().bodyToString().contains("url=") ||
requestResponse.request().bodyToString().contains("redirect=") ||
requestResponse.request().bodyToString().contains("webhook=")

// 9. Large responses (potential data dump):
requestResponse.response().body().length() > 100000 &&
requestResponse.response().statusCode() == 200

// 10. Find responses exposing internal IPs:
requestResponse.response().bodyToString().matches(".*10\\.\\d+\\.\\d+\\.\\d+.*") ||
requestResponse.response().bodyToString().matches(".*192\\.168\\.\\d+\\.\\d+.*")
```

---

## 🤖 Advanced Extension: Auto-Repeater + Token Refresher

```java
// ═══════════════════════════════════════════════
// AUTO TOKEN REFRESHER EXTENSION
// ═══════════════════════════════════════════════
// Problem: Session expires → all Repeater/Scanner requests fail
// Solution: Intercept 401 → auto re-login → retry with new token

import burp.api.montoya.BurpExtension;
import burp.api.montoya.MontoyaApi;
import burp.api.montoya.http.handler.*;
import burp.api.montoya.http.message.requests.HttpRequest;
import burp.api.montoya.http.message.responses.HttpResponse;
import java.util.concurrent.atomic.AtomicReference;

public class TokenRefresher implements BurpExtension {

    private MontoyaApi api;
    private AtomicReference<String> currentToken = new AtomicReference<>("");

    @Override
    public void initialize(MontoyaApi api) {
        this.api = api;
        api.extension().setName("Auto Token Refresher");

        // Get initial token:
        refreshToken();

        api.http().registerHttpHandler(new HttpHandler() {

            @Override
            public RequestToBeSentAction handleHttpRequestToBeSent(HttpRequestToBeSent request) {
                // Inject current token into all requests to target:
                if (request.url().contains("api.target.com")) {
                    HttpRequest modified = request.withHeader(
                        "Authorization", "Bearer " + currentToken.get()
                    );
                    return RequestToBeSentAction.continueWith(modified);
                }
                return RequestToBeSentAction.continueWith(request);
            }

            @Override
            public ResponseReceivedAction handleHttpResponseReceived(HttpResponseReceived response) {
                // Token expired → refresh and the retry:
                if (response.statusCode() == 401) {
                    api.logging().logToOutput("[*] 401 detected, refreshing token...");
                    refreshToken();
                    // Retry (Burp will re-send with the updated header on next request)
                }
                return ResponseReceivedAction.continueWith(response);
            }
        });
    }

    private void refreshToken() {
        // Send login request to get new token:
        HttpRequest loginReq = HttpRequest.httpRequestFromUrl("https://api.target.com/auth/login")
            .withMethod("POST")
            .withHeader("Content-Type", "application/json")
            .withBody("{\"username\":\"testuser\",\"password\":\"testpass\"}");

        var response = api.http().sendRequest(loginReq);
        String body = response.response().bodyToString();

        // Parse token from JSON response:
        // Simplified — use a real JSON parser in production:
        int start = body.indexOf("\"token\":\"") + 9;
        int end   = body.indexOf("\"", start);
        if (start > 9 && end > start) {
            String newToken = body.substring(start, end);
            currentToken.set(newToken);
            api.logging().logToOutput("[*] New token: " + newToken.substring(0, 20) + "...");
        }
    }
}
```

---

## 📦 Build & Load Extension

```bash
# ══════════════════════════════════════
# BUILD JAVA EXTENSION
# ══════════════════════════════════════

# 1. Create Maven project:
mvn archetype:generate \
    -DgroupId=com.example \
    -DartifactId=burp-extension \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DinteractiveMode=false

# 2. Add Montoya API to pom.xml:
cat >> pom.xml << 'XML'
<repositories>
    <repository>
        <id>portswigger</id>
        <url>https://repo1.maven.org/maven2/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.portswigger.burp.extensions</groupId>
        <artifactId>montoya-api</artifactId>
        <version>2023.10</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
XML

# 3. Build fat JAR:
mvn clean package -DskipTests
# Output: target/burp-extension-1.0-SNAPSHOT.jar

# 4. Load in Burp:
# Extensions → Installed → Add → Java → select JAR

# ══════════════════════════════════════
# LOAD PYTHON EXTENSION
# ══════════════════════════════════════
# 1. Download Jython standalone JAR: https://www.jython.org/download
# 2. Burp → Extensions → Python environment → select jython-standalone.jar
# 3. Extensions → Add → Python → select your .py file

# ══════════════════════════════════════
# USEFUL BAPP STORE EXTENSIONS
# ══════════════════════════════════════
# Install from Extensions → BApp Store:
# - Autorize          → automated authorization testing (IDOR)
# - JWT Editor        → JWT attack toolkit
# - Param Miner       → hidden parameter discovery
# - Logger++          → advanced HTTP logger
# - Active Scan++     → additional passive/active checks
# - Turbo Intruder    → high-speed Intruder replacement
# -403 Bypasser      → automated 403 bypass attempts
# - SAML Raider       → SAML attack toolkit
# - SignSaboteur      → signature manipulation
```

---

## ✅ চেকলিস্ট

- [ ] Montoya API দিয়ে simple Java extension লিখে JAR build করেছি
- [ ] HTTP listener দিয়ে সব request/response log করেছি
- [ ] Passive scanner check লিখে JWT detection করেছি
- [ ] Python extension দিয়ে Bearer token extract করেছি
- [ ] Bambda filter দিয়ে HTTP history filter করেছি
- [ ] Auto token refresher extension test করেছি
- [ ] BApp Store থেকে Autorize ও Param Miner ব্যবহার করেছি
