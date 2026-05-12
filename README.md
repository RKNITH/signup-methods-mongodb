# 🔐 Complete Authentication System Guide
### All Signup & Login Methods — JavaScript & TypeScript — MongoDB Storage

---

## 📚 Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
2. [MongoDB Setup & Connection](#2-mongodb-setup--connection)
3. [Project Structure](#3-project-structure)
4. [Dependencies](#4-dependencies)
5. [Environment Variables](#5-environment-variables)
6. [Authentication Method 1 — Email & Password](#6-authentication-method-1--email--password)
7. [Authentication Method 2 — Phone & OTP (SMS)](#7-authentication-method-2--phone--otp-sms)
8. [Authentication Method 3 — Google OAuth 2.0](#8-authentication-method-3--google-oauth-20)
9. [Authentication Method 4 — GitHub OAuth](#9-authentication-method-4--github-oauth)
10. [Authentication Method 5 — Facebook OAuth](#10-authentication-method-5--facebook-oauth)
11. [Authentication Method 6 — Magic Link (Passwordless Email)](#11-authentication-method-6--magic-link-passwordless-email)
12. [Authentication Method 7 — JWT Token Auth](#12-authentication-method-7--jwt-token-auth)
13. [Authentication Method 8 — Session-Based Auth](#13-authentication-method-8--session-based-auth)
14. [Authentication Method 9 — Two-Factor Authentication (2FA/TOTP)](#14-authentication-method-9--two-factor-authentication-2fatotp)
15. [Authentication Method 10 — Biometric / WebAuthn (Passkeys)](#15-authentication-method-10--biometric--webauthn-passkeys)
16. [Authentication Method 11 — SSO (SAML)](#16-authentication-method-11--sso-saml)
17. [Authentication Method 12 — API Key Auth](#17-authentication-method-12--api-key-auth)
18. [TypeScript Version — Full Typed Implementation](#18-typescript-version--full-typed-implementation)
19. [Middleware — Auth Guards](#19-middleware--auth-guards)
20. [Security Best Practices](#20-security-best-practices)
21. [Error Handling Patterns](#21-error-handling-patterns)
22. [Testing Auth Endpoints](#22-testing-auth-endpoints)
23. [Comparison Table — All Methods](#23-comparison-table--all-methods)

---

## 1. Overview & Architecture

### What is Authentication?
Authentication (AuthN) is the process of **verifying who a user is**. Authorization (AuthZ) is deciding **what they can do**. This guide covers the AuthN layer only.

### Common Auth Flow
```
Client ──► Server: "Here are my credentials"
Server ──► MongoDB: "Verify/store this user"
MongoDB ──► Server: "Here's the user record"
Server ──► Client: "Here's a token/session to use"
Client ──► Server: "Here's my token for future requests"
```

### Tech Stack Used
| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB (via Mongoose) |
| Password Hash | bcryptjs |
| Tokens | jsonwebtoken |
| Sessions | express-session + connect-mongo |
| OTP | speakeasy, twilio |
| OAuth | passport.js |
| Email | nodemailer |
| 2FA | speakeasy |
| WebAuthn | @simplewebauthn/server |

---

## 2. MongoDB Setup & Connection

### Theory
MongoDB is a NoSQL document database. In auth systems, each user is stored as a **document** in a `users` collection. Mongoose provides schema validation and ODM (Object Data Modeling) on top of MongoDB.

### JavaScript Version — `db.js`
```javascript
// db.js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`❌ MongoDB Error: ${error.message}`);
    process.exit(1);
  }
};

// Handle connection events
mongoose.connection.on('disconnected', () => {
  console.warn('⚠️  MongoDB disconnected. Attempting to reconnect...');
});

mongoose.connection.on('reconnected', () => {
  console.log('✅ MongoDB reconnected');
});

module.exports = connectDB;
```

### TypeScript Version — `db.ts`
```typescript
// db.ts
import mongoose from 'mongoose';

const connectDB = async (): Promise<void> => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI as string);
    console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    if (error instanceof Error) {
      console.error(`❌ MongoDB Error: ${error.message}`);
    }
    process.exit(1);
  }
};

export default connectDB;
```

---

## 3. Project Structure

```
auth-system/
│
├── javascript/
│   ├── server.js              ← Express app entry
│   ├── db.js                  ← MongoDB connection
│   ├── models/
│   │   └── User.js            ← Mongoose User model
│   ├── routes/
│   │   ├── emailAuth.js
│   │   ├── oauthRoutes.js
│   │   ├── otpRoutes.js
│   │   ├── magicLinkRoutes.js
│   │   ├── jwtRoutes.js
│   │   ├── sessionRoutes.js
│   │   ├── totpRoutes.js
│   │   ├── webauthnRoutes.js
│   │   └── apiKeyRoutes.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   └── utils/
│       ├── sendEmail.js
│       └── generateToken.js
│
├── typescript/
│   ├── src/
│   │   ├── server.ts
│   │   ├── db.ts
│   │   ├── models/
│   │   │   └── User.ts
│   │   ├── types/
│   │   │   └── auth.types.ts
│   │   ├── routes/
│   │   │   └── (same structure as JS)
│   │   ├── middleware/
│   │   │   └── authMiddleware.ts
│   │   └── utils/
│   │       └── (same structure as JS)
│   ├── tsconfig.json
│   └── package.json
│
├── .env
└── README.md
```

---

## 4. Dependencies

### JavaScript `package.json`
```json
{
  "name": "auth-system-js",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "passport": "^0.7.0",
    "passport-google-oauth20": "^2.0.0",
    "passport-github2": "^0.1.12",
    "passport-facebook": "^3.0.0",
    "express-session": "^1.17.3",
    "connect-mongo": "^5.1.0",
    "nodemailer": "^6.9.7",
    "twilio": "^4.19.0",
    "speakeasy": "^2.0.0",
    "qrcode": "^1.5.3",
    "crypto": "^1.0.1",
    "dotenv": "^16.3.1",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.1.5",
    "@simplewebauthn/server": "^9.0.0",
    "uuid": "^9.0.1"
  }
}
```

### TypeScript Additional Dev Dependencies
```json
{
  "devDependencies": {
    "typescript": "^5.3.2",
    "ts-node": "^10.9.2",
    "nodemon": "^3.0.2",
    "@types/express": "^4.17.21",
    "@types/node": "^20.10.0",
    "@types/bcryptjs": "^2.4.6",
    "@types/jsonwebtoken": "^9.0.5",
    "@types/passport": "^1.0.16",
    "@types/passport-google-oauth20": "^2.0.14",
    "@types/passport-github2": "^1.2.9",
    "@types/passport-facebook": "^3.0.3",
    "@types/express-session": "^1.17.10",
    "@types/nodemailer": "^6.4.14",
    "@types/speakeasy": "^2.0.10",
    "@types/qrcode": "^1.5.5",
    "@types/uuid": "^9.0.7",
    "@types/cors": "^2.8.17"
  }
}
```

### Install Commands
```bash
# JavaScript
npm install express mongoose bcryptjs jsonwebtoken passport \
  passport-google-oauth20 passport-github2 passport-facebook \
  express-session connect-mongo nodemailer twilio speakeasy \
  qrcode dotenv cors helmet express-rate-limit @simplewebauthn/server uuid

# TypeScript (additional)
npm install -D typescript ts-node nodemon @types/express @types/node \
  @types/bcryptjs @types/jsonwebtoken @types/passport \
  @types/passport-google-oauth20 @types/express-session \
  @types/nodemailer @types/speakeasy @types/qrcode @types/uuid @types/cors
```

---

## 5. Environment Variables

### `.env` file
```env
# Server
PORT=5000
NODE_ENV=development

# MongoDB
MONGO_URI=mongodb://localhost:27017/authdb
# OR Atlas:
# MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/authdb

# JWT
JWT_SECRET=your_very_long_secret_key_here_min_32_chars
JWT_EXPIRES_IN=7d
JWT_REFRESH_SECRET=another_long_secret_for_refresh_tokens
JWT_REFRESH_EXPIRES_IN=30d

# Session
SESSION_SECRET=session_secret_key_here

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/auth/google/callback

# GitHub OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GITHUB_CALLBACK_URL=http://localhost:5000/auth/github/callback

# Facebook OAuth
FACEBOOK_APP_ID=your_facebook_app_id
FACEBOOK_APP_SECRET=your_facebook_app_secret
FACEBOOK_CALLBACK_URL=http://localhost:5000/auth/facebook/callback

# Email (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password

# Twilio (OTP)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890

# Client URL
CLIENT_URL=http://localhost:3000
```

---

## 6. Authentication Method 1 — Email & Password

### Theory
The most traditional method. Users register with an email and password. The password is **never stored in plaintext** — it is hashed using `bcrypt` (which adds a random "salt" to prevent rainbow table attacks). On login, the submitted password is compared against the stored hash.

**bcrypt work factor:** `saltRounds = 12` means 2^12 = 4096 hashing iterations — slow by design to resist brute-force.

### User Model (JavaScript) — `models/User.js`
```javascript
// models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const UserSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    maxlength: [50, 'Name cannot exceed 50 characters']
  },
  email: {
    type: String,
    required: false,
    unique: true,
    sparse: true,   // allows multiple null values
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, 'Invalid email format']
  },
  password: {
    type: String,
    minlength: [8, 'Password must be at least 8 characters'],
    select: false   // Never returned in queries by default
  },
  phone: {
    type: String,
    unique: true,
    sparse: true
  },
  isVerified: {
    type: Boolean,
    default: false
  },
  verificationToken: String,
  verificationTokenExpiry: Date,
  resetPasswordToken: String,
  resetPasswordExpiry: Date,
  
  // OAuth providers
  googleId: { type: String, sparse: true },
  githubId: { type: String, sparse: true },
  facebookId: { type: String, sparse: true },
  
  // OTP
  otp: String,
  otpExpiry: Date,
  
  // 2FA
  twoFactorSecret: String,
  twoFactorEnabled: { type: Boolean, default: false },
  
  // Magic Link
  magicLinkToken: String,
  magicLinkExpiry: Date,
  
  // API Key
  apiKey: { type: String, unique: true, sparse: true },
  
  // WebAuthn
  webauthnCredentials: [{
    credentialID: Buffer,
    credentialPublicKey: Buffer,
    counter: Number,
    transports: [String]
  }],
  
  // Sessions
  refreshTokens: [String],
  
  // Metadata
  loginCount: { type: Number, default: 0 },
  lastLoginAt: Date,
  lastLoginIP: String,
  avatar: String,
  role: {
    type: String,
    enum: ['user', 'admin', 'moderator'],
    default: 'user'
  }
}, {
  timestamps: true   // adds createdAt, updatedAt
});

// ─── Pre-save hook: hash password before saving ─────────────────────────────
UserSchema.pre('save', async function (next) {
  // Only hash if password field was modified
  if (!this.isModified('password') || !this.password) return next();
  
  const salt = await bcrypt.genSalt(12);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// ─── Instance method: compare password ──────────────────────────────────────
UserSchema.methods.comparePassword = async function (candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

// ─── Instance method: public profile (no sensitive fields) ──────────────────
UserSchema.methods.toPublicJSON = function () {
  return {
    id: this._id,
    name: this.name,
    email: this.email,
    role: this.role,
    isVerified: this.isVerified,
    avatar: this.avatar,
    createdAt: this.createdAt
  };
};

module.exports = mongoose.model('User', UserSchema);
```

### Email/Password Routes (JavaScript) — `routes/emailAuth.js`
```javascript
// routes/emailAuth.js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');
const User = require('../models/User');
const { generateAccessToken, generateRefreshToken } = require('../utils/generateToken');
const { sendVerificationEmail, sendPasswordResetEmail } = require('../utils/sendEmail');

// ─── SIGNUP ─────────────────────────────────────────────────────────────────
/**
 * POST /auth/signup
 * Body: { name, email, password }
 * 
 * Flow:
 *  1. Check email not already registered
 *  2. Create user (password hashed by pre-save hook)
 *  3. Generate email verification token
 *  4. Send verification email
 *  5. Return success (don't log in yet — require email verification)
 */
router.post('/signup', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    
    // Validate input
    if (!name || !email || !password) {
      return res.status(400).json({ success: false, message: 'All fields are required' });
    }
    if (password.length < 8) {
      return res.status(400).json({ success: false, message: 'Password must be at least 8 characters' });
    }
    
    // Check if email already exists
    const existingUser = await User.findOne({ email: email.toLowerCase() });
    if (existingUser) {
      return res.status(409).json({ success: false, message: 'Email already registered' });
    }
    
    // Generate email verification token
    const verificationToken = crypto.randomBytes(32).toString('hex');
    const verificationTokenExpiry = new Date(Date.now() + 24 * 60 * 60 * 1000); // 24 hours
    
    // Create user (password is auto-hashed by Mongoose pre-save hook)
    const user = await User.create({
      name,
      email: email.toLowerCase(),
      password,
      verificationToken,
      verificationTokenExpiry
    });
    
    // Send verification email
    await sendVerificationEmail(user.email, verificationToken);
    
    res.status(201).json({
      success: true,
      message: 'Account created. Please verify your email.',
      userId: user._id
    });
    
  } catch (error) {
    console.error('Signup error:', error);
    res.status(500).json({ success: false, message: 'Server error during signup' });
  }
});

// ─── VERIFY EMAIL ────────────────────────────────────────────────────────────
/**
 * GET /auth/verify-email/:token
 * 
 * Flow:
 *  1. Find user with matching token that hasn't expired
 *  2. Mark user as verified
 *  3. Clear token
 */
router.get('/verify-email/:token', async (req, res) => {
  try {
    const { token } = req.params;
    
    const user = await User.findOne({
      verificationToken: token,
      verificationTokenExpiry: { $gt: new Date() }  // Token not expired
    });
    
    if (!user) {
      return res.status(400).json({ success: false, message: 'Invalid or expired verification token' });
    }
    
    user.isVerified = true;
    user.verificationToken = undefined;
    user.verificationTokenExpiry = undefined;
    await user.save();
    
    res.json({ success: true, message: 'Email verified successfully. You can now log in.' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

// ─── LOGIN ───────────────────────────────────────────────────────────────────
/**
 * POST /auth/login
 * Body: { email, password }
 * 
 * Flow:
 *  1. Find user by email (include password with .select('+password'))
 *  2. Check user exists
 *  3. Check email is verified
 *  4. Compare password with bcrypt
 *  5. Generate JWT access + refresh tokens
 *  6. Store refresh token in DB
 *  7. Set refresh token as HttpOnly cookie
 *  8. Return access token in response body
 */
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      return res.status(400).json({ success: false, message: 'Email and password required' });
    }
    
    // Find user and explicitly select password (it's set to select: false)
    const user = await User.findOne({ email: email.toLowerCase() }).select('+password');
    
    if (!user || !user.password) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    if (!user.isVerified) {
      return res.status(403).json({ success: false, message: 'Please verify your email first' });
    }
    
    // Compare password
    const isMatch = await user.comparePassword(password);
    if (!isMatch) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    // Generate tokens
    const accessToken = generateAccessToken(user._id);
    const refreshToken = generateRefreshToken(user._id);
    
    // Save refresh token to DB (allows revocation)
    user.refreshTokens.push(refreshToken);
    user.loginCount += 1;
    user.lastLoginAt = new Date();
    user.lastLoginIP = req.ip;
    await user.save();
    
    // Set refresh token as secure HttpOnly cookie
    res.cookie('refreshToken', refreshToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 30 * 24 * 60 * 60 * 1000  // 30 days
    });
    
    res.json({
      success: true,
      accessToken,
      user: user.toPublicJSON()
    });
    
  } catch (error) {
    console.error('Login error:', error);
    res.status(500).json({ success: false, message: 'Server error during login' });
  }
});

// ─── FORGOT PASSWORD ─────────────────────────────────────────────────────────
/**
 * POST /auth/forgot-password
 * Body: { email }
 */
router.post('/forgot-password', async (req, res) => {
  try {
    const { email } = req.body;
    const user = await User.findOne({ email: email.toLowerCase() });
    
    // Always return success to prevent email enumeration
    if (!user) {
      return res.json({ success: true, message: 'If that email exists, a reset link was sent.' });
    }
    
    const resetToken = crypto.randomBytes(32).toString('hex');
    user.resetPasswordToken = crypto.createHash('sha256').update(resetToken).digest('hex');
    user.resetPasswordExpiry = new Date(Date.now() + 60 * 60 * 1000); // 1 hour
    await user.save();
    
    await sendPasswordResetEmail(user.email, resetToken);
    
    res.json({ success: true, message: 'If that email exists, a reset link was sent.' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

// ─── RESET PASSWORD ──────────────────────────────────────────────────────────
/**
 * POST /auth/reset-password/:token
 * Body: { newPassword }
 */
router.post('/reset-password/:token', async (req, res) => {
  try {
    const { token } = req.params;
    const { newPassword } = req.body;
    
    // Hash the token to match stored hash
    const hashedToken = crypto.createHash('sha256').update(token).digest('hex');
    
    const user = await User.findOne({
      resetPasswordToken: hashedToken,
      resetPasswordExpiry: { $gt: new Date() }
    });
    
    if (!user) {
      return res.status(400).json({ success: false, message: 'Invalid or expired reset token' });
    }
    
    user.password = newPassword;  // Will be hashed by pre-save hook
    user.resetPasswordToken = undefined;
    user.resetPasswordExpiry = undefined;
    user.refreshTokens = [];  // Invalidate all existing sessions
    await user.save();
    
    res.json({ success: true, message: 'Password reset successful. Please log in.' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

// ─── LOGOUT ──────────────────────────────────────────────────────────────────
/**
 * POST /auth/logout
 * 
 * Removes the refresh token from DB and clears cookie
 */
router.post('/logout', async (req, res) => {
  try {
    const { refreshToken } = req.cookies;
    
    if (refreshToken) {
      // Remove this specific refresh token from DB
      await User.updateOne(
        { refreshTokens: refreshToken },
        { $pull: { refreshTokens: refreshToken } }
      );
    }
    
    res.clearCookie('refreshToken');
    res.json({ success: true, message: 'Logged out successfully' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

module.exports = router;
```

### Token Utility (JavaScript) — `utils/generateToken.js`
```javascript
// utils/generateToken.js
const jwt = require('jsonwebtoken');

const generateAccessToken = (userId) => {
  return jwt.sign(
    { id: userId, type: 'access' },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRES_IN || '15m' }
  );
};

const generateRefreshToken = (userId) => {
  return jwt.sign(
    { id: userId, type: 'refresh' },
    process.env.JWT_REFRESH_SECRET,
    { expiresIn: process.env.JWT_REFRESH_EXPIRES_IN || '30d' }
  );
};

module.exports = { generateAccessToken, generateRefreshToken };
```

### Email Utility (JavaScript) — `utils/sendEmail.js`
```javascript
// utils/sendEmail.js
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  host: process.env.EMAIL_HOST,
  port: process.env.EMAIL_PORT,
  secure: false,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS
  }
});

const sendVerificationEmail = async (email, token) => {
  const url = `${process.env.CLIENT_URL}/verify-email/${token}`;
  
  await transporter.sendMail({
    from: `"Auth System" <${process.env.EMAIL_USER}>`,
    to: email,
    subject: 'Verify Your Email Address',
    html: `
      <h2>Welcome!</h2>
      <p>Click the button below to verify your email address.</p>
      <a href="${url}" style="
        background: #4F46E5; color: white; padding: 12px 24px;
        border-radius: 6px; text-decoration: none; display: inline-block;
      ">Verify Email</a>
      <p>This link expires in 24 hours.</p>
      <p>If you didn't create an account, ignore this email.</p>
    `
  });
};

const sendPasswordResetEmail = async (email, token) => {
  const url = `${process.env.CLIENT_URL}/reset-password/${token}`;
  
  await transporter.sendMail({
    from: `"Auth System" <${process.env.EMAIL_USER}>`,
    to: email,
    subject: 'Password Reset Request',
    html: `
      <h2>Password Reset</h2>
      <p>You requested a password reset. Click below to set a new password.</p>
      <a href="${url}" style="
        background: #DC2626; color: white; padding: 12px 24px;
        border-radius: 6px; text-decoration: none; display: inline-block;
      ">Reset Password</a>
      <p>This link expires in 1 hour.</p>
      <p>If you didn't request this, ignore this email. Your password won't change.</p>
    `
  });
};

const sendMagicLink = async (email, token) => {
  const url = `${process.env.CLIENT_URL}/magic-auth/${token}`;
  
  await transporter.sendMail({
    from: `"Auth System" <${process.env.EMAIL_USER}>`,
    to: email,
    subject: 'Your Login Link',
    html: `
      <h2>Log In to Your Account</h2>
      <p>Click the button below to log in. This link expires in 15 minutes.</p>
      <a href="${url}" style="
        background: #059669; color: white; padding: 12px 24px;
        border-radius: 6px; text-decoration: none; display: inline-block;
      ">Log In Securely</a>
      <p>If you didn't request this, ignore this email.</p>
    `
  });
};

module.exports = { sendVerificationEmail, sendPasswordResetEmail, sendMagicLink };
```

---

## 7. Authentication Method 2 — Phone & OTP (SMS)

### Theory
OTP (One-Time Password) via SMS is widely used in markets where email is less common. Twilio is the industry standard SMS gateway.

**Flow:**
1. User enters phone number
2. Server generates a 6-digit OTP, hashes it, stores it with expiry (5-10 min)
3. OTP sent via Twilio SMS
4. User submits OTP
5. Server verifies OTP hash and expiry
6. User logged in / registered

### Routes (JavaScript) — `routes/otpRoutes.js`
```javascript
// routes/otpRoutes.js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');
const twilio = require('twilio');
const User = require('../models/User');
const { generateAccessToken } = require('../utils/generateToken');

const twilioClient = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
);

// Helper: generate 6-digit OTP
const generateOTP = () => Math.floor(100000 + Math.random() * 900000).toString();

// Helper: hash OTP for storage (don't store raw OTP)
const hashOTP = (otp) => crypto.createHash('sha256').update(otp).digest('hex');

// ─── SEND OTP ─────────────────────────────────────────────────────────────────
/**
 * POST /auth/phone/send-otp
 * Body: { phone }  ← format: +919876543210
 */
router.post('/send-otp', async (req, res) => {
  try {
    const { phone } = req.body;
    
    if (!phone || !/^\+[1-9]\d{7,14}$/.test(phone)) {
      return res.status(400).json({ success: false, message: 'Valid phone number required (e.g. +919876543210)' });
    }
    
    // Rate limit: check if OTP was sent in last 60 seconds
    const existingUser = await User.findOne({ phone });
    if (existingUser?.otpExpiry && existingUser.otpExpiry > new Date(Date.now() - 60 * 1000)) {
      return res.status(429).json({ success: false, message: 'OTP already sent. Wait 60 seconds before requesting again.' });
    }
    
    const otp = generateOTP();
    const otpHash = hashOTP(otp);
    const otpExpiry = new Date(Date.now() + 10 * 60 * 1000); // 10 minutes
    
    // Upsert user with phone
    await User.findOneAndUpdate(
      { phone },
      { 
        phone,
        otp: otpHash,
        otpExpiry,
        $setOnInsert: { name: 'User', isVerified: false }
      },
      { upsert: true, new: true }
    );
    
    // Send OTP via Twilio
    await twilioClient.messages.create({
      body: `Your verification code is: ${otp}. Valid for 10 minutes. Do not share this code.`,
      from: process.env.TWILIO_PHONE_NUMBER,
      to: phone
    });
    
    res.json({ success: true, message: 'OTP sent to your phone number' });
    
  } catch (error) {
    console.error('OTP send error:', error);
    res.status(500).json({ success: false, message: 'Failed to send OTP' });
  }
});

// ─── VERIFY OTP ──────────────────────────────────────────────────────────────
/**
 * POST /auth/phone/verify-otp
 * Body: { phone, otp }
 */
router.post('/verify-otp', async (req, res) => {
  try {
    const { phone, otp } = req.body;
    
    if (!phone || !otp) {
      return res.status(400).json({ success: false, message: 'Phone and OTP required' });
    }
    
    const user = await User.findOne({ phone });
    
    if (!user || !user.otp || !user.otpExpiry) {
      return res.status(400).json({ success: false, message: 'OTP not requested for this number' });
    }
    
    if (user.otpExpiry < new Date()) {
      return res.status(400).json({ success: false, message: 'OTP expired. Request a new one.' });
    }
    
    const otpHash = hashOTP(otp);
    if (user.otp !== otpHash) {
      return res.status(400).json({ success: false, message: 'Invalid OTP' });
    }
    
    // OTP valid — mark verified, clear OTP
    user.isVerified = true;
    user.otp = undefined;
    user.otpExpiry = undefined;
    user.lastLoginAt = new Date();
    await user.save();
    
    const accessToken = generateAccessToken(user._id);
    
    res.json({
      success: true,
      accessToken,
      user: user.toPublicJSON(),
      message: 'Phone verified and logged in'
    });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'OTP verification failed' });
  }
});

module.exports = router;
```

---

## 8. Authentication Method 3 — Google OAuth 2.0

### Theory
OAuth 2.0 allows users to log in using their existing Google account. Your server never sees the user's Google password.

**Flow (Authorization Code):**
1. User clicks "Login with Google"
2. Server redirects to Google's consent screen
3. User approves → Google redirects back with a `code`
4. Server exchanges `code` for `access_token` + `id_token`
5. Server decodes `id_token` to get user info (email, name, picture)
6. Server finds or creates user in MongoDB
7. Server returns JWT to client

### Passport Config + Routes (JavaScript) — `routes/oauthRoutes.js`
```javascript
// routes/oauthRoutes.js
const express = require('express');
const router = express.Router();
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;
const GitHubStrategy = require('passport-github2').Strategy;
const FacebookStrategy = require('passport-facebook').Strategy;
const User = require('../models/User');
const { generateAccessToken } = require('../utils/generateToken');

// ═══════════════════════════════════════════════════════════════
//  GOOGLE STRATEGY
// ═══════════════════════════════════════════════════════════════
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: process.env.GOOGLE_CALLBACK_URL,
  scope: ['profile', 'email']
},
async (accessToken, refreshToken, profile, done) => {
  try {
    const email = profile.emails?.[0]?.value?.toLowerCase();
    const avatar = profile.photos?.[0]?.value;
    
    // Try to find by Google ID first
    let user = await User.findOne({ googleId: profile.id });
    
    if (!user) {
      // Try to find by email (merge accounts)
      user = await User.findOne({ email });
      
      if (user) {
        // Link Google to existing account
        user.googleId = profile.id;
        user.avatar = user.avatar || avatar;
        await user.save();
      } else {
        // Create new user
        user = await User.create({
          googleId: profile.id,
          name: profile.displayName,
          email,
          avatar,
          isVerified: true  // Google already verified the email
        });
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// ═══════════════════════════════════════════════════════════════
//  GITHUB STRATEGY
// ═══════════════════════════════════════════════════════════════
passport.use(new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: process.env.GITHUB_CALLBACK_URL,
  scope: ['user:email']
},
async (accessToken, refreshToken, profile, done) => {
  try {
    const email = profile.emails?.[0]?.value?.toLowerCase();
    
    let user = await User.findOne({ githubId: profile.id });
    
    if (!user) {
      user = await User.findOne({ email });
      if (user) {
        user.githubId = profile.id;
        await user.save();
      } else {
        user = await User.create({
          githubId: profile.id,
          name: profile.displayName || profile.username,
          email,
          avatar: profile.photos?.[0]?.value,
          isVerified: true
        });
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// ═══════════════════════════════════════════════════════════════
//  FACEBOOK STRATEGY
// ═══════════════════════════════════════════════════════════════
passport.use(new FacebookStrategy({
  clientID: process.env.FACEBOOK_APP_ID,
  clientSecret: process.env.FACEBOOK_APP_SECRET,
  callbackURL: process.env.FACEBOOK_CALLBACK_URL,
  profileFields: ['id', 'emails', 'name', 'picture']
},
async (accessToken, refreshToken, profile, done) => {
  try {
    const email = profile.emails?.[0]?.value?.toLowerCase();
    
    let user = await User.findOne({ facebookId: profile.id });
    
    if (!user) {
      user = await User.findOne({ email });
      if (user) {
        user.facebookId = profile.id;
        await user.save();
      } else {
        user = await User.create({
          facebookId: profile.id,
          name: `${profile.name.givenName} ${profile.name.familyName}`,
          email,
          isVerified: true
        });
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// Serialize/Deserialize for session use
passport.serializeUser((user, done) => done(null, user._id));
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user);
  } catch (err) {
    done(err, null);
  }
});

// ─── Helper: redirect with JWT token after OAuth ─────────────────────────────
const handleOAuthSuccess = (req, res) => {
  const token = generateAccessToken(req.user._id);
  // Redirect to frontend with token in URL (frontend stores it)
  res.redirect(`${process.env.CLIENT_URL}/oauth-callback?token=${token}`);
};

// ─── GOOGLE ROUTES ────────────────────────────────────────────────────────────
router.get('/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);

router.get('/google/callback',
  passport.authenticate('google', { session: false, failureRedirect: `${process.env.CLIENT_URL}/login?error=google_failed` }),
  handleOAuthSuccess
);

// ─── GITHUB ROUTES ────────────────────────────────────────────────────────────
router.get('/github',
  passport.authenticate('github', { scope: ['user:email'] })
);

router.get('/github/callback',
  passport.authenticate('github', { session: false, failureRedirect: `${process.env.CLIENT_URL}/login?error=github_failed` }),
  handleOAuthSuccess
);

// ─── FACEBOOK ROUTES ──────────────────────────────────────────────────────────
router.get('/facebook',
  passport.authenticate('facebook', { scope: ['email'] })
);

router.get('/facebook/callback',
  passport.authenticate('facebook', { session: false, failureRedirect: `${process.env.CLIENT_URL}/login?error=facebook_failed` }),
  handleOAuthSuccess
);

module.exports = router;
```

---

## 9. Authentication Method 4 — GitHub OAuth

> Covered in the same `oauthRoutes.js` file above with the `GitHubStrategy`. See Method 3.

---

## 10. Authentication Method 5 — Facebook OAuth

> Covered in the same `oauthRoutes.js` file above with the `FacebookStrategy`. See Method 3.

---

## 11. Authentication Method 6 — Magic Link (Passwordless Email)

### Theory
Magic Links are a passwordless authentication method. Instead of a password, users receive a one-time login link via email. The link contains a secure token that expires quickly (usually 15 minutes).

This is excellent UX for low-frequency-login apps where users forget passwords.

### Routes (JavaScript) — `routes/magicLinkRoutes.js`
```javascript
// routes/magicLinkRoutes.js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');
const User = require('../models/User');
const { sendMagicLink } = require('../utils/sendEmail');
const { generateAccessToken } = require('../utils/generateToken');

// ─── REQUEST MAGIC LINK ───────────────────────────────────────────────────────
/**
 * POST /auth/magic-link/request
 * Body: { email }
 */
router.post('/request', async (req, res) => {
  try {
    const { email } = req.body;
    
    if (!email) {
      return res.status(400).json({ success: false, message: 'Email required' });
    }
    
    // Find or create user
    let user = await User.findOne({ email: email.toLowerCase() });
    if (!user) {
      user = await User.create({
        email: email.toLowerCase(),
        name: email.split('@')[0],  // Temp name from email
        isVerified: false
      });
    }
    
    // Generate magic link token
    const rawToken = crypto.randomBytes(32).toString('hex');
    const hashedToken = crypto.createHash('sha256').update(rawToken).digest('hex');
    
    user.magicLinkToken = hashedToken;
    user.magicLinkExpiry = new Date(Date.now() + 15 * 60 * 1000); // 15 minutes
    await user.save();
    
    // Send email with raw token (we store hash)
    await sendMagicLink(email, rawToken);
    
    res.json({
      success: true,
      message: 'Magic link sent to your email. Valid for 15 minutes.'
    });
    
  } catch (error) {
    console.error('Magic link error:', error);
    res.status(500).json({ success: false, message: 'Failed to send magic link' });
  }
});

// ─── VERIFY MAGIC LINK ────────────────────────────────────────────────────────
/**
 * GET /auth/magic-link/verify/:token
 * 
 * Called when user clicks the link in their email
 */
router.get('/verify/:token', async (req, res) => {
  try {
    const { token } = req.params;
    
    const hashedToken = crypto.createHash('sha256').update(token).digest('hex');
    
    const user = await User.findOne({
      magicLinkToken: hashedToken,
      magicLinkExpiry: { $gt: new Date() }
    });
    
    if (!user) {
      return res.status(400).json({
        success: false,
        message: 'Magic link is invalid or has expired. Request a new one.'
      });
    }
    
    // Mark verified and clear token (single-use)
    user.isVerified = true;
    user.magicLinkToken = undefined;
    user.magicLinkExpiry = undefined;
    user.lastLoginAt = new Date();
    await user.save();
    
    const accessToken = generateAccessToken(user._id);
    
    // Redirect to frontend with token
    res.redirect(`${process.env.CLIENT_URL}/dashboard?token=${accessToken}`);
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Magic link verification failed' });
  }
});

module.exports = router;
```

---

## 12. Authentication Method 7 — JWT Token Auth

### Theory
JWT (JSON Web Token) is a stateless authentication mechanism. A token contains a **header**, **payload** (user data), and **signature**. The server can verify authenticity without database lookup (using the secret).

**Structure:** `header.payload.signature` (base64url encoded)

**Access Token:** Short-lived (15 min). Sent in `Authorization: Bearer <token>` header.
**Refresh Token:** Long-lived (30 days). Stored in HttpOnly cookie. Used to get new access tokens.

### Refresh Token Route — `routes/jwtRoutes.js`
```javascript
// routes/jwtRoutes.js
const express = require('express');
const router = express.Router();
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const { generateAccessToken, generateRefreshToken } = require('../utils/generateToken');

// ─── REFRESH ACCESS TOKEN ─────────────────────────────────────────────────────
/**
 * POST /auth/refresh-token
 * Cookie: refreshToken
 * 
 * Flow:
 *  1. Read refresh token from cookie
 *  2. Verify JWT signature
 *  3. Check token exists in DB (not revoked)
 *  4. Issue new access token
 *  5. Rotate refresh token (optional but recommended)
 */
router.post('/refresh-token', async (req, res) => {
  try {
    const { refreshToken } = req.cookies;
    
    if (!refreshToken) {
      return res.status(401).json({ success: false, message: 'No refresh token provided' });
    }
    
    // Verify JWT signature
    let decoded;
    try {
      decoded = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
    } catch (err) {
      return res.status(401).json({ success: false, message: 'Invalid or expired refresh token' });
    }
    
    // Check token is in DB (allows revocation)
    const user = await User.findOne({
      _id: decoded.id,
      refreshTokens: refreshToken
    });
    
    if (!user) {
      return res.status(401).json({ success: false, message: 'Refresh token revoked' });
    }
    
    // Token rotation: replace old refresh token with new one
    const newRefreshToken = generateRefreshToken(user._id);
    user.refreshTokens = user.refreshTokens.filter(t => t !== refreshToken);
    user.refreshTokens.push(newRefreshToken);
    await user.save();
    
    // Issue new access token
    const newAccessToken = generateAccessToken(user._id);
    
    // Set new refresh token cookie
    res.cookie('refreshToken', newRefreshToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 30 * 24 * 60 * 60 * 1000
    });
    
    res.json({ success: true, accessToken: newAccessToken });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Token refresh failed' });
  }
});

// ─── REVOKE ALL TOKENS (logout all devices) ──────────────────────────────────
router.post('/logout-all', async (req, res) => {
  try {
    const { refreshToken } = req.cookies;
    if (!refreshToken) return res.status(401).json({ success: false, message: 'Not authenticated' });
    
    const decoded = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
    await User.findByIdAndUpdate(decoded.id, { $set: { refreshTokens: [] } });
    
    res.clearCookie('refreshToken');
    res.json({ success: true, message: 'Logged out from all devices' });
  } catch (error) {
    res.status(500).json({ success: false, message: 'Server error' });
  }
});

module.exports = router;
```

---

## 13. Authentication Method 8 — Session-Based Auth

### Theory
Traditional web authentication. After login, server creates a **session** stored in MongoDB (via `connect-mongo`). A session ID cookie is sent to the browser. On every request, the cookie is sent, server looks up the session, and finds the user.

**Difference from JWT:** Sessions are stateful (server holds state). JWTs are stateless (token holds state). Sessions are easier to revoke; JWTs are easier to scale.

### Server Setup + Routes — `routes/sessionRoutes.js`
```javascript
// routes/sessionRoutes.js
const express = require('express');
const router = express.Router();
const session = require('express-session');
const MongoStore = require('connect-mongo');
const bcrypt = require('bcryptjs');
const User = require('../models/User');

// ─── Session middleware (add to server.js, not here) ─────────────────────────
// app.use(session({
//   secret: process.env.SESSION_SECRET,
//   resave: false,
//   saveUninitialized: false,
//   store: MongoStore.create({ mongoUrl: process.env.MONGO_URI }),
//   cookie: {
//     httpOnly: true,
//     secure: process.env.NODE_ENV === 'production',
//     maxAge: 7 * 24 * 60 * 60 * 1000  // 7 days
//   },
//   name: 'sid'  // Don't use default 'connect.sid' name
// }));

// ─── SESSION LOGIN ────────────────────────────────────────────────────────────
router.post('/session/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findOne({ email: email.toLowerCase() }).select('+password');
    if (!user || !await user.comparePassword(password)) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    // Store user ID in session
    req.session.userId = user._id.toString();
    req.session.userRole = user.role;
    
    // Regenerate session ID to prevent session fixation attacks
    req.session.regenerate((err) => {
      if (err) return res.status(500).json({ success: false, message: 'Session error' });
      
      req.session.userId = user._id.toString();
      req.session.save((err) => {
        if (err) return res.status(500).json({ success: false, message: 'Session save error' });
        
        res.json({ success: true, user: user.toPublicJSON() });
      });
    });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Login failed' });
  }
});

// ─── SESSION LOGOUT ───────────────────────────────────────────────────────────
router.post('/session/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) return res.status(500).json({ success: false, message: 'Logout failed' });
    res.clearCookie('sid');
    res.json({ success: true, message: 'Logged out' });
  });
});

// ─── GET CURRENT USER (session) ───────────────────────────────────────────────
router.get('/session/me', async (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({ success: false, message: 'Not authenticated' });
  }
  
  const user = await User.findById(req.session.userId);
  if (!user) {
    req.session.destroy(() => {});
    return res.status(401).json({ success: false, message: 'User not found' });
  }
  
  res.json({ success: true, user: user.toPublicJSON() });
});

module.exports = router;
```

---

## 14. Authentication Method 9 — Two-Factor Authentication (2FA/TOTP)

### Theory
TOTP (Time-based One-Time Password, RFC 6238) uses a **shared secret** between server and authenticator app (Google Authenticator, Authy). Every 30 seconds, both sides compute the same 6-digit code from the secret + current timestamp. No network call needed.

**Libraries:** `speakeasy` generates secrets and verifies TOTP codes. `qrcode` generates the QR code users scan with their authenticator app.

### Routes (JavaScript) — `routes/totpRoutes.js`
```javascript
// routes/totpRoutes.js
const express = require('express');
const router = express.Router();
const speakeasy = require('speakeasy');
const qrcode = require('qrcode');
const User = require('../models/User');
const { protect } = require('../middleware/authMiddleware');
const { generateAccessToken } = require('../utils/generateToken');

// ─── SETUP 2FA (authenticated user enables it) ───────────────────────────────
/**
 * POST /auth/2fa/setup
 * Headers: Authorization: Bearer <token>
 * 
 * Returns: QR code image + backup secret
 */
router.post('/setup', protect, async (req, res) => {
  try {
    const user = await User.findById(req.user.id);
    
    if (user.twoFactorEnabled) {
      return res.status(400).json({ success: false, message: '2FA already enabled' });
    }
    
    // Generate TOTP secret
    const secret = speakeasy.generateSecret({
      name: `AuthApp (${user.email})`,
      issuer: 'AuthSystem',
      length: 32
    });
    
    // Store secret TEMPORARILY (user must verify before it's enabled)
    user.twoFactorSecret = secret.base32;
    await user.save();
    
    // Generate QR code
    const qrCodeUrl = await qrcode.toDataURL(secret.otpauth_url);
    
    res.json({
      success: true,
      qrCode: qrCodeUrl,          // Show this QR to user for scanning
      manualKey: secret.base32,   // Backup manual entry key
      message: 'Scan QR code with your authenticator app, then call /2fa/verify to confirm'
    });
    
  } catch (error) {
    res.status(500).json({ success: false, message: '2FA setup failed' });
  }
});

// ─── VERIFY AND ENABLE 2FA ────────────────────────────────────────────────────
/**
 * POST /auth/2fa/verify-setup
 * Body: { totpCode }
 * 
 * User must submit a valid TOTP code to confirm they set it up correctly
 */
router.post('/verify-setup', protect, async (req, res) => {
  try {
    const { totpCode } = req.body;
    const user = await User.findById(req.user.id);
    
    if (!user.twoFactorSecret) {
      return res.status(400).json({ success: false, message: 'Run /2fa/setup first' });
    }
    
    const isValid = speakeasy.totp.verify({
      secret: user.twoFactorSecret,
      encoding: 'base32',
      token: totpCode,
      window: 2  // Allow 2 time steps (60 seconds) for clock drift
    });
    
    if (!isValid) {
      return res.status(400).json({ success: false, message: 'Invalid TOTP code' });
    }
    
    user.twoFactorEnabled = true;
    await user.save();
    
    res.json({ success: true, message: '2FA successfully enabled!' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: '2FA verification failed' });
  }
});

// ─── LOGIN WITH 2FA ───────────────────────────────────────────────────────────
/**
 * POST /auth/2fa/login
 * Body: { email, password, totpCode }
 * 
 * Combined login + 2FA verification in one step
 */
router.post('/login', async (req, res) => {
  try {
    const { email, password, totpCode } = req.body;
    
    const user = await User.findOne({ email: email.toLowerCase() }).select('+password');
    if (!user || !await user.comparePassword(password)) {
      return res.status(401).json({ success: false, message: 'Invalid credentials' });
    }
    
    if (!user.twoFactorEnabled) {
      // User doesn't have 2FA — log in normally
      const token = generateAccessToken(user._id);
      return res.json({ success: true, accessToken: token, user: user.toPublicJSON() });
    }
    
    // 2FA required
    if (!totpCode) {
      // First step passed — prompt for TOTP
      return res.status(200).json({
        success: false,
        requires2FA: true,
        message: 'Enter your 2FA code from authenticator app'
      });
    }
    
    // Verify TOTP
    const isValid = speakeasy.totp.verify({
      secret: user.twoFactorSecret,
      encoding: 'base32',
      token: totpCode,
      window: 2
    });
    
    if (!isValid) {
      return res.status(401).json({ success: false, message: 'Invalid 2FA code' });
    }
    
    const accessToken = generateAccessToken(user._id);
    res.json({ success: true, accessToken, user: user.toPublicJSON() });
    
  } catch (error) {
    res.status(500).json({ success: false, message: '2FA login failed' });
  }
});

// ─── DISABLE 2FA ──────────────────────────────────────────────────────────────
router.post('/disable', protect, async (req, res) => {
  try {
    const { totpCode } = req.body;
    const user = await User.findById(req.user.id);
    
    if (!user.twoFactorEnabled) {
      return res.status(400).json({ success: false, message: '2FA is not enabled' });
    }
    
    const isValid = speakeasy.totp.verify({
      secret: user.twoFactorSecret,
      encoding: 'base32',
      token: totpCode,
      window: 2
    });
    
    if (!isValid) {
      return res.status(400).json({ success: false, message: 'Invalid code. Cannot disable 2FA.' });
    }
    
    user.twoFactorEnabled = false;
    user.twoFactorSecret = undefined;
    await user.save();
    
    res.json({ success: true, message: '2FA disabled' });
  } catch (error) {
    res.status(500).json({ success: false, message: 'Failed to disable 2FA' });
  }
});

module.exports = router;
```

---

## 15. Authentication Method 10 — Biometric / WebAuthn (Passkeys)

### Theory
WebAuthn (Web Authentication API) allows passwordless login using device biometrics (Face ID, Touch ID, Windows Hello) or hardware keys (YubiKey). The browser generates a cryptographic key pair — **private key stays on device**, public key is sent to the server.

This is the most phishing-resistant method available.

### Routes (JavaScript) — `routes/webauthnRoutes.js`
```javascript
// routes/webauthnRoutes.js
const express = require('express');
const router = express.Router();
const {
  generateRegistrationOptions,
  verifyRegistrationResponse,
  generateAuthenticationOptions,
  verifyAuthenticationResponse
} = require('@simplewebauthn/server');
const User = require('../models/User');
const { protect } = require('../middleware/authMiddleware');
const { generateAccessToken } = require('../utils/generateToken');

const RP_NAME = 'Auth System';
const RP_ID = process.env.NODE_ENV === 'production' ? 'yourdomain.com' : 'localhost';
const ORIGIN = process.env.CLIENT_URL || 'http://localhost:3000';

// In-memory challenge store (use Redis in production)
const challengeStore = new Map();

// ─── BEGIN REGISTRATION ───────────────────────────────────────────────────────
router.post('/register/begin', protect, async (req, res) => {
  try {
    const user = await User.findById(req.user.id);
    
    const existingCredentials = user.webauthnCredentials.map(cred => ({
      id: cred.credentialID,
      type: 'public-key',
      transports: cred.transports
    }));
    
    const options = await generateRegistrationOptions({
      rpName: RP_NAME,
      rpID: RP_ID,
      userID: user._id.toString(),
      userName: user.email,
      userDisplayName: user.name,
      attestationType: 'none',
      excludeCredentials: existingCredentials,
      authenticatorSelection: {
        authenticatorAttachment: 'platform',  // Device biometrics
        userVerification: 'required',
        residentKey: 'preferred'
      }
    });
    
    // Store challenge (associate with user)
    challengeStore.set(user._id.toString(), options.challenge);
    
    res.json({ success: true, options });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'WebAuthn registration failed' });
  }
});

// ─── COMPLETE REGISTRATION ────────────────────────────────────────────────────
router.post('/register/complete', protect, async (req, res) => {
  try {
    const user = await User.findById(req.user.id);
    const expectedChallenge = challengeStore.get(user._id.toString());
    
    if (!expectedChallenge) {
      return res.status(400).json({ success: false, message: 'No pending registration' });
    }
    
    let verification;
    try {
      verification = await verifyRegistrationResponse({
        response: req.body,
        expectedChallenge,
        expectedOrigin: ORIGIN,
        expectedRPID: RP_ID,
        requireUserVerification: true
      });
    } catch (err) {
      return res.status(400).json({ success: false, message: `Verification failed: ${err.message}` });
    }
    
    if (verification.verified && verification.registrationInfo) {
      const { credentialPublicKey, credentialID, counter } = verification.registrationInfo;
      
      user.webauthnCredentials.push({
        credentialID: Buffer.from(credentialID),
        credentialPublicKey: Buffer.from(credentialPublicKey),
        counter,
        transports: req.body.response?.transports || []
      });
      await user.save();
    }
    
    challengeStore.delete(user._id.toString());
    
    res.json({ success: true, message: 'Passkey registered successfully!' });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Registration completion failed' });
  }
});

// ─── BEGIN LOGIN ──────────────────────────────────────────────────────────────
router.post('/login/begin', async (req, res) => {
  try {
    const { email } = req.body;
    const user = await User.findOne({ email: email.toLowerCase() });
    
    if (!user || user.webauthnCredentials.length === 0) {
      return res.status(400).json({ success: false, message: 'No passkey registered for this account' });
    }
    
    const options = await generateAuthenticationOptions({
      rpID: RP_ID,
      allowCredentials: user.webauthnCredentials.map(cred => ({
        id: cred.credentialID,
        type: 'public-key',
        transports: cred.transports
      })),
      userVerification: 'required'
    });
    
    challengeStore.set(email, options.challenge);
    
    res.json({ success: true, options });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Authentication initiation failed' });
  }
});

// ─── COMPLETE LOGIN ───────────────────────────────────────────────────────────
router.post('/login/complete', async (req, res) => {
  try {
    const { email } = req.body;
    const user = await User.findOne({ email: email.toLowerCase() });
    const expectedChallenge = challengeStore.get(email);
    
    if (!user || !expectedChallenge) {
      return res.status(400).json({ success: false, message: 'Invalid state' });
    }
    
    // Find matching credential
    const credentialID = Buffer.from(req.body.id, 'base64url');
    const storedCred = user.webauthnCredentials.find(
      c => Buffer.compare(c.credentialID, credentialID) === 0
    );
    
    if (!storedCred) {
      return res.status(400).json({ success: false, message: 'Unknown credential' });
    }
    
    let verification;
    try {
      verification = await verifyAuthenticationResponse({
        response: req.body,
        expectedChallenge,
        expectedOrigin: ORIGIN,
        expectedRPID: RP_ID,
        authenticator: {
          credentialPublicKey: storedCred.credentialPublicKey,
          credentialID: storedCred.credentialID,
          counter: storedCred.counter
        },
        requireUserVerification: true
      });
    } catch (err) {
      return res.status(401).json({ success: false, message: 'Authentication failed' });
    }
    
    if (verification.verified) {
      // Update counter to prevent replay attacks
      storedCred.counter = verification.authenticationInfo.newCounter;
      await user.save();
    }
    
    challengeStore.delete(email);
    
    const accessToken = generateAccessToken(user._id);
    res.json({ success: true, accessToken, user: user.toPublicJSON() });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Authentication completion failed' });
  }
});

module.exports = router;
```

---

## 16. Authentication Method 11 — SSO (SAML)

### Theory
SAML (Security Assertion Markup Language) is used in enterprise environments for Single Sign-On. A user logs in once to an **Identity Provider** (IdP) like Okta, Microsoft Azure AD, or Google Workspace, and gets access to multiple **Service Providers** (your app = SP) without logging in again.

### Install
```bash
npm install @node-saml/passport-saml
```

### Configuration Sketch (JavaScript)
```javascript
// routes/samlRoutes.js
const express = require('express');
const router = express.Router();
const passport = require('passport');
const { Strategy: SamlStrategy } = require('@node-saml/passport-saml');
const User = require('../models/User');
const { generateAccessToken } = require('../utils/generateToken');

passport.use('saml', new SamlStrategy({
  issuer: 'your-app-entity-id',
  callbackUrl: `${process.env.CLIENT_URL}/auth/saml/callback`,
  entryPoint: process.env.SAML_ENTRY_POINT,    // IdP SSO URL
  cert: process.env.SAML_CERT,                 // IdP certificate
  // Optional: sign requests
  privateKey: process.env.SAML_PRIVATE_KEY,
  signatureAlgorithm: 'sha256',
  identifierFormat: null
},
async (profile, done) => {
  try {
    const email = profile.email || profile.nameID;
    
    let user = await User.findOne({ email: email.toLowerCase() });
    if (!user) {
      user = await User.create({
        email: email.toLowerCase(),
        name: `${profile.firstName || ''} ${profile.lastName || ''}`.trim() || email,
        isVerified: true
      });
    }
    
    return done(null, user);
  } catch (err) {
    return done(err, null);
  }
}));

// Initiate SSO
router.get('/saml/login',
  passport.authenticate('saml', { failureRedirect: '/login', session: false })
);

// Handle IdP callback
router.post('/saml/callback',
  passport.authenticate('saml', { failureRedirect: '/login', session: false }),
  (req, res) => {
    const token = generateAccessToken(req.user._id);
    res.redirect(`${process.env.CLIENT_URL}/dashboard?token=${token}`);
  }
);

// SP Metadata (share with IdP for configuration)
router.get('/saml/metadata', (req, res) => {
  res.type('application/xml');
  res.send(/* your SP metadata XML */);
});

module.exports = router;
```

---

## 17. Authentication Method 12 — API Key Auth

### Theory
API Keys are long-lived tokens used by machines/bots to authenticate with an API. They are not meant for browser-based user auth. Typically used for server-to-server or developer integrations.

**Best Practices:**
- Hash the API key before storing (show raw key to user only once)
- Prefix the key for identification (`authsys_sk_...`)
- Allow multiple keys per user (different environments)
- Support key revocation

### Routes (JavaScript) — `routes/apiKeyRoutes.js`
```javascript
// routes/apiKeyRoutes.js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');
const { v4: uuidv4 } = require('uuid');
const User = require('../models/User');
const { protect } = require('../middleware/authMiddleware');

// Helper: generate API key
const generateApiKey = () => {
  const prefix = 'authsys_sk_';
  const random = crypto.randomBytes(32).toString('hex');
  return `${prefix}${random}`;
};

// Helper: hash API key for storage
const hashApiKey = (key) => crypto.createHash('sha256').update(key).digest('hex');

// ─── GENERATE NEW API KEY ─────────────────────────────────────────────────────
/**
 * POST /auth/api-key/generate
 * Requires: JWT auth (user must be logged in)
 */
router.post('/generate', protect, async (req, res) => {
  try {
    const apiKey = generateApiKey();
    const hashedKey = hashApiKey(apiKey);
    
    const user = await User.findByIdAndUpdate(
      req.user.id,
      { apiKey: hashedKey },
      { new: true }
    );
    
    res.json({
      success: true,
      apiKey,  // Show to user ONCE — never stored in plaintext
      message: 'Save this API key — it will NOT be shown again!'
    });
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Failed to generate API key' });
  }
});

// ─── API KEY MIDDLEWARE ───────────────────────────────────────────────────────
const authenticateApiKey = async (req, res, next) => {
  const apiKey = req.headers['x-api-key'] || req.query.api_key;
  
  if (!apiKey) {
    return res.status(401).json({ success: false, message: 'API key required (x-api-key header)' });
  }
  
  const hashedKey = hashApiKey(apiKey);
  const user = await User.findOne({ apiKey: hashedKey });
  
  if (!user) {
    return res.status(401).json({ success: false, message: 'Invalid API key' });
  }
  
  req.user = user;
  next();
};

// ─── REVOKE API KEY ───────────────────────────────────────────────────────────
router.delete('/revoke', protect, async (req, res) => {
  await User.findByIdAndUpdate(req.user.id, { $unset: { apiKey: 1 } });
  res.json({ success: true, message: 'API key revoked' });
});

module.exports = { router, authenticateApiKey };
```

---

## 18. TypeScript Version — Full Typed Implementation

### TypeScript Config — `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Types — `src/types/auth.types.ts`
```typescript
// src/types/auth.types.ts
import { Request } from 'express';
import { Document, Types } from 'mongoose';

// ─── User Interface ──────────────────────────────────────────────────────────
export interface IWebAuthnCredential {
  credentialID: Buffer;
  credentialPublicKey: Buffer;
  counter: number;
  transports: string[];
}

export interface IUser extends Document {
  _id: Types.ObjectId;
  name: string;
  email?: string;
  password?: string;
  phone?: string;
  isVerified: boolean;
  verificationToken?: string;
  verificationTokenExpiry?: Date;
  resetPasswordToken?: string;
  resetPasswordExpiry?: Date;
  googleId?: string;
  githubId?: string;
  facebookId?: string;
  otp?: string;
  otpExpiry?: Date;
  twoFactorSecret?: string;
  twoFactorEnabled: boolean;
  magicLinkToken?: string;
  magicLinkExpiry?: Date;
  apiKey?: string;
  webauthnCredentials: IWebAuthnCredential[];
  refreshTokens: string[];
  loginCount: number;
  lastLoginAt?: Date;
  lastLoginIP?: string;
  avatar?: string;
  role: 'user' | 'admin' | 'moderator';
  createdAt: Date;
  updatedAt: Date;
  
  // Methods
  comparePassword(candidatePassword: string): Promise<boolean>;
  toPublicJSON(): IPublicUser;
}

export interface IPublicUser {
  id: Types.ObjectId;
  name: string;
  email?: string;
  role: string;
  isVerified: boolean;
  avatar?: string;
  createdAt: Date;
}

// ─── Request Extensions ──────────────────────────────────────────────────────
export interface AuthRequest extends Request {
  user?: IUser;
}

// ─── Auth Response Types ─────────────────────────────────────────────────────
export interface AuthResponse {
  success: boolean;
  message?: string;
  accessToken?: string;
  user?: IPublicUser;
}

export interface TokenPayload {
  id: string;
  type: 'access' | 'refresh';
  iat?: number;
  exp?: number;
}

// ─── Request Body Types ──────────────────────────────────────────────────────
export interface SignupBody {
  name: string;
  email: string;
  password: string;
}

export interface LoginBody {
  email: string;
  password: string;
  totpCode?: string;
}

export interface OTPBody {
  phone: string;
  otp?: string;
}

export interface MagicLinkBody {
  email: string;
}
```

### TypeScript User Model — `src/models/User.ts`
```typescript
// src/models/User.ts
import mongoose, { Schema } from 'mongoose';
import bcrypt from 'bcryptjs';
import { IUser, IPublicUser } from '../types/auth.types';

const WebAuthnCredentialSchema = new Schema({
  credentialID: { type: Buffer, required: true },
  credentialPublicKey: { type: Buffer, required: true },
  counter: { type: Number, required: true },
  transports: [String]
}, { _id: false });

const UserSchema = new Schema<IUser>({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    maxlength: [50, 'Name cannot exceed 50 characters']
  },
  email: {
    type: String,
    unique: true,
    sparse: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, 'Invalid email format']
  },
  password: {
    type: String,
    minlength: [8, 'Password must be at least 8 characters'],
    select: false
  },
  phone: { type: String, unique: true, sparse: true },
  isVerified: { type: Boolean, default: false },
  verificationToken: String,
  verificationTokenExpiry: Date,
  resetPasswordToken: String,
  resetPasswordExpiry: Date,
  googleId: { type: String, sparse: true },
  githubId: { type: String, sparse: true },
  facebookId: { type: String, sparse: true },
  otp: String,
  otpExpiry: Date,
  twoFactorSecret: String,
  twoFactorEnabled: { type: Boolean, default: false },
  magicLinkToken: String,
  magicLinkExpiry: Date,
  apiKey: { type: String, unique: true, sparse: true },
  webauthnCredentials: [WebAuthnCredentialSchema],
  refreshTokens: [String],
  loginCount: { type: Number, default: 0 },
  lastLoginAt: Date,
  lastLoginIP: String,
  avatar: String,
  role: {
    type: String,
    enum: ['user', 'admin', 'moderator'],
    default: 'user'
  }
}, { timestamps: true });

UserSchema.pre<IUser>('save', async function (next): Promise<void> {
  if (!this.isModified('password') || !this.password) return next();
  const salt = await bcrypt.genSalt(12);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

UserSchema.methods.comparePassword = async function (
  candidatePassword: string
): Promise<boolean> {
  if (!this.password) return false;
  return bcrypt.compare(candidatePassword, this.password);
};

UserSchema.methods.toPublicJSON = function (): IPublicUser {
  return {
    id: this._id,
    name: this.name,
    email: this.email,
    role: this.role,
    isVerified: this.isVerified,
    avatar: this.avatar,
    createdAt: this.createdAt
  };
};

export default mongoose.model<IUser>('User', UserSchema);
```

### TypeScript Email Auth Controller — `src/routes/emailAuth.ts`
```typescript
// src/routes/emailAuth.ts
import express, { Request, Response } from 'express';
import crypto from 'crypto';
import User from '../models/User';
import { generateAccessToken, generateRefreshToken } from '../utils/generateToken';
import { sendVerificationEmail, sendPasswordResetEmail } from '../utils/sendEmail';
import { SignupBody, LoginBody } from '../types/auth.types';

const router = express.Router();

// ─── SIGNUP ──────────────────────────────────────────────────────────────────
router.post('/signup', async (req: Request<{}, {}, SignupBody>, res: Response): Promise<void> => {
  try {
    const { name, email, password } = req.body;
    
    if (!name || !email || !password) {
      res.status(400).json({ success: false, message: 'All fields are required' });
      return;
    }
    
    const existingUser = await User.findOne({ email: email.toLowerCase() });
    if (existingUser) {
      res.status(409).json({ success: false, message: 'Email already registered' });
      return;
    }
    
    const verificationToken = crypto.randomBytes(32).toString('hex');
    const verificationTokenExpiry = new Date(Date.now() + 24 * 60 * 60 * 1000);
    
    const user = await User.create({
      name,
      email: email.toLowerCase(),
      password,
      verificationToken,
      verificationTokenExpiry
    });
    
    await sendVerificationEmail(user.email as string, verificationToken);
    
    res.status(201).json({
      success: true,
      message: 'Account created. Please verify your email.',
      userId: user._id
    });
    
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    console.error('Signup error:', message);
    res.status(500).json({ success: false, message: 'Server error during signup' });
  }
});

// ─── LOGIN ───────────────────────────────────────────────────────────────────
router.post('/login', async (req: Request<{}, {}, LoginBody>, res: Response): Promise<void> => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      res.status(400).json({ success: false, message: 'Email and password required' });
      return;
    }
    
    const user = await User.findOne({ email: email.toLowerCase() }).select('+password');
    
    if (!user || !user.password) {
      res.status(401).json({ success: false, message: 'Invalid credentials' });
      return;
    }
    
    if (!user.isVerified) {
      res.status(403).json({ success: false, message: 'Please verify your email first' });
      return;
    }
    
    const isMatch = await user.comparePassword(password);
    if (!isMatch) {
      res.status(401).json({ success: false, message: 'Invalid credentials' });
      return;
    }
    
    const accessToken = generateAccessToken(user._id.toString());
    const refreshToken = generateRefreshToken(user._id.toString());
    
    user.refreshTokens.push(refreshToken);
    user.loginCount = (user.loginCount || 0) + 1;
    user.lastLoginAt = new Date();
    await user.save();
    
    res.cookie('refreshToken', refreshToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 30 * 24 * 60 * 60 * 1000
    });
    
    res.json({
      success: true,
      accessToken,
      user: user.toPublicJSON()
    });
    
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ success: false, message: 'Server error during login' });
  }
});

export default router;
```

### TypeScript Token Utility — `src/utils/generateToken.ts`
```typescript
// src/utils/generateToken.ts
import jwt from 'jsonwebtoken';
import { TokenPayload } from '../types/auth.types';

export const generateAccessToken = (userId: string): string => {
  return jwt.sign(
    { id: userId, type: 'access' } satisfies Omit<TokenPayload, 'iat' | 'exp'>,
    process.env.JWT_SECRET as string,
    { expiresIn: (process.env.JWT_EXPIRES_IN || '15m') as string }
  );
};

export const generateRefreshToken = (userId: string): string => {
  return jwt.sign(
    { id: userId, type: 'refresh' } satisfies Omit<TokenPayload, 'iat' | 'exp'>,
    process.env.JWT_REFRESH_SECRET as string,
    { expiresIn: (process.env.JWT_REFRESH_EXPIRES_IN || '30d') as string }
  );
};

export const verifyAccessToken = (token: string): TokenPayload => {
  return jwt.verify(token, process.env.JWT_SECRET as string) as TokenPayload;
};

export const verifyRefreshToken = (token: string): TokenPayload => {
  return jwt.verify(token, process.env.JWT_REFRESH_SECRET as string) as TokenPayload;
};
```

---

## 19. Middleware — Auth Guards

### JavaScript — `middleware/authMiddleware.js`
```javascript
// middleware/authMiddleware.js
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// ─── PROTECT (JWT) ────────────────────────────────────────────────────────────
const protect = async (req, res, next) => {
  try {
    let token;
    
    // Check Authorization header
    if (req.headers.authorization?.startsWith('Bearer ')) {
      token = req.headers.authorization.split(' ')[1];
    }
    // Also check cookie (for web clients)
    else if (req.cookies?.accessToken) {
      token = req.cookies.accessToken;
    }
    
    if (!token) {
      return res.status(401).json({ success: false, message: 'Not authenticated. Please log in.' });
    }
    
    // Verify token
    let decoded;
    try {
      decoded = jwt.verify(token, process.env.JWT_SECRET);
    } catch (err) {
      if (err.name === 'TokenExpiredError') {
        return res.status(401).json({ success: false, message: 'Token expired', code: 'TOKEN_EXPIRED' });
      }
      return res.status(401).json({ success: false, message: 'Invalid token' });
    }
    
    // Attach user to request
    const user = await User.findById(decoded.id);
    if (!user) {
      return res.status(401).json({ success: false, message: 'User no longer exists' });
    }
    
    req.user = user;
    next();
    
  } catch (error) {
    res.status(500).json({ success: false, message: 'Auth middleware error' });
  }
};

// ─── AUTHORIZE (Roles) ────────────────────────────────────────────────────────
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user?.role)) {
      return res.status(403).json({
        success: false,
        message: `Role '${req.user?.role}' is not authorized to access this route`
      });
    }
    next();
  };
};

// ─── REQUIRE VERIFIED EMAIL ───────────────────────────────────────────────────
const requireVerified = (req, res, next) => {
  if (!req.user?.isVerified) {
    return res.status(403).json({
      success: false,
      message: 'Please verify your email address first'
    });
  }
  next();
};

// ─── SESSION GUARD ────────────────────────────────────────────────────────────
const sessionProtect = async (req, res, next) => {
  if (!req.session?.userId) {
    return res.status(401).json({ success: false, message: 'Not authenticated' });
  }
  
  const user = await User.findById(req.session.userId);
  if (!user) {
    req.session.destroy(() => {});
    return res.status(401).json({ success: false, message: 'Session invalid' });
  }
  
  req.user = user;
  next();
};

module.exports = { protect, authorize, requireVerified, sessionProtect };
```

### TypeScript — `src/middleware/authMiddleware.ts`
```typescript
// src/middleware/authMiddleware.ts
import { Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import User from '../models/User';
import { AuthRequest, TokenPayload } from '../types/auth.types';

export const protect = async (
  req: AuthRequest,
  res: Response,
  next: NextFunction
): Promise<void> => {
  try {
    let token: string | undefined;
    
    if (req.headers.authorization?.startsWith('Bearer ')) {
      token = req.headers.authorization.split(' ')[1];
    } else if (req.cookies?.accessToken) {
      token = req.cookies.accessToken;
    }
    
    if (!token) {
      res.status(401).json({ success: false, message: 'Not authenticated' });
      return;
    }
    
    let decoded: TokenPayload;
    try {
      decoded = jwt.verify(token, process.env.JWT_SECRET as string) as TokenPayload;
    } catch (err) {
      if (err instanceof jwt.TokenExpiredError) {
        res.status(401).json({ success: false, message: 'Token expired', code: 'TOKEN_EXPIRED' });
      } else {
        res.status(401).json({ success: false, message: 'Invalid token' });
      }
      return;
    }
    
    const user = await User.findById(decoded.id);
    if (!user) {
      res.status(401).json({ success: false, message: 'User not found' });
      return;
    }
    
    req.user = user;
    next();
    
  } catch (error: unknown) {
    res.status(500).json({ success: false, message: 'Auth error' });
  }
};

export const authorize = (...roles: string[]) => {
  return (req: AuthRequest, res: Response, next: NextFunction): void => {
    if (!req.user || !roles.includes(req.user.role)) {
      res.status(403).json({
        success: false,
        message: `Role '${req.user?.role}' is not authorized`
      });
      return;
    }
    next();
  };
};
```

---

## 20. Security Best Practices

### Password Security
```
✅ Hash with bcrypt, saltRounds >= 12
✅ Minimum 8 characters (recommended 12+)
✅ Never log or return passwords
✅ Constant-time comparison (bcrypt.compare)
✅ Rehash on login if work factor was updated
✅ On password reset: invalidate all refresh tokens
```

### Token Security
```
✅ Access tokens: short-lived (15 min)
✅ Refresh tokens: stored in HttpOnly cookies (not localStorage)
✅ Refresh token rotation on each use
✅ Refresh tokens stored and revocable in DB
✅ JWT secret: minimum 256 bits of entropy
✅ Different secrets for access and refresh tokens
```

### HTTP Security Headers (use `helmet`)
```javascript
// server.js
const helmet = require('helmet');
app.use(helmet());
// Sets: X-Content-Type-Options, X-Frame-Options, Strict-Transport-Security,
//       Content-Security-Policy, X-XSS-Protection, etc.
```

### Rate Limiting
```javascript
const rateLimit = require('express-rate-limit');

// Auth endpoints — strict
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 5,                     // 5 attempts per window
  message: { success: false, message: 'Too many attempts. Try again in 15 minutes.' },
  standardHeaders: true,
  legacyHeaders: false
});

// Apply to sensitive routes
app.use('/auth/login', authLimiter);
app.use('/auth/signup', authLimiter);
app.use('/auth/phone/send-otp', authLimiter);
app.use('/auth/forgot-password', authLimiter);
```

### CORS Configuration
```javascript
const cors = require('cors');
app.use(cors({
  origin: process.env.CLIENT_URL,
  credentials: true,               // Required for cookies
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

### MongoDB Security
```
✅ Use mongoose schema validation
✅ Never use eval() or string interpolation in queries
✅ Use $eq, not direct equality where input is untrusted
✅ Enable MongoDB authentication
✅ Use MongoDB Atlas with IP whitelisting in production
✅ Never expose MongoDB to public internet
```

### Additional Security Measures
```javascript
// Prevent NoSQL injection
const mongoSanitize = require('express-mongo-sanitize');
app.use(mongoSanitize());

// Prevent XSS
const xss = require('xss-clean');
app.use(xss());

// Set request size limit
app.use(express.json({ limit: '10kb' }));
```

---

## 21. Error Handling Patterns

### Centralized Error Handler (JavaScript)
```javascript
// middleware/errorHandler.js
const errorHandler = (err, req, res, next) => {
  let statusCode = err.statusCode || 500;
  let message = err.message || 'Internal Server Error';
  
  // Mongoose duplicate key
  if (err.code === 11000) {
    const field = Object.keys(err.keyValue)[0];
    message = `${field.charAt(0).toUpperCase() + field.slice(1)} already in use`;
    statusCode = 409;
  }
  
  // Mongoose validation error
  if (err.name === 'ValidationError') {
    message = Object.values(err.errors).map(e => e.message).join(', ');
    statusCode = 400;
  }
  
  // JWT errors
  if (err.name === 'JsonWebTokenError') {
    message = 'Invalid token';
    statusCode = 401;
  }
  if (err.name === 'TokenExpiredError') {
    message = 'Token expired';
    statusCode = 401;
  }
  
  // Don't leak stack traces in production
  const response = {
    success: false,
    message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  };
  
  res.status(statusCode).json(response);
};

module.exports = errorHandler;
```

### TypeScript Custom Error Class
```typescript
// src/utils/AppError.ts
export class AppError extends Error {
  public readonly statusCode: number;
  public readonly isOperational: boolean;
  
  constructor(message: string, statusCode: number) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
    
    // Maintain proper prototype chain
    Object.setPrototypeOf(this, AppError.prototype);
    Error.captureStackTrace(this, this.constructor);
  }
}

// Usage:
// throw new AppError('Email already exists', 409);
```

---

## 22. Testing Auth Endpoints

### Using `curl`
```bash
# Signup
curl -X POST http://localhost:5000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"SecurePass123"}'

# Login
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"email":"john@example.com","password":"SecurePass123"}'

# Protected route
curl -X GET http://localhost:5000/api/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

# Send OTP
curl -X POST http://localhost:5000/auth/phone/send-otp \
  -H "Content-Type: application/json" \
  -d '{"phone":"+919876543210"}'

# Magic link request
curl -X POST http://localhost:5000/auth/magic-link/request \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com"}'

# Refresh token (reads from cookie)
curl -X POST http://localhost:5000/auth/refresh-token \
  -b cookies.txt
```

### Postman Collection Structure
```
Auth System
├── Email & Password
│   ├── POST /auth/signup
│   ├── GET  /auth/verify-email/:token
│   ├── POST /auth/login
│   ├── POST /auth/forgot-password
│   ├── POST /auth/reset-password/:token
│   └── POST /auth/logout
├── Phone OTP
│   ├── POST /auth/phone/send-otp
│   └── POST /auth/phone/verify-otp
├── OAuth
│   ├── GET  /auth/google
│   ├── GET  /auth/github
│   └── GET  /auth/facebook
├── Magic Link
│   ├── POST /auth/magic-link/request
│   └── GET  /auth/magic-link/verify/:token
├── JWT
│   ├── POST /auth/refresh-token
│   └── POST /auth/logout-all
├── 2FA (TOTP)
│   ├── POST /auth/2fa/setup
│   ├── POST /auth/2fa/verify-setup
│   ├── POST /auth/2fa/login
│   └── POST /auth/2fa/disable
├── WebAuthn (Passkeys)
│   ├── POST /auth/webauthn/register/begin
│   ├── POST /auth/webauthn/register/complete
│   ├── POST /auth/webauthn/login/begin
│   └── POST /auth/webauthn/login/complete
└── API Keys
    ├── POST   /auth/api-key/generate
    └── DELETE /auth/api-key/revoke
```

### Jest Test Example (TypeScript)
```typescript
// src/__tests__/emailAuth.test.ts
import request from 'supertest';
import app from '../server';
import User from '../models/User';

describe('Email Auth', () => {
  beforeEach(async () => {
    await User.deleteMany({});  // Clean DB before each test
  });
  
  describe('POST /auth/signup', () => {
    it('should create a new user', async () => {
      const res = await request(app)
        .post('/auth/signup')
        .send({ name: 'Test User', email: 'test@example.com', password: 'SecurePass123' });
      
      expect(res.status).toBe(201);
      expect(res.body.success).toBe(true);
    });
    
    it('should reject duplicate emails', async () => {
      const userData = { name: 'Test', email: 'dup@example.com', password: 'SecurePass123' };
      await request(app).post('/auth/signup').send(userData);
      const res = await request(app).post('/auth/signup').send(userData);
      
      expect(res.status).toBe(409);
    });
    
    it('should reject short passwords', async () => {
      const res = await request(app)
        .post('/auth/signup')
        .send({ name: 'Test', email: 'test@example.com', password: '123' });
      
      expect(res.status).toBe(400);
    });
  });
  
  describe('POST /auth/login', () => {
    it('should login with valid credentials', async () => {
      // First create and verify user...
      // Then test login
    });
    
    it('should reject invalid password', async () => {
      const res = await request(app)
        .post('/auth/login')
        .send({ email: 'test@example.com', password: 'wrongpassword' });
      
      expect(res.status).toBe(401);
    });
  });
});
```

---

## 23. Comparison Table — All Methods

| Method | Stateless | Phishing Resistant | Password Required | Works Offline | Best For |
|--------|-----------|-------------------|-------------------|---------------|---------|
| Email + Password | ✅ (JWT) | ❌ | ✅ | ❌ | Traditional web apps |
| Phone OTP | ✅ | ✅ (partial) | ❌ | ❌ | Mobile-first markets |
| Google OAuth | ✅ | ✅ | ❌ | ❌ | Consumer apps |
| GitHub OAuth | ✅ | ✅ | ❌ | ❌ | Dev tools |
| Facebook OAuth | ✅ | ✅ | ❌ | ❌ | Social apps |
| Magic Link | ✅ | ✅ | ❌ | ❌ | Low-frequency logins |
| JWT | ✅ | ❌ | Depends | ✅ | APIs, SPAs |
| Session | ❌ | ❌ | Depends | ❌ | Traditional web |
| TOTP / 2FA | ✅ | ✅ | Used as 2nd factor | ✅ | Add-on to any method |
| WebAuthn / Passkeys | ✅ | ✅✅ | ❌ | ✅ | High-security apps |
| SAML SSO | ❌ | ✅ | N/A (IdP handles) | ❌ | Enterprise |
| API Key | ✅ | N/A | ❌ | ✅ | Server-to-server |

---

## Quick Start

```bash
# 1. Clone / create project
mkdir auth-system && cd auth-system

# 2. Init and install (JavaScript)
npm init -y
npm install express mongoose bcryptjs jsonwebtoken passport \
  passport-google-oauth20 passport-github2 passport-facebook \
  express-session connect-mongo nodemailer twilio speakeasy \
  qrcode dotenv cors helmet express-rate-limit uuid

# 3. Create .env from section 5

# 4. Start MongoDB locally
mongod --dbpath /data/db
# OR use MongoDB Atlas connection string in .env

# 5. Run server
node server.js

# --- For TypeScript ---
npm install -D typescript ts-node @types/express @types/node \
  @types/bcryptjs @types/jsonwebtoken @types/passport \
  @types/express-session @types/nodemailer @types/speakeasy \
  @types/qrcode @types/uuid @types/cors nodemon

npx tsc --init   # Or use tsconfig.json from section 18
npx ts-node src/server.ts
```

---

---

## 24. Complete `server.js` (JavaScript — All Routes Wired)

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const cookieParser = require('cookie-parser');
const session = require('express-session');
const MongoStore = require('connect-mongo');
const passport = require('passport');
const rateLimit = require('express-rate-limit');
const mongoSanitize = require('express-mongo-sanitize');

const connectDB = require('./db');

// ── Route imports ──────────────────────────────────────────────────────────────
const emailAuthRoutes    = require('./routes/emailAuth');
const otpRoutes          = require('./routes/otpRoutes');
const oauthRoutes        = require('./routes/oauthRoutes');
const magicLinkRoutes    = require('./routes/magicLinkRoutes');
const jwtRoutes          = require('./routes/jwtRoutes');
const sessionRoutes      = require('./routes/sessionRoutes');
const totpRoutes         = require('./routes/totpRoutes');
const webauthnRoutes     = require('./routes/webauthnRoutes');
const { router: apiKeyRouter } = require('./routes/apiKeyRoutes');
const errorHandler       = require('./middleware/errorHandler');

const app = express();

// ── Connect Database ───────────────────────────────────────────────────────────
connectDB();

// ── Security Middleware ────────────────────────────────────────────────────────
app.use(helmet());
app.use(mongoSanitize());   // Prevent NoSQL injection
app.use(cors({
  origin: process.env.CLIENT_URL || 'http://localhost:3000',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'x-api-key']
}));

// ── Body Parsing ───────────────────────────────────────────────────────────────
app.use(express.json({ limit: '10kb' }));
app.use(express.urlencoded({ extended: true, limit: '10kb' }));
app.use(cookieParser());

// ── Session Middleware ─────────────────────────────────────────────────────────
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({
    mongoUrl: process.env.MONGO_URI,
    ttl: 7 * 24 * 60 * 60,     // 7 days in seconds
    autoRemove: 'native'
  }),
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 7 * 24 * 60 * 60 * 1000  // 7 days in ms
  },
  name: 'sid'                   // Override default 'connect.sid'
}));

// ── Passport Middleware ────────────────────────────────────────────────────────
app.use(passport.initialize());
// Note: passport.session() only if using session-based passport (not JWT)

// ── Rate Limiters ──────────────────────────────────────────────────────────────
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,    // 15 minutes
  max: 10,
  message: { success: false, message: 'Too many requests. Try again later.' },
  standardHeaders: true,
  legacyHeaders: false
});

const otpLimiter = rateLimit({
  windowMs: 60 * 1000,          // 1 minute
  max: 3,
  message: { success: false, message: 'Too many OTP requests. Wait 1 minute.' }
});

// ── Routes ─────────────────────────────────────────────────────────────────────
app.use('/auth',              authLimiter, emailAuthRoutes);
app.use('/auth/phone',        otpLimiter,  otpRoutes);
app.use('/auth',                           oauthRoutes);         // Google/GitHub/Facebook
app.use('/auth/magic-link',   authLimiter, magicLinkRoutes);
app.use('/auth',                           jwtRoutes);           // Refresh token, logout-all
app.use('/auth',                           sessionRoutes);       // Session login/logout
app.use('/auth/2fa',          authLimiter, totpRoutes);
app.use('/auth/webauthn',                  webauthnRoutes);
app.use('/auth/api-key',                   apiKeyRouter);

// ── Health Check ───────────────────────────────────────────────────────────────
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    timestamp: new Date().toISOString()
  });
});

// ── 404 Handler ────────────────────────────────────────────────────────────────
app.use('*', (req, res) => {
  res.status(404).json({ success: false, message: `Route ${req.originalUrl} not found` });
});

// ── Global Error Handler ───────────────────────────────────────────────────────
app.use(errorHandler);

// ── Start Server ───────────────────────────────────────────────────────────────
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
  console.log(`📦 Environment: ${process.env.NODE_ENV || 'development'}`);
});

module.exports = app;   // For testing
```

---

## 25. Complete `src/server.ts` (TypeScript — All Routes Wired)

```typescript
// src/server.ts
import 'dotenv/config';
import express, { Request, Response, NextFunction } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import cookieParser from 'cookie-parser';
import session from 'express-session';
import MongoStore from 'connect-mongo';
import passport from 'passport';
import rateLimit from 'express-rate-limit';
import mongoSanitize from 'express-mongo-sanitize';

import connectDB from './db';
import emailAuthRoutes  from './routes/emailAuth';
import otpRoutes        from './routes/otpRoutes';
import oauthRoutes      from './routes/oauthRoutes';
import magicLinkRoutes  from './routes/magicLinkRoutes';
import jwtRoutes        from './routes/jwtRoutes';
import sessionRoutes    from './routes/sessionRoutes';
import totpRoutes       from './routes/totpRoutes';
import webauthnRoutes   from './routes/webauthnRoutes';
import { router as apiKeyRouter } from './routes/apiKeyRoutes';
import { errorHandler } from './middleware/errorHandler';

const app = express();

connectDB();

// ── Security ───────────────────────────────────────────────────────────────────
app.use(helmet());
app.use(mongoSanitize() as express.RequestHandler);
app.use(cors({
  origin: process.env.CLIENT_URL ?? 'http://localhost:3000',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'x-api-key']
}));

// ── Body Parsing ───────────────────────────────────────────────────────────────
app.use(express.json({ limit: '10kb' }));
app.use(express.urlencoded({ extended: true }));
app.use(cookieParser());

// ── Session ────────────────────────────────────────────────────────────────────
app.use(session({
  secret: process.env.SESSION_SECRET as string,
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({
    mongoUrl: process.env.MONGO_URI as string,
    ttl: 7 * 24 * 60 * 60
  }),
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 7 * 24 * 60 * 60 * 1000
  },
  name: 'sid'
}));

app.use(passport.initialize());

// ── Rate Limiting ──────────────────────────────────────────────────────────────
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 10 });
const otpLimiter  = rateLimit({ windowMs: 60 * 1000, max: 3 });

// ── Routes ─────────────────────────────────────────────────────────────────────
app.use('/auth',            authLimiter, emailAuthRoutes);
app.use('/auth/phone',      otpLimiter,  otpRoutes);
app.use('/auth',                         oauthRoutes);
app.use('/auth/magic-link', authLimiter, magicLinkRoutes);
app.use('/auth',                         jwtRoutes);
app.use('/auth',                         sessionRoutes);
app.use('/auth/2fa',        authLimiter, totpRoutes);
app.use('/auth/webauthn',                webauthnRoutes);
app.use('/auth/api-key',                 apiKeyRouter);

// ── Health ─────────────────────────────────────────────────────────────────────
app.get('/health', (_req: Request, res: Response) => {
  res.json({ status: 'ok', uptime: process.uptime() });
});

// ── 404 ────────────────────────────────────────────────────────────────────────
app.use((_req: Request, res: Response) => {
  res.status(404).json({ success: false, message: 'Route not found' });
});

// ── Global Error Handler ───────────────────────────────────────────────────────
app.use(errorHandler);

const PORT = process.env.PORT ?? 5000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
});

export default app;
```

---

## 26. TypeScript Error Handler Middleware

```typescript
// src/middleware/errorHandler.ts
import { Request, Response, NextFunction } from 'express';
import { AppError } from '../utils/AppError';
import mongoose from 'mongoose';

interface MongoError extends Error {
  code?: number;
  keyValue?: Record<string, unknown>;
}

export const errorHandler = (
  err: Error | AppError | MongoError,
  _req: Request,
  res: Response,
  _next: NextFunction
): void => {
  let statusCode = 500;
  let message = 'Internal Server Error';

  // Custom operational error
  if (err instanceof AppError) {
    statusCode = err.statusCode;
    message = err.message;
  }

  // Mongoose duplicate key error
  const mongoErr = err as MongoError;
  if (mongoErr.code === 11000 && mongoErr.keyValue) {
    const field = Object.keys(mongoErr.keyValue)[0];
    message = `${field.charAt(0).toUpperCase() + field.slice(1)} already in use`;
    statusCode = 409;
  }

  // Mongoose validation error
  if (err instanceof mongoose.Error.ValidationError) {
    message = Object.values(err.errors).map(e => e.message).join(', ');
    statusCode = 400;
  }

  // Mongoose cast error (invalid ObjectId)
  if (err instanceof mongoose.Error.CastError) {
    message = `Invalid ${err.path}: ${err.value}`;
    statusCode = 400;
  }

  res.status(statusCode).json({
    success: false,
    message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  });
};
```

---

## 27. Token Refresh Flow — Full Diagram (Code + Explanation)

### How the Dual-Token System Works

```
CLIENT                          SERVER                        MONGODB
  │                               │                              │
  │── POST /auth/login ──────────►│                              │
  │   { email, password }         │── findOne({ email }) ───────►│
  │                               │◄── user document ────────────│
  │                               │ (bcrypt.compare)             │
  │                               │── push refreshToken ────────►│
  │◄── accessToken (body) ────────│                              │
  │◄── refreshToken (cookie) ─────│                              │
  │                               │                              │
  │                        [15 min passes]                       │
  │                               │                              │
  │── GET /api/profile ──────────►│                              │
  │   Authorization: Bearer xxx   │ jwt.verify → EXPIRED         │
  │◄── 401 TOKEN_EXPIRED ─────────│                              │
  │                               │                              │
  │── POST /auth/refresh-token ──►│                              │
  │   Cookie: refreshToken=yyy    │── findOne({ refreshTokens }) ►│
  │                               │◄── user found ───────────────│
  │                               │ (rotate: remove old, add new)│
  │◄── new accessToken (body) ────│                              │
  │◄── new refreshToken (cookie) ─│                              │
  │                               │                              │
  │── GET /api/profile ──────────►│                              │
  │   Authorization: Bearer new   │ jwt.verify → VALID ✅        │
  │◄── 200 profile data ──────────│                              │
```

### Client-Side Token Interceptor (Axios — JavaScript)
```javascript
// frontend/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:5000',
  withCredentials: true   // Send cookies with every request
});

// Attach access token to every request
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

let isRefreshing = false;
let failedQueue = [];

const processQueue = (error, token = null) => {
  failedQueue.forEach(({ resolve, reject }) => {
    error ? reject(error) : resolve(token);
  });
  failedQueue = [];
};

// Auto-refresh on 401
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (
      error.response?.status === 401 &&
      error.response?.data?.code === 'TOKEN_EXPIRED' &&
      !originalRequest._retry
    ) {
      if (isRefreshing) {
        // Queue requests while refreshing
        return new Promise((resolve, reject) => {
          failedQueue.push({ resolve, reject });
        }).then(token => {
          originalRequest.headers.Authorization = `Bearer ${token}`;
          return api(originalRequest);
        });
      }

      originalRequest._retry = true;
      isRefreshing = true;

      try {
        const { data } = await api.post('/auth/refresh-token');
        const newToken = data.accessToken;

        localStorage.setItem('accessToken', newToken);
        api.defaults.headers.common.Authorization = `Bearer ${newToken}`;

        processQueue(null, newToken);
        originalRequest.headers.Authorization = `Bearer ${newToken}`;
        return api(originalRequest);

      } catch (refreshError) {
        processQueue(refreshError, null);
        localStorage.removeItem('accessToken');
        window.location.href = '/login';
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(error);
  }
);

export default api;
```

### Client-Side Token Interceptor (Axios — TypeScript)
```typescript
// frontend/api.ts
import axios, { AxiosInstance, InternalAxiosRequestConfig, AxiosResponse, AxiosError } from 'axios';

interface FailedRequest {
  resolve: (token: string) => void;
  reject: (error: unknown) => void;
}

interface RefreshResponse {
  accessToken: string;
}

const api: AxiosInstance = axios.create({
  baseURL: process.env.REACT_APP_API_URL ?? 'http://localhost:5000',
  withCredentials: true
});

api.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = localStorage.getItem('accessToken');
  if (token && config.headers) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

let isRefreshing = false;
let failedQueue: FailedRequest[] = [];

const processQueue = (error: unknown, token: string | null = null): void => {
  failedQueue.forEach(({ resolve, reject }) => {
    error ? reject(error) : resolve(token as string);
  });
  failedQueue = [];
};

api.interceptors.response.use(
  (response: AxiosResponse) => response,
  async (error: AxiosError<{ code?: string }>) => {
    const originalRequest = error.config as InternalAxiosRequestConfig & { _retry?: boolean };

    if (
      error.response?.status === 401 &&
      error.response.data?.code === 'TOKEN_EXPIRED' &&
      !originalRequest._retry
    ) {
      if (isRefreshing) {
        return new Promise<string>((resolve, reject) => {
          failedQueue.push({ resolve, reject });
        }).then(token => {
          originalRequest.headers.Authorization = `Bearer ${token}`;
          return api(originalRequest);
        });
      }

      originalRequest._retry = true;
      isRefreshing = true;

      try {
        const { data } = await api.post<RefreshResponse>('/auth/refresh-token');
        localStorage.setItem('accessToken', data.accessToken);
        processQueue(null, data.accessToken);
        originalRequest.headers.Authorization = `Bearer ${data.accessToken}`;
        return api(originalRequest);
      } catch (refreshError) {
        processQueue(refreshError, null);
        localStorage.removeItem('accessToken');
        window.location.href = '/login';
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(error);
  }
);

export default api;
```

---

## 28. MongoDB Schema Design — Advanced Indexing

### Why Indexing Matters for Auth
Every login query does `User.findOne({ email })`. Without an index, MongoDB scans every document (O(n)). With an index it's O(log n). For auth — which is on the critical path — this is essential.

```javascript
// models/User.js — add after schema definition, before model export

// ── Indexes ────────────────────────────────────────────────────────────────────

// Unique email (case-insensitive via lowercase: true in schema)
UserSchema.index({ email: 1 }, { unique: true, sparse: true });

// Unique phone
UserSchema.index({ phone: 1 }, { unique: true, sparse: true });

// OAuth provider IDs
UserSchema.index({ googleId: 1 }, { sparse: true });
UserSchema.index({ githubId: 1 }, { sparse: true });
UserSchema.index({ facebookId: 1 }, { sparse: true });

// Hashed API key lookup
UserSchema.index({ apiKey: 1 }, { sparse: true });

// Token lookups (for verify-email and reset-password)
UserSchema.index({ verificationToken: 1 }, { sparse: true, expireAfterSeconds: 0 });
UserSchema.index({ resetPasswordToken: 1 }, { sparse: true });

// Magic link token
UserSchema.index({ magicLinkToken: 1 }, { sparse: true });

// OTP lookup by phone (already indexed, but for compound query)
UserSchema.index({ phone: 1, otpExpiry: 1 });

// TTL index: auto-delete unverified users after 7 days
// (Only applies if isVerified = false AND createdAt is set)
UserSchema.index(
  { createdAt: 1 },
  {
    expireAfterSeconds: 7 * 24 * 60 * 60,
    partialFilterExpression: { isVerified: false }
  }
);
```

### TypeScript Version — Same Indexes
```typescript
// src/models/User.ts — add before export

UserSchema.index({ email: 1 },      { unique: true, sparse: true });
UserSchema.index({ phone: 1 },      { unique: true, sparse: true });
UserSchema.index({ googleId: 1 },   { sparse: true });
UserSchema.index({ githubId: 1 },   { sparse: true });
UserSchema.index({ facebookId: 1 }, { sparse: true });
UserSchema.index({ apiKey: 1 },     { sparse: true });
UserSchema.index({ verificationToken: 1 }, { sparse: true });
UserSchema.index({ resetPasswordToken: 1 }, { sparse: true });
UserSchema.index({ magicLinkToken: 1 },     { sparse: true });
UserSchema.index({ phone: 1, otpExpiry: 1 });
UserSchema.index(
  { createdAt: 1 },
  { expireAfterSeconds: 604800, partialFilterExpression: { isVerified: false } }
);
```

---

## 29. Password Strength Validation

### JavaScript — `utils/passwordValidator.js`
```javascript
// utils/passwordValidator.js

/**
 * Validates password strength.
 * Returns { valid: boolean, errors: string[] }
 */
const validatePassword = (password) => {
  const errors = [];

  if (!password || typeof password !== 'string') {
    return { valid: false, errors: ['Password is required'] };
  }

  if (password.length < 8)
    errors.push('At least 8 characters required');

  if (password.length > 128)
    errors.push('Password cannot exceed 128 characters');

  if (!/[A-Z]/.test(password))
    errors.push('At least one uppercase letter required');

  if (!/[a-z]/.test(password))
    errors.push('At least one lowercase letter required');

  if (!/\d/.test(password))
    errors.push('At least one number required');

  if (!/[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password))
    errors.push('At least one special character required');

  // Common passwords blocklist (extend as needed)
  const blocklist = ['password', '12345678', 'qwerty123', 'password1', 'admin1234'];
  if (blocklist.includes(password.toLowerCase()))
    errors.push('This password is too common. Choose a unique one.');

  return { valid: errors.length === 0, errors };
};

module.exports = { validatePassword };

// Usage in signup route:
// const { valid, errors } = validatePassword(password);
// if (!valid) return res.status(400).json({ success: false, errors });
```

### TypeScript — `src/utils/passwordValidator.ts`
```typescript
// src/utils/passwordValidator.ts

interface PasswordValidationResult {
  valid: boolean;
  errors: string[];
  strength: 'weak' | 'fair' | 'strong' | 'very-strong';
}

export const validatePassword = (password: string): PasswordValidationResult => {
  const errors: string[] = [];
  let score = 0;

  if (!password) return { valid: false, errors: ['Password is required'], strength: 'weak' };

  if (password.length < 8)    errors.push('At least 8 characters required');
  else if (password.length >= 12) score++;
  else if (password.length >= 16) score++;

  if (!/[A-Z]/.test(password)) errors.push('At least one uppercase letter required');
  else score++;

  if (!/[a-z]/.test(password)) errors.push('At least one lowercase letter required');
  else score++;

  if (!/\d/.test(password)) errors.push('At least one number required');
  else score++;

  if (!/[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password))
    errors.push('At least one special character required');
  else score++;

  const blocklist = ['password', '12345678', 'qwerty123', 'password1'];
  if (blocklist.includes(password.toLowerCase()))
    errors.push('Password is too common');

  const strengthMap: Record<number, PasswordValidationResult['strength']> = {
    0: 'weak', 1: 'weak', 2: 'fair', 3: 'fair', 4: 'strong', 5: 'very-strong'
  };
  const strength = strengthMap[Math.min(score, 5)];

  return { valid: errors.length === 0, errors, strength };
};
```

---

## 30. Account Linking — Merge Multiple Auth Methods

### Theory
A user might sign up with email, then later click "Continue with Google" using the same email. Without account linking, this creates two separate accounts. With it, you detect the duplicate email and **link both methods to the same account**.

```javascript
// utils/linkAccount.js

/**
 * Links an OAuth provider to an existing account
 * or creates a new account if email is not found.
 *
 * @param {string} provider - 'google' | 'github' | 'facebook'
 * @param {string} providerId - The OAuth provider's user ID
 * @param {object} profile - { email, name, avatar }
 * @returns {Promise<User>}
 */
const User = require('../models/User');

const findOrCreateOAuthUser = async (provider, providerId, profile) => {
  const providerField = `${provider}Id`;  // 'googleId', 'githubId', etc.
  
  // 1. Find by provider ID (returning user on same provider)
  let user = await User.findOne({ [providerField]: providerId });
  if (user) return user;

  // 2. Find by email (merge existing account)
  if (profile.email) {
    user = await User.findOne({ email: profile.email.toLowerCase() });
    if (user) {
      // Link this provider to the existing account
      user[providerField] = providerId;
      if (!user.avatar && profile.avatar) user.avatar = profile.avatar;
      await user.save();
      return user;
    }
  }

  // 3. Create new user
  user = await User.create({
    [providerField]: providerId,
    name: profile.name,
    email: profile.email?.toLowerCase(),
    avatar: profile.avatar,
    isVerified: true  // OAuth providers verify email
  });

  return user;
};

module.exports = { findOrCreateOAuthUser };
```

### TypeScript Version
```typescript
// src/utils/linkAccount.ts
import User from '../models/User';
import { IUser } from '../types/auth.types';

interface OAuthProfile {
  email?: string;
  name: string;
  avatar?: string;
}

type OAuthProvider = 'google' | 'github' | 'facebook';

export const findOrCreateOAuthUser = async (
  provider: OAuthProvider,
  providerId: string,
  profile: OAuthProfile
): Promise<IUser> => {
  const providerField = `${provider}Id` as 'googleId' | 'githubId' | 'facebookId';

  let user = await User.findOne({ [providerField]: providerId });
  if (user) return user;

  if (profile.email) {
    user = await User.findOne({ email: profile.email.toLowerCase() });
    if (user) {
      (user as Record<string, unknown>)[providerField] = providerId;
      if (!user.avatar && profile.avatar) user.avatar = profile.avatar;
      await user.save();
      return user;
    }
  }

  user = await User.create({
    [providerField]: providerId,
    name: profile.name,
    email: profile.email?.toLowerCase(),
    avatar: profile.avatar,
    isVerified: true
  });

  return user;
};
```

---

## 31. Audit Log — Track All Auth Events

### Theory
In production systems, every auth event (login, failed login, password reset, 2FA enable, etc.) should be logged to a separate `auth_logs` collection. This helps with security monitoring, compliance (GDPR, SOC 2), and debugging.

### Audit Log Model (JavaScript) — `models/AuthLog.js`
```javascript
// models/AuthLog.js
const mongoose = require('mongoose');

const AuthLogSchema = new mongoose.Schema({
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    index: true
  },
  email: String,
  event: {
    type: String,
    enum: [
      'SIGNUP',
      'EMAIL_VERIFIED',
      'LOGIN_SUCCESS',
      'LOGIN_FAILED',
      'LOGOUT',
      'LOGOUT_ALL',
      'PASSWORD_CHANGED',
      'PASSWORD_RESET_REQUESTED',
      'PASSWORD_RESET_COMPLETED',
      'OTP_SENT',
      'OTP_VERIFIED',
      'OTP_FAILED',
      'MAGIC_LINK_SENT',
      'MAGIC_LINK_USED',
      'OAUTH_LOGIN',
      '2FA_ENABLED',
      '2FA_DISABLED',
      '2FA_FAILED',
      'API_KEY_GENERATED',
      'API_KEY_REVOKED',
      'WEBAUTHN_REGISTERED',
      'WEBAUTHN_LOGIN',
      'TOKEN_REFRESHED',
      'ACCOUNT_LOCKED',
      'SUSPICIOUS_ACTIVITY'
    ],
    required: true,
    index: true
  },
  success: {
    type: Boolean,
    default: true
  },
  ip: String,
  userAgent: String,
  country: String,
  metadata: mongoose.Schema.Types.Mixed,   // Extra event-specific data
  createdAt: {
    type: Date,
    default: Date.now,
    index: true,
    expires: 90 * 24 * 60 * 60   // Auto-delete logs after 90 days
  }
});

// Compound index: find all events for a user sorted by time
AuthLogSchema.index({ userId: 1, createdAt: -1 });
// Find all failed logins recently (security monitoring)
AuthLogSchema.index({ event: 1, success: 1, createdAt: -1 });

module.exports = mongoose.model('AuthLog', AuthLogSchema);
```

### Audit Log Helper (JavaScript)
```javascript
// utils/auditLog.js
const AuthLog = require('../models/AuthLog');

/**
 * Log an auth event to the database.
 * Non-blocking: errors are caught silently so they never break the auth flow.
 */
const logAuthEvent = async (event, options = {}) => {
  try {
    await AuthLog.create({
      userId:    options.userId,
      email:     options.email,
      event,
      success:   options.success !== undefined ? options.success : true,
      ip:        options.ip,
      userAgent: options.userAgent,
      country:   options.country,
      metadata:  options.metadata
    });
  } catch (err) {
    // Log to console but never throw — audit logging must not break auth
    console.error('Audit log error:', err.message);
  }
};

module.exports = { logAuthEvent };

// ── Usage examples ────────────────────────────────────────────────────────────

// In login route — success:
// await logAuthEvent('LOGIN_SUCCESS', {
//   userId: user._id,
//   email: user.email,
//   ip: req.ip,
//   userAgent: req.headers['user-agent']
// });

// In login route — failure:
// await logAuthEvent('LOGIN_FAILED', {
//   email: req.body.email,
//   success: false,
//   ip: req.ip,
//   metadata: { reason: 'Invalid password' }
// });
```

### TypeScript Version — `src/utils/auditLog.ts`
```typescript
// src/utils/auditLog.ts
import AuthLog from '../models/AuthLog';
import { Types } from 'mongoose';

type AuthEvent =
  | 'SIGNUP' | 'EMAIL_VERIFIED' | 'LOGIN_SUCCESS' | 'LOGIN_FAILED'
  | 'LOGOUT' | 'LOGOUT_ALL' | 'PASSWORD_CHANGED' | 'PASSWORD_RESET_REQUESTED'
  | 'PASSWORD_RESET_COMPLETED' | 'OTP_SENT' | 'OTP_VERIFIED' | 'OTP_FAILED'
  | 'MAGIC_LINK_SENT' | 'MAGIC_LINK_USED' | 'OAUTH_LOGIN'
  | '2FA_ENABLED' | '2FA_DISABLED' | '2FA_FAILED'
  | 'API_KEY_GENERATED' | 'API_KEY_REVOKED'
  | 'WEBAUTHN_REGISTERED' | 'WEBAUTHN_LOGIN'
  | 'TOKEN_REFRESHED' | 'ACCOUNT_LOCKED' | 'SUSPICIOUS_ACTIVITY';

interface LogOptions {
  userId?: Types.ObjectId | string;
  email?: string;
  success?: boolean;
  ip?: string;
  userAgent?: string;
  country?: string;
  metadata?: Record<string, unknown>;
}

export const logAuthEvent = async (event: AuthEvent, options: LogOptions = {}): Promise<void> => {
  try {
    await AuthLog.create({
      userId:    options.userId,
      email:     options.email,
      event,
      success:   options.success ?? true,
      ip:        options.ip,
      userAgent: options.userAgent,
      metadata:  options.metadata
    });
  } catch (err: unknown) {
    console.error('Audit log error:', err instanceof Error ? err.message : err);
  }
};
```

---

## 32. Account Lockout — Brute-Force Protection

### Theory
After N failed login attempts, lock the account for a period. This prevents brute-force attacks without using rate limiting alone (which can be bypassed with different IPs via proxies).

```javascript
// In User schema — add these fields:
// loginAttempts: { type: Number, default: 0 }
// lockUntil:     { type: Date }

// utils/accountLock.js
const MAX_ATTEMPTS = 5;
const LOCK_DURATION_MS = 30 * 60 * 1000; // 30 minutes

/**
 * Check if account is locked.
 * Returns { locked: boolean, remainingMs?: number }
 */
const checkAccountLock = (user) => {
  if (user.lockUntil && user.lockUntil > new Date()) {
    const remainingMs = user.lockUntil.getTime() - Date.now();
    return { locked: true, remainingMs };
  }
  return { locked: false };
};

/**
 * Handle a failed login attempt.
 * Increments counter; locks after MAX_ATTEMPTS.
 */
const handleFailedLogin = async (user) => {
  user.loginAttempts = (user.loginAttempts || 0) + 1;

  if (user.loginAttempts >= MAX_ATTEMPTS) {
    user.lockUntil = new Date(Date.now() + LOCK_DURATION_MS);
    user.loginAttempts = 0;  // Reset counter (lock takes over)
  }

  await user.save();
};

/**
 * Reset lockout on successful login.
 */
const resetLoginAttempts = async (user) => {
  if (user.loginAttempts > 0 || user.lockUntil) {
    user.loginAttempts = 0;
    user.lockUntil = undefined;
    await user.save();
  }
};

module.exports = { checkAccountLock, handleFailedLogin, resetLoginAttempts };

// ── Updated login route using lockout ────────────────────────────────────────
// const { checkAccountLock, handleFailedLogin, resetLoginAttempts } = require('../utils/accountLock');
//
// const user = await User.findOne({ email }).select('+password +loginAttempts +lockUntil');
//
// if (!user) return res.status(401).json({ ... });
//
// const lockStatus = checkAccountLock(user);
// if (lockStatus.locked) {
//   const minutes = Math.ceil(lockStatus.remainingMs / 60000);
//   return res.status(423).json({
//     success: false,
//     message: `Account locked. Try again in ${minutes} minute(s).`
//   });
// }
//
// const isMatch = await user.comparePassword(password);
// if (!isMatch) {
//   await handleFailedLogin(user);
//   return res.status(401).json({ success: false, message: 'Invalid credentials' });
// }
//
// await resetLoginAttempts(user);  // Successful login
```

---

## 33. Remember Me — Extended Sessions

```javascript
// In login route — support "remember me" checkbox
router.post('/login', async (req, res) => {
  const { email, password, rememberMe } = req.body;
  
  // ... validate credentials ...
  
  const accessToken = generateAccessToken(user._id);
  const refreshToken = generateRefreshToken(user._id);

  // Adjust refresh token expiry based on "remember me"
  const cookieMaxAge = rememberMe
    ? 30 * 24 * 60 * 60 * 1000   // 30 days
    : 24 * 60 * 60 * 1000;       // 1 day

  res.cookie('refreshToken', refreshToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: cookieMaxAge
  });

  res.json({ success: true, accessToken, user: user.toPublicJSON() });
});
```

---

## 34. Email Templates — Styled HTML

### Reusable Base Template (JavaScript)
```javascript
// utils/emailTemplates.js

const baseTemplate = (title, content) => `
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>${title}</title>
  <style>
    body { margin: 0; padding: 0; background: #f4f4f5; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; }
    .wrapper { max-width: 600px; margin: 40px auto; background: #ffffff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 24px rgba(0,0,0,0.08); }
    .header { background: #4F46E5; padding: 32px 40px; text-align: center; }
    .header h1 { color: #ffffff; margin: 0; font-size: 24px; font-weight: 700; }
    .body { padding: 40px; color: #374151; line-height: 1.7; }
    .body p { margin: 0 0 16px; font-size: 15px; }
    .btn { display: inline-block; padding: 14px 32px; background: #4F46E5; color: #ffffff !important; text-decoration: none; border-radius: 8px; font-weight: 600; font-size: 15px; margin: 8px 0 24px; }
    .footer { background: #f9fafb; padding: 24px 40px; text-align: center; color: #9ca3af; font-size: 13px; border-top: 1px solid #e5e7eb; }
    .code { font-size: 36px; font-weight: 700; letter-spacing: 8px; color: #4F46E5; text-align: center; padding: 24px; background: #EEF2FF; border-radius: 8px; margin: 16px 0; }
  </style>
</head>
<body>
  <div class="wrapper">
    <div class="header"><h1>Auth System</h1></div>
    <div class="body">${content}</div>
    <div class="footer">
      <p>© ${new Date().getFullYear()} Auth System. All rights reserved.</p>
      <p>If you didn't request this email, you can safely ignore it.</p>
    </div>
  </div>
</body>
</html>`;

const verificationEmailTemplate = (token, clientUrl) => baseTemplate(
  'Verify Your Email',
  `<p>Hi there 👋</p>
   <p>Thanks for signing up! Please click the button below to verify your email address.</p>
   <a href="${clientUrl}/verify-email/${token}" class="btn">Verify Email Address</a>
   <p>This link expires in <strong>24 hours</strong>.</p>
   <p>If the button doesn't work, paste this URL into your browser:<br>
   <small>${clientUrl}/verify-email/${token}</small></p>`
);

const passwordResetTemplate = (token, clientUrl) => baseTemplate(
  'Reset Your Password',
  `<p>You requested a password reset.</p>
   <a href="${clientUrl}/reset-password/${token}" class="btn" style="background:#DC2626;">Reset Password</a>
   <p>This link expires in <strong>1 hour</strong>.</p>
   <p>If you didn't request this, your account is safe — no changes were made.</p>`
);

const otpEmailTemplate = (otp) => baseTemplate(
  'Your Login Code',
  `<p>Your one-time login code is:</p>
   <div class="code">${otp}</div>
   <p>This code expires in <strong>10 minutes</strong>. Do not share it with anyone.</p>`
);

const magicLinkTemplate = (token, clientUrl) => baseTemplate(
  'Your Login Link',
  `<p>Click below to log in securely — no password needed.</p>
   <a href="${clientUrl}/magic-auth/${token}" class="btn" style="background:#059669;">Log In Securely</a>
   <p>This link expires in <strong>15 minutes</strong> and can only be used once.</p>`
);

module.exports = {
  verificationEmailTemplate,
  passwordResetTemplate,
  otpEmailTemplate,
  magicLinkTemplate
};
```

---

## 35. Production Deployment Checklist

```
✅ ENVIRONMENT
   □ NODE_ENV=production set
   □ All .env values set (no defaults left)
   □ JWT secrets: min 64-char random strings (use: openssl rand -hex 32)
   □ MongoDB Atlas with auth + IP whitelist
   □ HTTPS enforced (SSL/TLS certificate)
   □ Reverse proxy (nginx/Caddy) in front of Node

✅ SECURITY
   □ helmet() enabled
   □ cors() with exact origin (not *)
   □ express-rate-limit on auth routes
   □ express-mongo-sanitize enabled
   □ Passwords hashed with bcrypt (saltRounds >= 12)
   □ Refresh tokens: HttpOnly, Secure, SameSite=Strict cookies
   □ Access tokens NOT stored in localStorage (memory only)
   □ Account lockout after 5 failed attempts
   □ CSRF protection if using sessions

✅ TOKENS
   □ Access token TTL: 15 minutes max
   □ Refresh token rotation on every use
   □ Refresh token revocation on logout
   □ Token blacklist or DB lookup for critical operations

✅ EMAIL
   □ SPF, DKIM, DMARC records configured
   □ From address is a real, monitored mailbox
   □ Bounce/unsubscribe handling in place

✅ MONGODB
   □ Mongoose schema validation enabled
   □ Indexes created (email, phone, tokens)
   □ TTL index on unverified accounts
   □ Backups configured (Atlas auto-backup)
   □ No raw user input in queries

✅ MONITORING
   □ Auth event audit logs (90-day retention)
   □ Failed login rate alerts (> 10/min from same IP)
   □ Error tracking (Sentry or similar)
   □ Uptime monitoring

✅ OAUTH
   □ OAuth redirect URIs set to production domain
   □ No test credentials in production
   □ State parameter used (CSRF protection in OAuth)

✅ GDPR / COMPLIANCE
   □ Users can delete their account + data
   □ Password reset emails sent securely
   □ Audit logs stored per compliance requirements
   □ Privacy Policy updated to reflect auth methods
```

---

## 36. Complete API Endpoint Reference

| Method | Endpoint | Auth Required | Description |
|--------|----------|--------------|-------------|
| POST | `/auth/signup` | ❌ | Register with email + password |
| GET | `/auth/verify-email/:token` | ❌ | Verify email address |
| POST | `/auth/login` | ❌ | Login with email + password |
| POST | `/auth/forgot-password` | ❌ | Request password reset email |
| POST | `/auth/reset-password/:token` | ❌ | Reset password with token |
| POST | `/auth/logout` | ✅ | Logout current session |
| POST | `/auth/refresh-token` | 🍪 Cookie | Get new access token |
| POST | `/auth/logout-all` | 🍪 Cookie | Logout all devices |
| POST | `/auth/phone/send-otp` | ❌ | Send OTP to phone |
| POST | `/auth/phone/verify-otp` | ❌ | Verify OTP and login |
| GET | `/auth/google` | ❌ | Initiate Google OAuth |
| GET | `/auth/google/callback` | ❌ | Google OAuth callback |
| GET | `/auth/github` | ❌ | Initiate GitHub OAuth |
| GET | `/auth/github/callback` | ❌ | GitHub OAuth callback |
| GET | `/auth/facebook` | ❌ | Initiate Facebook OAuth |
| GET | `/auth/facebook/callback` | ❌ | Facebook OAuth callback |
| POST | `/auth/magic-link/request` | ❌ | Request magic login link |
| GET | `/auth/magic-link/verify/:token` | ❌ | Use magic link to login |
| POST | `/auth/session/login` | ❌ | Session-based login |
| POST | `/auth/session/logout` | 🍪 Session | Session logout |
| GET | `/auth/session/me` | 🍪 Session | Get current session user |
| POST | `/auth/2fa/setup` | ✅ JWT | Begin 2FA setup (get QR) |
| POST | `/auth/2fa/verify-setup` | ✅ JWT | Confirm 2FA setup |
| POST | `/auth/2fa/login` | ❌ | Login with 2FA code |
| POST | `/auth/2fa/disable` | ✅ JWT | Disable 2FA |
| POST | `/auth/webauthn/register/begin` | ✅ JWT | Begin passkey registration |
| POST | `/auth/webauthn/register/complete` | ✅ JWT | Complete passkey registration |
| POST | `/auth/webauthn/login/begin` | ❌ | Begin passkey login |
| POST | `/auth/webauthn/login/complete` | ❌ | Complete passkey login |
| POST | `/auth/api-key/generate` | ✅ JWT | Generate API key |
| DELETE | `/auth/api-key/revoke` | ✅ JWT | Revoke API key |
| GET | `/auth/saml/login` | ❌ | Initiate SAML SSO |
| POST | `/auth/saml/callback` | ❌ | SAML IdP callback |
| GET | `/auth/saml/metadata` | ❌ | SP metadata for IdP config |
| GET | `/health` | ❌ | Server health check |

---

*This README covers every major authentication pattern used in modern web development, implemented in both JavaScript and TypeScript with MongoDB as the backing store. Always conduct a security audit before deploying any authentication system to production.*