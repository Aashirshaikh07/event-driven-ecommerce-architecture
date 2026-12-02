# Event-Driven E-Commerce Architecture

## Project Overview

I built an e-commerce platform that takes a shopper from browsing products to paying with Razorpay and receiving an order confirmation email. The platform spans four repositories. A **React and TypeScript storefront** talks to three **Java and Spring Boot services** that own different parts of the purchase. **MySQL** stores each service’s records, and **Apache Kafka** carries events between services as the order moves through checkout, payment, and confirmation.

![Storefront — React](https://img.shields.io/badge/Storefront-React-149ECA?logo=react&logoColor=white)
![Orders — Spring Boot](https://img.shields.io/badge/Orders-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Payments — Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451?logo=razorpay&logoColor=white)
![Notifications — Kafka and SMTP](https://img.shields.io/badge/Notifications-Kafka%20%2B%20SMTP-7C3AED?logo=apachekafka&logoColor=white)

### How the four repositories work together

1. **The storefront starts the purchase.** `e-commerce-frontend` calls the e-commerce API to browse products, manage accounts and addresses, and place orders. It calls the payment API to open Razorpay checkout and check the payment status.
2. **The e-commerce backend creates the order.** `e-commerce-spring-boot` calculates the total from catalog prices and checks available stock. It saves the pending order, stock deduction, and outgoing event in one MySQL transaction. A scheduled publisher sends that event to Kafka on `order-events`, which the payment service consumes to prepare a payment.
3. **The payment service reconciles the capture.** `payment-service` creates the Razorpay checkout order. It can verify the result submitted by the storefront or reconcile the capture from a signed Razorpay webhook. It records the successful payment and its outgoing event together, then publishes `payment-succeeded` through Kafka. The e-commerce backend consumes that event and confirms the order.
4. **The notification service sends the email.** After the order confirmation commits, the e-commerce backend publishes to `notification-events`. `notification-service` consumes the event, renders the confirmation email with Thymeleaf, and sends it through SMTP.

The storefront uses HTTP when it needs an immediate response, such as a checkout session or the latest payment status. The backend services use Kafka to react to changes independently. The order and payment services use a **transactional outbox** to keep outgoing events in MySQL until Kafka acknowledges them.

> **Verified in a local Razorpay Test Mode run.** I blocked the browser’s payment verification request and completed a test payment. Razorpay delivered the signed capture webhook, the payment service reconciled it, and the order reached `CONFIRMED`.

## System Architecture

The React storefront talks to the e-commerce and payment APIs over HTTP. The three Spring Boot services exchange order, payment, and notification events through Kafka. Each backend owns the MySQL records for its part of the workflow.

```mermaid
flowchart TB
    Shop["React storefront"]
    Orders["E-commerce backend"]
    Pay["Payment service"]
    Notify["Notification service"]
    Gateway["Razorpay"]
    Mail["SMTP server"]

    subgraph Kafka["Apache Kafka"]
        Created["order-events"]
        Outcomes["payment-succeeded / payment-failed"]
        Email["notification-events"]
    end

    Shop -->|Catalog, accounts, orders| Orders
    Shop -->|Checkout, verification, status| Pay
    Shop -->|Opens hosted checkout| Gateway
    Pay -->|Creates checkout and checks captures| Gateway
    Gateway -->|Signed webhooks| Pay

    Orders -.-> Created
    Created -.-> Pay
    Pay -.-> Outcomes
    Outcomes -.-> Orders
    Orders -.-> Email
    Email -.-> Notify

    Orders --> OrderDB[("MySQL · Commerce records")]
    Pay --> PayDB[("MySQL · Payment records")]
    Notify --> NotifyDB[("MySQL · Notification log")]
    Notify -->|Sends email| Mail
```

*Dashed arrows show Kafka events. Solid arrows show direct calls and database access.*

### What each repository owns

| Component | Responsibility | Source |
|---|---|---|
| **Storefront** | Product browsing, cart, checkout, and payment status recovery. | [e-commerce-frontend](https://github.com/Aashirshaikh07/e-commerce-frontend) |
| **E-commerce backend** | Accounts, catalog prices, inventory, and the order lifecycle. Decides whether an order can be confirmed or cancelled. | [e-commerce-spring-boot](https://github.com/Aashirshaikh07/e-commerce-spring-boot) |
| **Payment service** | Razorpay checkout, payment attempts, and verified capture. Records payment outcomes and publishes them through Kafka. | [payment-service](https://github.com/Aashirshaikh07/payment-service) |
| **Notification service** | Email templates, SMTP delivery, and a record of delivery attempts. Consumes confirmation, cancellation, welcome, and password-reset events. | [notification-service](https://github.com/Aashirshaikh07/notification-service) |

### Where the service boundaries matter

- **Payment success and order confirmation have different owners.** The payment service can record `SUCCESS` after verifying a Razorpay capture. The e-commerce backend decides what that capture means for the order. If the order was already cancelled and its stock restored, it stays `CANCELLED` and the late capture is recorded for review.
- **Email follows the order commit.** The e-commerce backend publishes the notification request after the order change commits. The notification service tracks and retries email delivery separately, so an SMTP failure can be handled without repeating the order transition.

## Checkout to Confirmation

### Normal checkout

The storefront submits the selected items and an idempotency key to the e-commerce backend. The backend creates a `PENDING` order, deducts stock, and publishes the order event through its outbox. Once the payment service has prepared the payment, the storefront opens Razorpay Checkout. After checkout, the browser submits the result to `POST /payments/verify`. The payment service verifies the capture and publishes `payment-succeeded`. The e-commerce backend consumes that event and confirms the order.

### When browser verification is interrupted

In a local Razorpay Test Mode run, I blocked `POST /payments/verify` in Chrome DevTools and completed a test payment. The payment service accepted a signed `payment.captured` webhook through ngrok. Its worker verified the capture with Razorpay, recorded payment success, and wrote the outgoing event in the same transaction. The order still reached `CONFIRMED`.

```mermaid
sequenceDiagram
    participant Browser as Storefront
    participant Razorpay
    participant Pay as Payment service
    participant Kafka
    participant Orders as E-commerce backend

    Note over Browser,Razorpay: Shopper completes a Test Mode payment
    par Browser callback
        Browser -x Pay: POST /payments/verify blocked in DevTools
    and Webhook delivery
        Razorpay->>Pay: Signed payment.captured via ngrok
        Pay->>Pay: Verify signature and store the event
        Pay-->>Razorpay: HTTP 200
    end
    Pay->>Razorpay: Fetch the captured payment
    Razorpay-->>Pay: Payment details
    Pay->>Pay: Commit SUCCESS and the outbox event
    Pay->>Kafka: Publish payment-succeeded
    Kafka->>Orders: Deliver payment-succeeded
    Orders->>Orders: Commit CONFIRMED
    Browser->>Orders: Refresh My orders
    Orders-->>Browser: Confirmed order
```

| Where to check | What the result shows |
|---|---|
| Browser DevTools | The browser's `POST /payments/verify` request was blocked. |
| ngrok inspector | `POST /api/webhooks/razorpay` returned `200`, confirming the payment service accepted the delivery for processing. |
| **My orders** | The same order reached **Confirmed**, showing the order backend applied the payment outcome. |

To reproduce it, configure the signed `payment.captured` webhook in Razorpay Test Mode, block only the browser verification request, and complete checkout. Match the webhook's event ID to the stored delivery or worker log, then check the order in **My orders**. Remove the DevTools blocking rule after the run. [Razorpay Test Mode setup and verification](https://github.com/Aashirshaikh07/payment-service#verify-a-webhook-in-razorpay-test-mode)

## Reliability by Design

A checkout crosses a browser, three backend services, Kafka, and two external providers. Each safeguard below protects a specific step when a request is retried, an event is replayed, or a dependency is unavailable.

| Failure case | Safeguard | Outcome |
|---|---|---|
| **The browser loses the order response and retries.** | The order backend matches the signed-in customer, `Idempotency-Key`, and a fingerprint of the requested items and quantities. | A matching retry returns the existing order. Stock is deducted once. If the items or quantities changed under the same key, the API returns `409 Conflict`. |
| **Kafka is unavailable after a database commit.** | The order and payment services write the state change and its outgoing event in the same MySQL transaction. Scheduled publishers retry outbox entries that are still unprocessed. | A committed event can be published when Kafka is available again. If Kafka acknowledged a send before the publisher saved completion, a retry can deliver the same `eventId` again. The order consumer commits its processed-event record with the order change. |
| **The same Razorpay capture is reported more than once.** | The webhook handler deduplicates deliveries by Razorpay event ID. Payment state checks and a unique outbox key cover repeats across webhook processing and browser verification. | A verified capture preserves `SUCCESS` and creates one logical payment-success event. Any broker replay keeps the original event ID. |
| **A capture arrives after the order was cancelled.** | The expiry worker checks Razorpay before closing a pending payment. If a verified capture still arrives after cancellation, the order consumer records it for review. | The payment can be reconciled to `SUCCESS` while the order stays `CANCELLED`. Previously restored stock stays available. |
| **Email delivery fails.** | The notification service tracks attempts in `notification_log`, retries retryable failures with backoff, and sends exhausted failures to `notification-events.DLT`. | Email can be investigated and retried independently of the order transition. If SMTP accepts the email before the database records `SENT`, a retry can send it again. |
