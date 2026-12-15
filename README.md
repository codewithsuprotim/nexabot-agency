# NexaBot® Cyber Security Auditing Platform

Single-file web application (`index.html`) + production Firebase Security Rules (`firestore.rules`, `storage.rules`) + demo seed dataset (`seed-data.json`) built for GitHub Pages hosting on the existing `nexabot-india` Firebase project.

---

## 1. Architecture & File Plan

| File | Purpose |
|---|---|
| `index.html` | Self-contained public marketing site, 6-step Quote Wizard, Client Security Portal (`#/portal/...`), and Staff Operations Command (`#/admin/...`). Uses Tailwind Play CDN (`preflight:false`), Font Awesome, Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`), Chart.js, SheetJS, jsPDF, PayPal Hosted Buttons SDK, Cal.com embeds, and Firebase v10.8.0 Compat SDK (App, Auth, Firestore, Storage, Analytics). |
| `firestore.rules` | Default-deny security rules. Separates editable user profile (`users/{uid}`) from server-managed roles (`roles/{uid}`). Enforces organisation isolation, immutable NDA/RoE acceptances (`acceptances`), immutable `auditLog`, Testing-stage NDA/RoE gating, and second-reviewer report publication gating. |
| `storage.rules` | Restricts uploads to `<= 25 MB` and allow-listed MIME types. Published audit reports under `reports/{orgId}/...` are readable only by verified members of that organisation after `published == true`. |
| `seed-data.json` | Sample notices, 3 anonymised case studies, finding templates, Threat Intel blog posts, FAQs, and 1 fictional engagement + findings + invoice (`isDemo: true`). |
| `README.md` | Setup, superadmin bootstrap, security hardening, legacy `orders` migration guide, and logo file naming guide. |

---

## 2. Logo File Naming Guide (`logos/` folder in GitHub)

Place your logo files inside the `logos/` folder in your GitHub repository (if your folder is named `logo/`, `index.html` automatically tries `logo/<filename>` as a fallback if `logos/<filename>` returns 404).

### Core Brand & Footer
| File Name | Used For |
|---|---|
| `logos/nexabot-logo.png` | Navbar & footer brand mark |
| `logos/msme-udyam-badge.png` | Footer MSME Govt. Registered badge (`UDYAM-WB-23-0085248`) |

### Organisational Accreditations (`verified: true` by default)
| File Name | Badge |
|---|---|
| `logos/crest.png` | CREST |
| `logos/iso-27001.png` | ISO 27001 |
| `logos/aicpa-soc.png` | AICPA SOC |

### Client Logos (`verified: true` by default)
| File Name | Client |
|---|---|
| `logos/client-kpmg.png` | KPMG |
| `logos/client-jpmorgan.png` | JP Morgan |
| `logos/client-yesbank.png` | Yes Bank |
| `logos/client-coinswitch.png` | Coinswitch |
| `logos/client-metamask.png` | MetaMask |
| `logos/client-deltaexchange.png` | Delta Exchange |
| `logos/client-coindcx.png` | CoinDCX |
| `logos/client-bybit.png` | ByBit |

### Optional Framework Alignment Badges (`verified: false` by default — enable in Admin Trust Center)
| File Name | Framework |
|---|---|
| `logos/pci-dss.png` | PCI DSS |
| `logos/nist.png` | NIST CSF / SP 800-115 |
| `logos/gdpr.png` | GDPR |
| `logos/hipaa.png` | HIPAA |

### Optional Pentester Certifications (`verified: false` by default — enable in Admin Trust Center)
| File Name | Certification |
|---|---|
| `logos/oscp.png` | OSCP |
| `logos/osce.png` | OSCE |
| `logos/ceh.png` | CEH |
| `logos/gsna.png` | GSNA |
| `logos/cissp.png` | CISSP |
| `logos/ejpt.png` | eJPT |

### Optional Press & Awards (`verified: false` by default — enable in Admin Trust Center)
| File Name | Recognition / Press |
|---|---|
| `logos/press-reuters.png` | Reuters |
| `logos/press-bloomberg.png` | Bloomberg |
| `logos/award-forbes.png` | Forbes Best Startup Employers |
| `logos/award-gigaom.png` | GigaOm Leader |
| `logos/award-top-infosec.png` | Top InfoSec Innovator |
| `logos/award-infosec-winner.png` | InfoSec Awards Winner |
| `logos/award-globee.png` | Globee Cybersecurity |

---

## 3. Superadmin Bootstrap (Required First Step)

Clients **cannot** self-promote to admin: `users/{uid}` does not store roles, and `roles/{uid}` is writable only by an existing `superadmin`.

### Option A: Firebase Console (Quickest)
1. Register your owner account normally through **Client Portal → Create Client Account** (using your admin email) and verify your email.
2. Open **Firebase Console → Authentication → Users** and copy your **User UID**.
3. Open **Firebase Console → Firestore Database → Start collection**:
   - Collection ID: `roles`
   - Document ID: `<YOUR_USER_UID>`
   - Field: `role` (string) = `superadmin`
4. Sign out and sign back in via the **Operations (Admin)** tab.
5. Once logged in as `superadmin`, use **Team & Roles** inside the Admin Portal to assign `auditor`, `finance`, or `support` to staff UIDs.

### Option B: One-Off Firebase Admin SDK Script (Node.js)
```js
const admin = require("firebase-admin");
admin.initializeApp({ projectId: "nexabot-india" });

