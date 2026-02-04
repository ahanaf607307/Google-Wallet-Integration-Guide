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
