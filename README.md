# Event-Driven E-Commerce Architecture

## Project Overview

I built an e-commerce platform that takes a shopper from browsing products to paying with Razorpay and receiving an order confirmation email. The platform spans four repositories. A **React and TypeScript storefront** talks to three **Java and Spring Boot services** that own different parts of the purchase. **MySQL** stores each service’s records, and **Apache Kafka** carries events between services as the order moves through checkout, payment, and confirmation.

[![Storefront — React](https://img.shields.io/badge/Storefront-React-149ECA?logo=react&logoColor=white)](https://github.com/Aashirshaikh07/e-commerce-frontend)
[![Orders — Spring Boot](https://img.shields.io/badge/Orders-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)](https://github.com/Aashirshaikh07/e-commerce-spring-boot)
[![Payments — Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451?logo=razorpay&logoColor=white)](https://github.com/Aashirshaikh07/payment-service)
[![Notifications — Kafka and SMTP](https://img.shields.io/badge/Notifications-Kafka%20%2B%20SMTP-7C3AED?logo=apachekafka&logoColor=white)](https://github.com/Aashirshaikh07/notification-service)

*The storefront repository is private and requires GitHub access.* [View storefront preview](#storefront-preview)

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

## Storefront Preview

![The Forma storefront catalog with category tabs, search, and price filters](docs/images/catalog.png)

*Shoppers can browse by category, search for a product, and filter the catalog by price.*

![The My orders page showing a confirmed order and a separate order awaiting payment](docs/images/my-orders.png)

*My orders shows the latest status for each purchase and lets shoppers filter their order history.*

## Reliability by Design

A checkout crosses a browser, three backend services, Kafka, and two external providers. Each safeguard below protects a specific step when a request is retried, an event is replayed, or a dependency is unavailable.

| Failure case | Safeguard | Outcome |
|---|---|---|
| **The browser loses the order response and retries.** | The order backend matches the signed-in customer, `Idempotency-Key`, and a fingerprint of the requested items and quantities. | A matching retry returns the existing order. Stock is deducted once. If the items or quantities changed under the same key, the API returns `409 Conflict`. |
| **Kafka is unavailable after a database commit.** | The order and payment services write the state change and its outgoing event in the same MySQL transaction. Scheduled publishers retry outbox entries that are still unprocessed. | A committed event can be published when Kafka is available again. If Kafka acknowledged a send before the publisher saved completion, a retry can deliver the same `eventId` again. The order consumer commits its processed-event record with the order change. |
| **The same Razorpay capture is reported more than once.** | The webhook handler deduplicates deliveries by Razorpay event ID. Payment state checks and a unique outbox key cover repeats across webhook processing and browser verification. | A verified capture preserves `SUCCESS` and creates one logical payment-success event. Any broker replay keeps the original event ID. |
| **A capture arrives after the order was cancelled.** | The expiry worker checks Razorpay before closing a pending payment. If a verified capture still arrives after cancellation, the order consumer records it for review. | The payment can be reconciled to `SUCCESS` while the order stays `CANCELLED`. Previously restored stock stays available. |
| **Email delivery fails.** | The notification service tracks attempts in `notification_log`, retries retryable failures with backoff, and sends exhausted failures to `notification-events.DLT`. | Email can be investigated and retried independently of the order transition. If SMTP accepts the email before the database records `SENT`, a retry can send it again. |

## Run It Locally

Use **JDK 21**, **Node.js 24 LTS with npm**, **MySQL 8**, and **Docker with Compose**. Use Razorpay Test Mode for checkout and configure SMTP if you want to verify email delivery. Clone the four repositories and open a separate PowerShell terminal for each application.

### 1. Start MySQL and Kafka

Start MySQL on `localhost:3306` and create the three development databases.

```sql
CREATE DATABASE IF NOT EXISTS ecommercespring_db;
CREATE DATABASE IF NOT EXISTS payment_db;
CREATE DATABASE IF NOT EXISTS notification_db;
```

From the `payment-service` directory, start the Kafka broker. All three backend services use it at `localhost:9092`.

```powershell
docker compose up -d kafka
```

### 2. Configure and start the applications

Use each setup guide to configure the service’s local environment. Set the payment service’s `JWT_SECRET` to the signing key used by the e-commerce backend, and use the same `SERVICE_SECRET` in both services. Configure the Razorpay Test Mode credentials in the payment service and the SMTP credentials in the notification service.

| Start in this order | Local port | PowerShell command | Setup |
|---|---:|---|---|
| **E-commerce backend** | `8080` | `.\mvnw.cmd spring-boot:run` | [Backend setup](https://github.com/Aashirshaikh07/e-commerce-spring-boot#running-locally-and-testing) |
| **Payment service** | `8083` | `.\mvnw.cmd spring-boot:run` | [Payment setup](https://github.com/Aashirshaikh07/payment-service#running-locally) |
| **Notification service** | `8084` | `.\mvnw.cmd spring-boot:run` | [Notification setup](https://github.com/Aashirshaikh07/notification-service#running-the-application) |
| **Storefront** | `5173` | Run the commands below | [Frontend setup](https://github.com/Aashirshaikh07/e-commerce-frontend#running-locally-and-validation) |

From a fresh storefront checkout, copy the environment template and start Vite. The template points to the local e-commerce and payment APIs. `--strictPort` stops Vite if `5173` is already in use, so the storefront runs on the origin allowed by both APIs.

```powershell
Copy-Item .env.example .env.local
npm ci
npm run dev -- --host localhost --port 5173 --strictPort
```

### 3. Verify a purchase

1. With the e-commerce backend running on port `8080`, check that `/actuator/health` reports `UP`. [Actuator health](http://localhost:8080/actuator/health)
2. Open the storefront and sign in. If the catalog is empty, use an admin account to create a product with stock through the backend API. [Storefront](http://localhost:5173) · [Swagger UI](http://localhost:8080/swagger-ui.html)
3. Buy an in-stock product in Razorpay Test Mode and check that **My orders** shows **Confirmed**. With SMTP configured, check the confirmation email as well.
4. To test recovery from interrupted browser verification, follow the [webhook walkthrough](#checkout-to-confirmation).

## Decisions and Lessons

### Why I designed it this way

| Decision | Why it fits | Trade-off |
|---|---|---|
| **Keep orders, payments, and notifications in separate services** | The e-commerce backend owns inventory and order state. The payment service handles Razorpay and reconciliation. The notification service owns email delivery and retries. | A purchase crosses several services. When it stalls, I trace the order ID and event IDs to see which step is still pending. |
| **Use a transactional outbox for order and payment events** | The same MySQL transaction saves the business change and the event that describes it. A publisher can resume delivery after a Kafka outage. | A publisher can send the same event again if it stops after Kafka acknowledges the send. Consumers need to recognize a replay and apply the business change once. |
| **Send email after the order commits** | Confirmation email follows a committed order change. The notification service can retry an SMTP failure independently. | Order confirmation and email delivery can happen at different times. Each has its own status to check. |

### What testing taught me

- **A checkout can finish after the browser loses track of it.** In Razorpay Test Mode, I blocked the verification request and still saw the order reach `CONFIRMED`. The webhook’s `200` showed that the payment service accepted the event. Checking the same order in **My orders** showed that reconciliation had reached the customer-facing result.
- **A late capture needs a business decision as well as a payment update.** Once cancellation restores stock, a later capture can reconcile the payment to `SUCCESS` while the order stays `CANCELLED`. Recording that case for review preserves both facts and gives someone a record to act on.