async function bootstrapSuperadmin(uid) {
  await admin.firestore().collection("roles").doc(uid).set({
    role: "superadmin",
    bootstrappedAt: new Date().toISOString()
  });
  console.log("Superadmin provisioned for UID:", uid);
}

bootstrapSuperadmin(process.argv[2]);
```

---

## 4. Deploying Rules & GitHub Pages

1. **Publish Firestore & Storage Rules** using Firebase CLI:
   ```bash
   firebase login
   firebase use nexabot-india
   firebase deploy --only firestore:rules,storage
   ```
   *(Or paste `firestore.rules` and `storage.rules` directly in Firebase Console → Firestore / Storage → Rules.)*
2. **Deploy Frontend to GitHub Pages**:
   - Commit `index.html` and your `logos/` directory to your GitHub Pages repository branch (`main` / `gh-pages`).
   - Ensure `nexabot.shop` (and `*.github.io` if testing) is listed under **Firebase Console → Authentication → Settings → Authorized domains**.
   - Ensure CORS is configured on your Firebase Storage bucket if downloading files directly via XHR, or use `getDownloadURL()` (used in `index.html`).

---

## 5. Production Security Hardening Recommendations

- **Firebase App Check**: Enable App Check (reCAPTCHA v3 / Enterprise) in Firebase Console and enforce it on Firestore, Storage, and Authentication to block automated abuse on public `leads` and `subscribers` endpoints.
- **TOTP Multi-Factor Authentication (MFA)**: Upgrade to Firebase Authentication with Identity Platform and require TOTP MFA for all staff accounts (`roles/{uid}`).
- **Email Notification Hooks (Optional)**: Install the official Firebase **Trigger Email from Firestore** extension (`firestore-send-email`) watching a `mail` collection or ticket updates if you want automated email alerts on ticket replies and invoice issuance.
- **Secrets Hygiene**: The portal warns users in every free-text field never to paste API keys, passwords, or private keys. Coordinate credential exchange out-of-band (PGP / Signal / ephemeral vault).

---

## 6. Migrating Legacy `orders` Data to `engagements` + `invoices`

The previous chatbot-agency schema stored everything in `orders/{orderId}`. To migrate existing records:
1. For each legacy `orders/{id}` document:
   - Ensure the client has an organisation document `orgs/org-{clientId.slice(0,12)}` with `members: { [clientId]: "owner" }`, and set `orgId` on `users/{clientId}`.
   - Create `engagements/{id}` mapping:
     - `orgId`, `clientId`, `title`: `order.type`
     - `stageIndex`: map `0..5` to the 8-stage security lifecycle (`Scoping → Authorisation & RoE → Kickoff → Testing → Reporting → Remediation → Retest → Closed`)
     - `ndaAccepted: true`, `rulesAccepted: true` (if already active)
   - Create `invoices/INV-{id}` mapping:
     - `orgId`, `engagementId: id`, `number: id`, `amount: order.amount`, `currency: "USD"`, `status: order.paymentStatus` (`"paid"` or `"unpaid"`), `paymentRef: order.paymentRef || ""`, `createdAt: order.createdAt`.
2. Verify in the Admin Portal before removing or archiving the legacy `orders` collection.
