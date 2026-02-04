# Google Wallet Loyalty Integration Guide

*** Production and Test Mode *** 
1. **For Instant Testing (Add specific emails)**
   If you want to test with a few specific Gmail accounts right now:
   - Go to the Google Pay & Wallet Console.
   - Select your project.
   - On the left menu, click "Google Wallet API".
   - Find the "Test Accounts" section.
   - Add the other Gmail addresses you are using for testing.
   - Now those specific users can add the card immediately.

2. **For Go-Live (Allow EVERYONE)**
   To make it work for all customers automatically, you must request "Production Access":
   - In the same console, go to the "Google Wallet API" dashboard.
   - Look for the "Publishing Status" section.
   - Click "Request Publishing Access."
   - **Important**: Google will ask you to:
     - Complete your Business Profile.
     - Upload your logo and branding.
     - Wait for their team to review your project (usually takes 24–72 hours).

---

## 1. System Architecture & Flow

The following diagrams illustrate how the data flows between your server, the customer's phone, and Google's APIs.

### A. Creating the Card Template (LoyaltyClass)
This happens once when a Business Owner creates a card in your system.
```mermaid
sequenceDiagram
    participant BO as Business Owner
    participant API as Your Backend
    participant GW as Google Wallet API
    
    BO->>API: Create/Update Card (Logo, Desc, etc.)
    API->>API: Construct Absolute Image URLs
    API->>GW: PATCH /loyaltyClass (IssuerID.loyalty)
    GW-->>API: Success (Template Created)
    API-->>BO: Card Ready
```

### B. Adding a Pass to Wallet (LoyaltyObject)
This happens when a Customer clicks the "Add to Google Wallet" button.
```mermaid
sequenceDiagram
    participant C as Customer
    participant API as Your Backend
    participant GP as Google Pay (Link)
    participant CW as Customer's Phone
    
    C->>API: Get Wallet Link (cardId)
    API->>API: Sign JWT with Service Account Key
    API-->>C: https://pay.google.com/gp/v/save/{JWT}
    C->>GP: Click Link
    GP->>CW: Save Pass to Google Wallet
```

### C. Real-time Points Update
This happens every time a customer earns or spends points.
```mermaid
sequenceDiagram
    participant S as Staff/System
    participant API as Your Backend
    participant GW as Google Wallet API
    
    S->>API: Update Points (points: 150)
    API->>API: Update Local Database
    API->>GW: PATCH /loyaltyObject (IssuerID.UserID_CardID)
    GW-->>API: Success
    API-->>S: Done
```

---

## 2. Overall Integration Flowchart

This chart shows the decision logic for syncing data with Google Wallet.

```mermaid
graph TD
    Start([Event Occurs]) --> Type{Event Type?}
    
    Type -- Create/Update Card --> DB1[Update Local Database]
    DB1 --> GW1[Sync LoyaltyClass to Google]
    GW1 --> End1([Card Ready for Users])
    
    Type -- Customer Earns Points --> DB2[Update Local Balance]
    DB2 --> Joined{User Added to Wallet?}
    Joined -- Yes --> GW2[PATCH LoyaltyObject Balance]
    Joined -- No --> End2([Saved in DB Only])
    GW2 --> End2
    
    Type -- Customer Clicks 'Add' --> API1[Backend Signs JWT]
    API1 --> Link[Return Google Pay URL]
    Link --> User[User Saves Pass to Phone]
    User --> GW3[Google Creates LoyaltyObject]
    GW3 --> End3([Wallet Sync Active])
```

---

## 3. Prerequisites & Console Setup

