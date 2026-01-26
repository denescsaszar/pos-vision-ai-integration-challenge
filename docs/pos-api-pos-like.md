# Sample POS API and transaction events

This document defines a small, fictional POS API that exposes transaction-related events for integration with external systems such as vision AI or analytics services. The patterns are inspired by typical POS and fiscalization interfaces that send JSON payloads over HTTP.[web:70][web:73][web:88]

## 1. Design goals

The POS API is designed to:

- Provide near real-time visibility into the transaction lifecycle (start, item added/removed, completion).[web:82][web:87]
- Allow external systems to correlate events with a specific receipt and store.
- Be simple enough to implement in an integration proof-of-concept while remaining realistic for retail environments.[web:70][web:90]

All examples below use JSON payloads transported over HTTPS.

## 2. Core transaction events

The POS exposes four core events as HTTP POST requests to an integration endpoint:

- `TransactionStarted`
- `ItemScanned`
- `ItemVoided`
- `TransactionCompleted`[web:82][web:87]

An external system (for example, vision AI middleware) subscribes to these events via a configured webhook URL or an integration service that receives and processes the HTTP requests.

### 2.1 TransactionStarted

Triggered when a new transaction (basket) is opened at the POS.

**Endpoint (POS → integration service)**

```http
POST /integration/events/transaction-started
Content-Type: application/json
```
