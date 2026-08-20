# AI-PASS Demo Material

## 1-Minute Project Introduction

Good morning/afternoon. Our project is **AI-PASS**, a Digital Product Passport and physical authentication system.

The problem we are solving is that many products can be copied, resold, repaired, or recycled without a trusted way to verify their identity and lifecycle history.

AI-PASS connects a product's digital identity with physical authentication. A manufacturer registers a product, the system generates a product ID and QR access point, consumers can view the Digital Product Passport, and the product photo can be checked to detect whether it is genuine or counterfeit.

Today's demo is a proof-of-concept. It shows the complete pipeline using a one-product MVP.

## Demo Flow

### Step 1: Overview

Open the **Overview** page.

Say:

> This is the full AI-PASS product trust pipeline. We start with manufacturer registration, then generate a product identity, show the consumer passport, verify a physical product photo, store lifecycle events, and finally verify the event chain.

### Step 2: Manufacturer Registration

Open the **Register** page.

Say:

> First, the manufacturer registers the product. In this demo, we are registering an AI-Pass SmartWatch with a serial number, manufacturing date, warranty, carbon score, and recycling score.

Click:

**Save Product**

Say:

> Once registered, the product receives a unique product ID: AIP-2026-001. This ID becomes the common link between the QR code, Digital Product Passport, authentication, lifecycle history, and verification ledger.

### Step 3: QR / Product Identity

Point to the QR-style code.

Say:

> This QR represents the product identity. In a real deployment, scanning this QR would open the product passport. For today's prototype, the QR-style code demonstrates how the product identity is exposed to consumers.

Open the **Passport** page and click:

**View Passport**

### Step 4: Digital Product Passport

Say:

> The Digital Product Passport displays verified product data. Consumers can see the product ID, serial number, manufacturer, warranty status, carbon score, and recycling score.

Point out:

- Product ID verified
- Warranty active
- Carbon Score: 82/100
- Recycling Score: 91/100

Say:

> This proves the Digital Product Passport part of the system.

### Step 5: Physical Authentication

Open:

**Authentication**

Say:

> A QR code alone can be copied, so our project adds a physical authentication layer. In this MVP, the genuine product image contains a hidden digital watermark linked to the product ID.

Click:

**Genuine Sample**

Say:

> The system extracts the hidden watermark and compares it with the registered product ID. Since the watermark matches, the result is authentic.

Point out:

- Authentication Score: 94%
- Watermark Detected
- Product ID Match
- Reference Match
- Tampering not detected

Click:

**Counterfeit Sample**

Say:

> Now we test a lookalike product image. It appears similar visually, but it does not contain the correct hidden watermark. The system flags it as a possible counterfeit.

Point out:

- Authentication Score: 17%
- Watermark not detected
- Reference match failed
- Tampering detected

Say:

> This is the key value of AI-PASS: it is not only a QR-based passport, but also includes product authentication.

### Step 6: Lifecycle History

Open:

**Lifecycle**

Say:

> AI-PASS also stores the lifecycle of the product. This includes manufacturing, sale, warranty activation, repair, ownership transfer, and recycling.

Point out the timeline.

Optional:

Add an event:

- Event: Repair
- Description: Battery replacement completed.

Click:

**Add Event**

Say:

> This allows authorized lifecycle events to be added over time.

### Step 7: Sustainability

Open:

**Sustainability**

Say:

> The product passport also supports sustainability information. Here we show carbon score, recycling score, product age, repairs, and a simple lifecycle recommendation.

Say:

> In the one-day demo, the recommendation is rule-based. In the full version, this can be replaced with an AI model that predicts repair, reuse, or recycling recommendations.

### Step 8: Verification Ledger

Open:

**Ledger**

Say:

> For the demo, we are not claiming a full blockchain implementation. Instead, we use IndexedDB for browser storage and a hash-chained tamper-evident ledger for verification.

Explain:

> Each event is hashed together with the previous event hash. If someone changes an old event, the chain breaks. This demonstrates the same verification principle that can later be implemented using a permissioned blockchain such as Hyperledger Fabric.

Point out:

- Event hashes
- Previous hash
- Chain status verified

## 30-Second Closing

Say:

> To summarize, AI-PASS demonstrates a complete product trust pipeline. A manufacturer registers a product, the system creates a product identity, the consumer views a Digital Product Passport, the product image is authenticated, lifecycle events are tracked, and all events are linked through a tamper-evident ledger.

> Today's MVP proves the core idea. In the full prototype, this can be extended with NFC tags, stronger watermarking, trained AI authentication, blockchain integration, and multi-product support.

## Key Points To Remember

- Do not say this is a finished production system.
- Say it is a proof-of-concept or MVP.
- Emphasize the pipeline, not only the UI.
- The strongest feature is genuine vs counterfeit verification.
- Be honest that the ledger is blockchain-style hash chaining, not a full blockchain network.

## Possible Questions And Answers

### Is this a real blockchain?

Answer:

> Not in the one-day MVP. This demo uses a hash-chained tamper-evident ledger. A permissioned blockchain like Hyperledger Fabric is part of the full prototype roadmap.

### Is the watermarking production-ready?

Answer:

> No. This demo uses a lightweight hidden digital watermark to prove the authentication concept. The full version would use stronger watermarking and AI-based image verification.

### Why not just use QR codes?

Answer:

> QR codes can be copied. AI-PASS combines QR-based identity with physical product authentication, so the product itself can also be verified.

### What is the benefit for consumers?

Answer:

> Consumers can verify whether the product is genuine, check warranty status, view repair history, and understand sustainability information.

### What is the benefit for manufacturers?

Answer:

> Manufacturers can reduce counterfeiting, improve traceability, support warranty validation, and create a trusted lifecycle record for each product.

### What will be added in the full version?

Answer:

> NFC support, stronger watermark detection, trained AI authentication, real database backend, multi-product registration, user roles, and permissioned blockchain integration.

## Short Pitch

AI-PASS is a Digital Product Passport with physical authentication. It links product registration, QR access, hidden watermark verification, lifecycle tracking, sustainability data, and a tamper-evident ledger into one trust pipeline.

## Demo Checklist

- Open `index.html`
- Start with Overview
- Save product on Register page
- Open Passport
- Show QR-style product identity
- Load Genuine Sample
- Load Counterfeit Sample
- Show lifecycle timeline
- Add one lifecycle event if needed
- Show sustainability page
- Show ledger page
- End with MVP vs full prototype explanation
