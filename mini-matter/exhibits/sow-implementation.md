# Statement of Work — StockSense Implementation

*Trial Exhibit 2 (joint). Bates JX-0025 through JX-0034. Executed concurrently with the MSA on February 14, 2024.*

---

This Statement of Work ("SOW") is incorporated into and governed by the Master Subscription Agreement dated February 14, 2024 (the "MSA") between Smith Software, LLC ("Provider") and Grünfeld Präzisionstechnik GmbH ("Customer").

## 1. Scope

Provider will implement, configure, and deliver the StockSense inventory management service (the "Service") for use across Customer's two principal logistics facilities (Sindelfingen, Germany and a third-party warehouse in Memphis, Tennessee serving the North American export pipeline), with integration to Customer's existing SAP S/4HANA ERP and the Manhattan Active Warehouse Management System ("MAWMS") deployed at Customer's North American 3PL.

## 2. Schedule

| Phase | Start | End | Deliverable |
|---|---|---|---|
| Discovery | Feb 14, 2024 | Mar 7, 2024 | Discovery Memorandum |
| Configuration | Mar 8, 2024 | Apr 26, 2024 | Configured tenant |
| Integration | Apr 29, 2024 | May 31, 2024 | Working ERP and WMS connectors |
| Testing | Jun 3, 2024 | Jun 28, 2024 | UAT sign-off |
| Go-Live | Jul 8, 2024 | — | Production cutover |

The Go-Live date may be adjusted by mutual written agreement. (Slipped to July 8, 2024 from a planned June 14, 2024 by joint decision documented at PI-EML-0114.)

## 3. Technical Specifications

### 3.1 Supported integrations
SAP S/4HANA and Sage X3 (any 11.x release); Manhattan Active WMS (Cloud or Self-Hosted); Shopify, Magento, and BigCommerce (Standard tier); custom REST integrations as Statement of Work modifications.

### 3.2 Data model
StockSense maintains the system of record for SKU-level on-hand quantities, reservations, and inbound expectations. Customer ERP remains the system of record for financial valuation and master-data attribution.

### 3.3 Configuration parameters provisioned at go-live
Default reconciliation window: nightly, 00:00–04:00 local time per facility. Concurrency settings: configured for up to 100 concurrent fulfillment workers. Drift threshold alerting: 0.5% deviation per SKU per 24-hour window.

### 3.4 Performance Specifications

The Service is designed for, and Provider warrants reliable performance at, the following parameters:

| Metric | Specification |
|---|---|
| SKU volume | **Up to 20,000 SKUs** per tenant |
| Concurrent fulfillment workers | Up to 100 |
| Reconciliation latency (nightly) | < 15 minutes |
| Real-time event latency (websocket) | < 800ms p99 |
| Uptime SLA | 99.9% measured monthly, excluding scheduled maintenance |

Performance beyond the foregoing parameters is not warranted under this SOW. Customer is currently configured at approximately 11,800 active SKUs and may scale to 20,000 SKUs without modification of this SOW. Volumes above 20,000 SKUs require an Enterprise tier amendment.

### 3.5 Customer responsibilities (technical)
Customer's IT team is responsible for ERP-side and WMS-side configuration of the integration endpoints, for maintenance of credentials, and for any modifications to the default StockSense configuration parameters provisioned at go-live. Modifications to the default reconciliation window or its scheduling, in particular, may affect data consistency under load and should be coordinated with Provider's Customer Success team prior to implementation. (See MSA § 5.3.)

## 4. Acceptance

The Service shall be deemed accepted upon the earlier of (a) Customer's written sign-off following completion of UAT or (b) thirty (30) days of production use without a written notice of material deficiency.

## 5. Fees

The implementation fee of $50,000 set forth in MSA Section 2.2 covers all services in this SOW. No additional fees are payable for in-scope work.

---

*[signature blocks identical to the MSA]*

**SMITH SOFTWARE, LLC** — /s/ Sarah Smith, Founder & CEO — February 14, 2024
**GRÜNFELD PRÄZISIONSTECHNIK GmbH** — /s/ Robert Kowalski, CFO — 14 February 2024
