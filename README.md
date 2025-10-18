# SecretVault 🔒

## Overview
SecretVault ek private secret-sharing app hai jahan users Google ke zariye **sign in** kar sakte hain ya **email/password** se register kar sakte hain.  
Login ke baad user apna **secret likh sakta hai**, jo sirf usi ko nazar aata hai.  
App secure, minimal aur privacy-focused hai.

---

## ✨ Features
- Google OAuth 2.0 login
- Email + password authentication (bcrypt)
- User-specific secrets (private visibility)
- Create / Read / Update / change secrets
- Secure session or JWT auth
- Logout and account deletion
- Encrypted storage for secrets

---

## 🧠 Tech Stack
- **Backend:** Node.js + Express  
- **Auth:** Google OAuth 2.0 + Local strategy (Passport.js)  
- **Database:** PostgreSQL  
- **ORM:** Prisma  
- **Frontend:** React / Next.js  
- **Deployment:** Render / Vercel  
- **Encryption:** AES-256-GCM (optional, configurable)

---

## 🧩 Architecture
Frontend ↔ Backend API ↔ Database  
Auth handled via Google OAuth + email/password strategy.  
Secrets are encrypted before saving and only visible to their owner.

---

## 🚀 Quick Start

### 1. Clone repo
```bash
git clone https://github.com/yourusername/secretvault.git
cd secretvault
