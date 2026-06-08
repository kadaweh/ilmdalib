# 🕌 ilmdalib – Islamic eLearning Platform

A full-featured, multi-role Islamic eLearning platform with **Admin**, **Teacher**, **Student**, and **Parent** portals — including **Gmail sign-in**, **Stripe payments**, quizzes, progress tracking, and more.

---

## 📁 Files in This Project

| File | Description |
|------|-------------|
| `index.html` | Landing page + Gmail/email sign-up & sign-in |
| `admin.html` | Admin dashboard — full CRUD rights |
| `teacher.html` | Teacher portal — assignments, grading, progress |
| `student.html` | Student portal — courses, quizzes, XP, payments |
| `parent.html` | Parent portal — child progress + **Stripe payments** |

---

## 🚀 Deploy to GitHub Pages (Step by Step)

### Step 1 — Create a GitHub Account
Go to [https://github.com](https://github.com) and sign up using `kaled.abdiadaweh1@gmail.com` (or sign in if you already have one).

### Step 2 — Create a New Repository
1. Click the **+** button → **New repository**
2. Name it: `ilmdalib`
3. Set visibility to **Public**
4. ✅ Check **"Add a README file"**
5. Click **Create repository**

### Step 3 — Upload Your Files
1. In your new repo, click **"Add file"** → **"Upload files"**
2. Drag and drop ALL 5 HTML files:
   - `index.html`
   - `admin.html`
   - `teacher.html`
   - `student.html`
   - `parent.html`
3. Scroll down → click **"Commit changes"**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** tab in your repo
2. Click **Pages** in the left sidebar
3. Under **Source** → select **"Deploy from a branch"**
4. Branch: **main** · Folder: **/ (root)**
5. Click **Save**

### Step 5 — Your Site is Live! 🎉
After 1–2 minutes, your site will be at:
```
https://kaled.abdiadaweh1@gmail.com.github.io/ilmdalib/
```
*(Replace spaces with your actual GitHub username)*

> Example: if your GitHub username is `kaled-ilm`, your URL is:
> `https://kaled-ilm.github.io/ilmdalib/`

---

## 🔑 Demo Accounts (for testing)

| Role | Email | Password |
|------|-------|----------|
| 🛡️ Admin | `admin@ilmdalib.com` | `admin123` |
| 👨‍🏫 Teacher | `omar@ilmdalib.com` | `teacher123` |
| 🎓 Student | `amira@ilmdalib.com` | `student123` |
| 👨‍👩‍👧 Parent | `sarah@ilmdalib.com` | `parent123` |

---

## 🔐 Connect Gmail Sign-In (Firebase)

To enable real **"Sign in with Gmail"**:

1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"** → name it `ilmdalib`
3. Go to **Authentication** → **Sign-in method** → Enable **Google**
4. Go to **Project Settings** → **Your apps** → click **"Web"** (</>)
5. Copy the config object, which looks like:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "ilmdalib.firebaseapp.com",
  projectId: "ilmdalib",
  ...
};
```
6. In `index.html`, find the line:
```javascript
apiKey: "AIzaSyDEMO_REPLACE_WITH_YOUR_KEY",
```
7. Replace the entire `firebaseConfig` block with your real config
8. In Firebase → Authentication → **Authorized domains** → add your GitHub Pages domain

---

## 💳 Connect Stripe Payments

To enable real **credit card payments**:

1. Go to [https://stripe.com](https://stripe.com) and create a free account
2. In the Stripe Dashboard → **Developers** → **API Keys**
3. Copy your **Publishable Key** (starts with `pk_test_` or `pk_live_`)
4. In `student.html`, find:
```javascript
stripeInstance = Stripe('pk_test_51DEMO_REPLACE_WITH_YOUR_PUBLISHABLE_KEY');
```
5. In `parent.html`, find:
```javascript
stripeInstance = Stripe('pk_test_51DEMO_REPLACE_WITH_YOUR_STRIPE_PUBLISHABLE_KEY');
```
6. Replace both with your real key:
```javascript
stripeInstance = Stripe('pk_test_YOUR_ACTUAL_KEY_HERE');
```

> ⚠️ **Note:** For production, you'll need a server to create Stripe Payment Intents. The current demo simulates success for testing. Use [Stripe's free test cards](https://stripe.com/docs/testing) like `4242 4242 4242 4242`.

---

## ✨ Features

### 🛡️ Admin
- Create/edit/delete all users, courses, assignments
- View all payments and transactions
- Platform-wide analytics with charts
- Settings for Stripe & Firebase keys

### 👨‍🏫 Teacher
- View all assigned students and their progress
- Create assignments with due dates and point values
- Grade submissions with score + written feedback
- View per-student progress reports
- Message parents directly

### 🎓 Student
- Browse all courses and enroll (free or paid via Stripe)
- Interactive quizzes with timer, XP, and confetti
- 12 Islamic studies quizzes (Aqeedah, Quran, Fiqh, Seerah, Arabic)
- XP system, awards, and leaderboard
- Submit assignments
- Payment history

### 👨‍👩‍👧 Parent
- View real-time progress for all children
- Enroll children in courses and pay via **Stripe**
- Full transaction history with receipts
- Subscription plans (Free / $29 Pro / $49 Family)
- Message teachers directly

---

## 🏗️ Tech Stack

- Pure HTML, CSS, JavaScript (no framework needed)
- Firebase Auth (Google sign-in)
- Stripe.js (payments)
- localStorage (data persistence — no backend needed)

---

## 📞 Support

Built for **kaled.abdiadaweh1@gmail.com**  
Platform: **ilmdalib** Islamic eLearning

---

*May Allah bless your students and make this a source of ongoing charity (Sadaqah Jariyah). 🤲*

---

## ✨ AI Tutor (Ustadh AI)

The student page includes an AI tutor powered by Claude that answers Islamic-studies questions (Quran, Tajweed, Arabic, Fiqh, Seerah, and more). It's always available so students can keep learning even when no assignment is due.

**Important — making the live AI work on your deployed site:**
- Inside the Claude preview the AI replies live automatically.
- On a static GitHub Pages site there is no server to securely hold an API key, so the tutor falls back to built-in answers for common topics (Tajweed, the 5 Pillars, Wudu, duas, Arabic words, Seerah).
- To enable the **full live AI** on your own site, add a small serverless proxy (e.g. a Cloudflare Worker, Vercel/Netlify function) that holds your Anthropic API key and forwards requests to `https://api.anthropic.com/v1/messages`. Then point the tutor's `fetch(...)` URL in `student.html` at your proxy. Never put your API key directly in the HTML.

## 🎨 Theme
The platform uses a dark, elegant **plum + gold** design across all pages.
