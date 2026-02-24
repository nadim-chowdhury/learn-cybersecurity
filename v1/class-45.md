# ক্লাস ৪৫: DevSecOps — সিকিউরিটি ইন ডেভেলপমেন্ট 🔄

## 📌 এই ক্লাসে যা শিখবেন

- DevSecOps কী ও কেন গুরুত্বপূর্ণ
- CI/CD Pipeline Security
- SAST, DAST, SCA
- Infrastructure as Code (IaC) Security

---

## ১. DevSecOps Pipeline

```
Code → Build → Test → Deploy → Monitor
  │       │       │       │        │
  ▼       ▼       ▼       ▼        ▼
SAST    SCA    DAST    IaC      SIEM
Pre-commit  Secrets  API      Config   Runtime
Linting     Scan     Scan     Audit    Security
```

---

## ২. Security Testing Types

### SAST (Static Application Security Testing)

```
কোড রান না করে source code analyse।

Tools:
├── Semgrep → Multi-language, rules-based
├── SonarQube → Code quality + security
├── Bandit → Python security linter
├── ESLint Security → JavaScript
├── Brakeman → Ruby on Rails
└── CodeQL → GitHub Advanced Security

# Semgrep
semgrep --config=auto .
semgrep --config=p/owasp-top-ten .
```

### DAST (Dynamic Application Security Testing)

```
চলমান অ্যাপ্লিকেশনে টেস্টিং।

Tools:
├── OWASP ZAP → Free, automated
├── Burp Suite → Manual + automated
├── Nuclei → Template-based scanning
└── Nikto → Web server scanner

# Nuclei
nuclei -u https://target.com -t cves/
nuclei -u https://target.com -t technologies/
```

### SCA (Software Composition Analysis)

```
Third-party dependencies এর vulnerability check।

Tools:
├── Snyk → Multi-language
├── Dependabot → GitHub native
├── OWASP Dependency-Check
├── Trivy → Container + dependency
└── npm audit / pip audit

# Trivy
trivy fs .                    # File system scan
trivy image nginx:latest      # Docker image scan
```

---

## ৩. Secret Scanning

```bash
# Git Secrets
git-secrets --scan

# Gitleaks
gitleaks detect -v

# TruffleHog
trufflehog git https://github.com/target/repo

# কী খুঁজবেন:
├── API Keys (AWS, GCP, Azure)
├── Database credentials
├── Private keys (SSH, SSL)
├── JWT secrets
├── OAuth tokens
└── .env files
```

---

## ৪. IaC Security

```bash
# Terraform security scan
tfsec .
checkov -d .

# Kubernetes manifest scan
kubesec scan deployment.yaml

# Dockerfile scan
hadolint Dockerfile

# CloudFormation scan
cfn-lint template.yaml
```

---

## ৫. CI/CD Pipeline Security

```
Threats:
├── Poisoned pipeline → ম্যালিশাস code inject
├── Secret exposure → Pipeline logs এ credentials
├── Dependency confusion → Private package নাম spoof
├── Build environment compromise
└── Insufficient access control

Best Practices:
├── Pipeline as Code (version controlled)
├── Secrets vault integration (HashiCorp Vault)
├── Container image signing
├── Branch protection rules
├── Minimal pipeline permissions
└── Audit logging
```

---

## ✅ চেকলিস্ট

- [ ] DevSecOps pipeline বুঝি
- [ ] SAST, DAST, SCA পার্থক্য জানি
- [ ] Secret scanning করতে পারি
- [ ] IaC security scanning জানি
- [ ] CI/CD security best practices জানি

---

**🎉 ফেজ ৭ সম্পন্ন! এখন Professional & Career Phase!**

---

[⬅️ আগের ক্লাস](class-44.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৬ — Bug Bounty হান্টিং](class-46.md)
