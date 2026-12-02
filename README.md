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
