# IXL (`fr.ixl.com`) — Family Checkout API Flow (Post-IP Change)

Captured via CDP (`GPM Login` profile `61577571418606`) on:
`https://fr.ixl.com/notre-offre/famille/abonnement/annuel/maths`

---

## 1. Page & Pricing Bootstrap

### 1.1 Sign-in & Edition Info
- **Endpoint:** `GET https://fr.ixl.com/signininfo/api`
- **Response (`200`, `application/json;charset=UTF-8`):**
```json
{
  "signinInfo": {},
  "editionModel": {
    "edition": "FR",
    "isEnglishEdition": false,
    "numTotalSkillsInEdition": 800
  }
}
```

### 1.2 Subscription Pricing (Annual / Monthly)
- **Endpoint (Annual):** `GET https://fr.ixl.com/ajax/membership/family/subscriptionPrice?childCount=1&paymentPlan=PAY_PER_YEAR`
- **Response (`200`, `application/json;charset=UTF-8`):**
```json
{
  "name": "PAY_PER_YEAR-1",
  "productPackagePricingSheet": {
    "MATH": 79
  }
}
```

- **Endpoint (Monthly):** `GET https://fr.ixl.com/ajax/membership/family/subscriptionPrice?childCount=1&paymentPlan=PAY_PER_MONTH`
- **Response (`200`, `application/json;charset=UTF-8`):**
```json
{
  "name": "PAY_PER_MONTH-1",
  "productPackagePricingSheet": {
    "MATH": 9.95
  }
}
```

---

## 2. Checkout Flow on `Je m’abonne` Click

### 2.1 reCAPTCHA Enterprise Token Generation (Check Email)
- **Endpoint:** `POST https://www.recaptcha.net/recaptcha/enterprise/reload?k=6LfB_QcrAAAAAH3-44p03SLo8oWwV2VFSvydCVGP`
- **Response:** `HTTP 200` (returns new `recaptchaToken`)
- **Follow-up:** `POST https://www.recaptcha.net/recaptcha/enterprise/clr?k=6LfB_QcrAAAAAH3-44p03SLo8oWwV2VFSvydCVGP` → `HTTP 200` (`content-type: application/binary`)

### 2.2 Duplicate Email Check
- **Endpoint:** `POST https://fr.ixl.com/ajax/membership/family/checkDuplicateEmail`
- **Content-Type:** `application/x-www-form-urlencoded`
- **Request Body:**
```text
email=dansadwas%40gmail.com&recaptchaToken=<reCAPTCHA_Enterprise_Token>
```
- **Response (Before IP Change):** `HTTP 422` (empty body)
- **Response (After IP Change):** `HTTP 200` (`application/json;charset=utf-8`):
```json
{}
```

### 2.3 reCAPTCHA Enterprise Token Generation (Create Order)
- **Endpoint:** `POST https://www.recaptcha.net/recaptcha/enterprise/reload?k=6LfB_QcrAAAAAH3-44p03SLo8oWwV2VFSvydCVGP`
- **Response:** `HTTP 200` (returns fresh `recaptchaToken` for `/create`)
- **Follow-up:** `POST https://www.recaptcha.net/recaptcha/enterprise/clr?k=6LfB_QcrAAAAAH3-44p03SLo8oWwV2VFSvydCVGP` → `HTTP 200`

### 2.4 Create Family Subscription & Process Payment (`En cours de traitement...`)
- **Endpoint:** `POST https://fr.ixl.com/ajax/membership/family/create`
- **Content-Type:** `application/json`
- **Request Body:**
```json
{
  "model": {
    "email": "dansadwas@gmail.com",
    "recaptchaToken": "<reCAPTCHA_Enterprise_Token>",
    "flowType": "Regular",
    "formToken": "<64-hex-char-formToken>",
    "detectedAddress": {
      "zipCode": "<detected_zip>",
      "country": "<detected_country>"
    },
    "paymentMethodDetails": {
      "paymentType": "CREDIT_CARD",
      "billingName": "dans adwas",
      "address": null,
      "emailAddress": "dansadwas@gmail.com",
      "ipAddress": "<client_ip>",
      "threeDSAuthenticationDetails": {
        "additionalShopperDetails": {
          "javaEnabled": false,
          "javaScriptEnabled": true,
          "language": "en-US",
          "colorDepth": 24,
          "screenHeight": 1080,
          "screenWidth": 1920,
          "timeZoneOffset": 480,
          "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/154.0.0.0 Safari/537.36",
          "originUrl": "https://fr.ixl.com",
          "acceptHeader": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8"
        },
        "emailAddress": "dansadwas@gmail.com",
        "ipAddress": "<client_ip>",
        "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/154.0.0.0 Safari/537.36"
      },
      "creditCardInfo": {
        "cardName": "dans adwas",
        "cardExpMonth": 9,
        "cardExpYear": 2028,
        "cardNumber": "[MASKED]",
        "securityCode": "[MASKED]"
      }
    },
    "familySubInformation": {
      "numChildren": 1,
      "paymentTerm": "PAY_PER_YEAR",
      "subjectProductElectives": [],
      "subjectProductOption": "MATH"
    },
    "name": "dans adwas"
  }
}
```
- **Response (Before IP Change — blocked/rate-limited):** `HTTP 400` (`application/json;charset=UTF-8`):
```json
{
  "actionErrors": [
    "Nous sommes désolés. Notre serveur est actuellement trop occupé pour traiter votre commande. Votre carte ne sera pas débitée. Veuillez réessayer ultérieurement"
  ],
  "fieldErrors": {},
  "formToken": "d768acdd1961e0b840689fbc0d83200e158730dc93778046ac1a688ecac08f0f"
}
```
- **Response (After IP Change — reached payment processing, card declined/invalid):** `HTTP 400` (`application/json;charset=UTF-8`):
```json
{
  "actionErrors": [
    "Nous avons rencontré des problèmes lors du traitement de votre paiement. Veuillez vous assurer que toutes vos informations sont correctes."
  ],
  "fieldErrors": {},
  "formToken": "da9e479e24f59fc798aff6bf1e61ecd74b1da468fecc2afa188c82ee7206d3fc"
}
```

### 2.5 Client Error Reporting (on HTTP 400)
- **Endpoint:** `POST https://fr.ixl.com/reporterror/js`
- **Response:** `HTTP 200`