### A. Create a Google Cloud Project
1.  Go to the [Google Cloud Console](https://console.cloud.google.com/).
2.  Enable the **Google Wallet API**.

### B. Create a Service Account
1.  Go to **IAM & Admin > Service Accounts**.
2.  Create an account and download the **JSON Key File** (rename to `service-account.json`).
3.  Copy the `client_email` from the JSON.

### C. Google Pay & Wallet Console
1.  Go to the [Google Pay & Wallet Console](https://pay.google.com/business/console).
2.  Get your **Issuer ID** (numeric string).
3.  **Invite Service Account**: Add your `client_email` as a **Developer** to your Issuer account.

---

## 4. Backend Implementation (Node.js)

### Dependencies
```bash
npm install googleapis jsonwebtoken uuid
```

### Core Service Logic (`googleWallet.service.js`)
```javascript
import { google } from 'googleapis';
import jwt from 'jsonwebtoken';
import fs from 'fs';
import path from 'path';

class GoogleWalletService {
    constructor() {
        this.issuerId = process.env.GOOGLE_WALLET_ISSUER_ID; // 3388...
        this.keyFilePath = path.resolve(process.cwd(), process.env.GOOGLE_APPLICATION_CREDENTIALS);
        this.credentials = JSON.parse(fs.readFileSync(this.keyFilePath, 'utf8'));
        
        const auth = new google.auth.GoogleAuth({
            keyFile: this.keyFilePath,
            scopes: ['https://www.googleapis.com/auth/wallet_object.issuer'],
        });

        this.client = google.walletobjects({ version: 'v1', auth });
    }

    /**
     * Create/Update the Card Identity (The "Class")
     */
    async createOrUpdateClass(card) {
        const classId = `${this.issuerId}.loyalty`; 
        const serverUrl = process.env.SERVER_URL.replace(/\/$/, '');
        
        const loyaltyClass = {
            id: classId,
            issuerName: card.companyName,
            programName: card.cardDesc,
            reviewStatus: 'UNDER_REVIEW',
            programLogo: {
                sourceUri: { uri: `${serverUrl}/${card.logo}` },
                contentDescription: { defaultValue: { language: 'en-US', value: 'Logo' } }
            }
        };

        try {
            await this.client.loyaltyclass.get({ resourceId: classId });
            await this.client.loyaltyclass.patch({ resourceId: classId, requestBody: loyaltyClass });
        } catch (err) {
            if (err.response?.status === 404) {
                await this.client.loyaltyclass.insert({ requestBody: loyaltyClass });
            }
        }
    }

    /**
     * Generate "Add to Wallet" JWT link
     */
    createSaveLink(customerId, cardId, points = 0) {
        const objectId = `${this.issuerId}.${customerId}_${cardId}`;
        const classId = `${this.issuerId}.loyalty`;

        const loyaltyObject = {
            id: objectId,
            classId: classId,
            state: 'ACTIVE',
            barcode: { type: 'QR_CODE', value: customerId },
            accountId: customerId,
            loyaltyPoints: {
                label: 'Points',
                balance: { int: points }
            }
        };

        const claims = {
            iss: this.credentials.client_email,
            aud: 'google',
            origins: [process.env.FRONT_END_URL],
            typ: 'savetowallet',
            payload: { loyaltyObjects: [loyaltyObject] }
        };

        const token = jwt.sign(claims, this.credentials.private_key, { algorithm: 'RS256' });
        return `https://pay.google.com/gp/v/save/${token}`;
    }
}

