# Project Overview

## What Sanctum Scan is

Sanctum Scan is an initiative by Atlas Sanctum exploring an open, interoperable interface for verified economic exchange. It connects a physical-world reference—often a QR code—to a digital record describing an economic participant, resource, offer, agreement, exchange or evidence object.

The intended journey is:

```text
SCAN → IDENTIFY → UNDERSTAND → VERIFY → AGREE → EXCHANGE → RECORD → LEARN
```

The scan is a resolver, not a payment instruction by itself. A QR code may point to a merchant, product, agricultural batch, payment request, agreement, service, asset or community project. The resolved object and the user's authorisation determine what action is available.

## The problem

A payment record may show that a value was transferred, but often does not explain the economic relationship around it: who participated, what was agreed, what was delivered, which obligations remain, what evidence exists, or what happened after the exchange.

Sanctum Scan investigates the infrastructure needed to represent those relationships without replacing existing banks, mobile-money networks or payment service providers.

## Design principles

- **Open interoperability:** favour stable, documented contracts over closed QR silos.
- **Privacy by design:** resolve references without placing secrets or sensitive personal data in publicly readable QR payloads.
- **Evidence over claims:** identify who made a statement, what was reviewed, by whom, under which scope, and what remains uncertain.
- **Append-only accountability:** preserve important declarations, reviews and corrections as history rather than silently rewriting them.
- **Human authority:** keep permissions, spending authority, dispute actions and administrative decisions attributable.
- **Real-economy utility:** begin with actual merchants, farmers, buyers, cooperatives and institutions rather than speculative feature breadth.
- **Measurable flourishing:** evaluate real participant outcomes separately from activity counts and self-reported impact.

## What it is not (today)

The current repository should not be described as:

- a complete open-source financial operating system;
- a production-ready replacement for payment rails or banking infrastructure;
- a deployed network of independently verified economic identities;
- an automated KYC or biometric identity platform;
- an end-to-end agricultural traceability network;
- a live cooperative banking, lending or pooled-deposit platform;
- an AI agent with authority to move funds.

Those are, at most, research directions or later decisions—not current capabilities established by the repository.

## Current software boundary

The codebase is an existing Laravel QRPay application being extended with a bounded Sanctum Scan module. The module shares selected identity and configuration tables with the host application, but its domain services are designed not to read or write the legacy wallet and transaction tables.

The current exchange and settlement features record intent, evidence, review and status. They do not move money.

## Intended participants

- Buyers and individual users
- Merchants and service providers
- Farmers and producer groups (future pilot contexts)
- Cooperatives and community organisations (future scope)
- Platform administrators and reviewers
- Independent institutions invited to review evidence within a defined mandate
- Developers integrating with the protocol

## Initial research context

The project's initial geographic research context is Nakuru County, Kenya. Local use cases should be established through participant research and observed workflows; geography alone is not evidence of demand, product-market fit or pilot success.

## Read next

- [Architecture](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Architecture)
- [Exchange lifecycle](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Exchange-Lifecycle)
- [Roadmap and status](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Engineering-Roadmap)

## Source documents

- [Repository README](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/README.md)
- [Architecture baseline](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ARCHITECTURE.md)