export const googleWalletService = new GoogleWalletService();
```

---

## 5. Important Rules
1.  **Public Images**: Google cannot see `localhost`. Images must be hosted on a public domain with `https`.
2.  **Deduplication**: Use a consistent ID format for Objects (`IssuerID.UserID_CardID`) to ensure points sync to the correct pass.
3.  **Publishing Access**: In the Google Console, you must click **"Request Publishing Access"** to move from Draft (test mode) to Live (everyone).






এই প্রজেক্টে Google Wallet ইন্টিগ্রেশনের প্রক্রিয়াটি নিচে বাংলায় সহজভাবে বোঝানো হলো:

১. গুগল কনসোল সেটআপ (প্রস্তুতি)
ইন্টিগ্রেশন শুরু করার আগে কিছু প্রাথমিক কাজ গুগল কনসোলে করতে হয়েছে:

Google Wallet API সক্রিয় করা: Google Cloud Console থেকে 'Google Wallet API' এনাবেল করা হয়েছে।
সার্ভিস অ্যাকাউন্ট তৈরি: একটি Service Account তৈরি করে সেটির JSON Key (যেমন: 
service-account.json
) ডাউনলোড করা হয়েছে। এই ফাইলটি ব্যাকএন্ডে গুগলের সাথে কথা বলার জন্য ব্যবহৃত হয়।
Issuer ID সংগ্রহ: Google Pay & Wallet Console থেকে একটি 'Issuer ID' পাওয়া গেছে, যা প্রতিটি কার্ড বা লয়্যালটি প্রোগ্রামের অনন্য পরিচয় হিসেবে কাজ করে।
২. ব্যাকএন্ডে Google Wallet সার্ভিস তৈরি
ইন্টিগ্রেশনের মূল লজিক রয়েছে 
src/app/utils/googleWallet.service.js
 ফাইলে। এটি মূলত ৪টি প্রধান কাজ করে:

Authentication (অথেনটিকেশন): সার্ভিস অ্যাকাউন্ট কি (key) ব্যবহার করে গুগলের সার্ভারের সাথে একটি সুরক্ষিত যোগাযোগ স্থাপন করে।
Create/Update Class (কার্ডের ডিজাইন তৈরি): লয়্যালটি কার্ডটি দেখতে কেমন হবে (লোগো, ব্যাকগ্রাউন্ড কালার, কোম্পানির নাম) সেটি গুগলের সার্ভারে একটি 'Class' হিসেবে সেভ করা হয়।
Save Link জেনারেশন (JWT): ব্যবহারকারী যখন 'Add to Google Wallet' বাটনে ক্লিক করে, ব্যাকএন্ড একটি স্পেশাল লিঙ্ক তৈরি করে। এই লিঙ্কে কার্ডের সব তথ্য একটি এনক্রিপ্টেড টোকেন (JWT) হিসেবে থাকে।
Points Update (পয়েন্ট আপডেট): যখনই ডাটাবেজে গ্রাহকের পয়েন্ট পরিবর্তন হয়, ব্যাকএন্ড স্বয়ংক্রিয়ভাবে Google Wallet API কল করে গ্রাহকের ফোনের কার্ডেও পয়েন্ট আপডেট করে দেয়।
৩. কাজের ধাপগুলো (Workflow)
ধাপ ১: গ্রাহকের জন্য লিঙ্ক তৈরি
যখন কোনো গ্রাহক তার ফোনে কার্ডটি সেভ করতে চায়:

ব্যাকএন্ড ওই কার্ডের লয়্যালটি ক্লাসটি গুগলের কাছে আপডেট আছে কিনা চেক করে (
createOrUpdateClass
)।
গ্রাহকের বর্তমান পয়েন্ট এবং আইডি দিয়ে 
createSaveLink
 ফাংশন একটি লিঙ্ক তৈরি করে।
এই লিঙ্কে ক্লিক করলে ব্যবহারকারীর ফোনে Google Wallet ওপেন হয় এবং গ্রাহক 'Add' বাটনে ক্লিক করে কার্ডটি সেভ করে।
ধাপ ২: পয়েন্টের সঠিক হিসাব রাখা (Syncing)
src/app/modules/businessOwner/rewardHistory/rewardHistory.service.js
 ফাইলে দেখা যায় যে:

যখনই কোনো দোকানদার বা স্টাফ গ্রাহককে পয়েন্ট দেয় (
increaseRewardPoints
), তখন ডাটাবেজে পয়েন্ট যোগ করার পাশাপাশি Google Wallet-এও ডাটা পাঠানো হয়।
googleWalletService.updatePoints ফাংশনটি কল করার মাধ্যমে গ্রাহকের ফিজিক্যাল ফোনের ডিজিটাল কার্ডেও পয়েন্ট রিয়েল-টাইমে আপডেট হয়ে যায়।
৪. কি কি তথ্য ব্যবহৃত হচ্ছে?
Issuer ID: আপনার লয়্যালটি প্রোগ্রামের আইডি।
Class ID: কার্ডের ডিজাইনের আইডি।
Object ID: প্রতিটি আলাদা গ্রাহকের কার্ডের ইউনিক আইডি (সাধারণত IssuerID.CustomerID_CardID ফর্মেটে থাকে)।
QR Code: গ্রাহকের আইডি-কে কিউআর কোড হিসেবে কার্ডে দেখানো হয় যাতে স্টাফরা এটি স্ক্যান করতে পারে।
