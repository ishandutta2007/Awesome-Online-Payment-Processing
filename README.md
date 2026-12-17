# Awesome-Online-Payment-Processing

# Top Online Payment Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Payment Gateways, Orchestration & Self-Hosted Payment Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Online Payment Processing**. These tools let businesses accept payments online—cards, wallets, bank transfers, and local methods—through hosted checkouts, APIs, or self-hosted infrastructure, balancing conversion, cost, and control.

**Examples** include Stripe, PayPal, Adyen, Square, Braintree, Checkout.com, Authorize.net, Worldpay, Mollie, Razorpay, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the orchestration and crypto layers**, though the tools solve different problems. **Hyperswitch** is the most complete open-source payments platform—a Rust-based orchestrator from Juspay with routing, vault, and reconciliation . **BTCPay Server** provides self-hosted Bitcoin/Lightning payments with zero fees . **dv-merchant** offers a high-load, non-custodial crypto payment backend . **Sapliy** provides a self-hosted Stripe alternative with double-entry ledger and webhooks . The gap versus SaaS is **card network connectivity and acquiring**—no open-source project is a registered acquirer or holds card network credentials. Open-source gives you orchestration, vaulting, and crypto rails; card acquiring still requires a licensed PSP.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe](https://stripe.com/)**  
  The developer-first payments platform with broad API surface and ecosystem. **US online rate**: 2.9% + $0.30; international cards add ~1.5%, currency conversion on top—cross-border orders can land near 4.5% all-in . Reaches 190+ countries and 135+ currencies . **Best for**: developers wanting the broadest API surface and global reach.

- **[PayPal](https://www.paypal.com/)**  
  Wallet and payment processing with strong buyer trust. **US rate**: ~3.49% + $0.49 for PayPal Checkout . Reaches 200+ countries but narrower currency support (~25) . **Best for**: businesses wanting wallet acceptance and buyer recognition at checkout.

- **[Adyen](https://www.adyen.com/)**  
  Enterprise unified commerce with **interchange-plus pricing** (from ~0.6% + €0.11 under IC++ model) . 150+ currencies with genuinely global acquiring . Onboarding is a commercial process requiring engineering time—suited for seven-figure volume . **Best for**: high-volume enterprises wanting transparent interchange-plus pricing.

- **[Square](https://squareup.com/)**  
  All-in-one POS with online payments. **Online rate**: 3.3% + $0.30 on Free plan (raised from 2.9% in January 2026) . Free POS and ecommerce tools; strong for in-person sellers . International coverage is weak—short list of countries and ~10 currencies . **Best for**: SMBs wanting integrated in-person and online payments.

- **[Braintree (PayPal)](https://www.braintree.com/)**  
  PayPal-owned PSP for apps, subscriptions, and marketplaces. **Standard rate**: 2.59% + $0.49 per transaction; Venmo 3.49% + $0.49; ACH 0.75% capped at $5; $49 monthly fee with external merchant account; $15 per chargeback . Supports 130+ currencies across 40–50 countries . **Best for**: SaaS and mobile-first businesses needing recurring billing and PayPal ecosystem integration.

- **[Checkout.com](https://www.checkout.com/)**  
  Enterprise payment platform for high-growth cross-border ecommerce. 145+ currencies with local acquiring in Europe, Asia, Middle East, and North America . Pricing often interchange-plus or tailored blended fees, attractive for merchants processing £500k+/month . **Best for**: digital-first brands and marketplaces with high cross-border volume.

- **[Authorize.net](https://www.authorize.net/)**  
  Legacy gateway trusted by 430,000+ merchants. **All-in-one plan**: $25/month + 2.9% + $0.30 per transaction; or $0.10 per transaction + daily batch fee with merchant account . Strong fraud detection tools (AVS, CVV2, risk scoring) . **Best for**: SMBs wanting a proven gateway with fraud protection.

- **[Worldpay](https://www.worldpay.com/)**  
  Enterprise payment processor serving 146 countries and 135 currencies . Processes 70–80% of UK card transactions . Gateway-first model connecting to multiple acquiring banks behind one interface—useful for routing flexibility . **Best for**: large UK/EU merchants needing scale and redundancy.

- **[Mollie](https://www.mollie.com/)**  
  European PSP for SMB and mid-market commerce. **EU rate**: 1.8% + €0.25 for EEA cards . Strong local payment method coverage (iDEAL, SEPA, Klarna) and plugin-based launches . **Best for**: European ecommerce businesses wanting broad local payment methods.

- **[Razorpay](https://razorpay.com/)**  
  India-first payment suite. **Domestic rate**: ~2% platform fee; international cards up to 3% + GST . Supports UPI, netbanking, and major Indian banks; 4.8-star user satisfaction rating . **Best for**: Indian ecommerce and SaaS companies wanting API-driven local payments.

## Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)**  
  Open-source **payments platform** (Rust-based) from Juspay—**LFX Insights score 94/100, "Excellent" health** . **Two offerings**: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries). **Architecture**: strongly typed Rust, horizontally scalable, works with external or in-house vault, integrates with connectors beyond PSPs. **Best for**: teams wanting enterprise-grade payment orchestration without vendor lock-in.

- **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)**  
  Self-hosted, open-source **Bitcoin and Lightning payment gateway** with **zero fees**, no middlemen, no KYC . **Key properties**: direct P2P payments to your wallet, self-custodial (be your own bank), Lightning integrated out of the box, CSV exports, advanced invoice management and refunds, versatile plugin system for altcoins . **WooCommerce plugin** bridges BTCPay to e-commerce stores . **Best for**: merchants wanting self-sovereign crypto payments without processor fees.

- **[dv-merchant (DV.net)](https://github.com/dv-net/dv-merchant)**  
  High-load, self-hosted **cryptocurrency payments platform** (Go 1.24, Fiber v3, PostgreSQL, Redis) . **Non-custodial**: private keys always stay on your side. **Business capabilities**: accept and send crypto without mandatory KYC/KYB, notifications/webhooks, fee management with TRON/EVM resource optimization, integrations with major CEXs (Binance, OKX, HTX, KuCoin, Bybit) . **Best for**: operators wanting a high-performance self-hosted crypto payment backend.

- **[Sapliy Fintech Ecosystem](https://github.com/Sapliy/sapliy-core)**  
  Open-source **self-hosted Stripe alternative** with three core primitives: **Payments** (intents, confirmations), **Transaction Ledger** (double-entry accounting—single source of truth), **Wallets** (logic layer over ledger), and **Webhooks** (reliable event delivery with retries and signing) . **Design rule**: balances are never updated directly—every movement is a ledger transaction, so you get auditability and correctness by default . **Tech stack**: Go 1.24+, gRPC, Docker Compose/Kubernetes. **Best for**: fintech developers wanting a self-hosted Stripe-style API with immutable ledger primitives.

### Additional Strong Open-Source Options

- **BananaCrystal Payment Gateway** — Open-source WooCommerce plugin connecting to BananaCrystal's AI agent payment platform; settles instantly with no chargebacks and no fees from 150+ countries . **Best for**: WooCommerce stores wanting fee-free crypto-rails payments; depends on BananaCrystal's hosted platform.

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration** across multiple PSPs, **Hyperswitch** is the most complete open-source option—Rust-based, LFX "Excellent" health score, modular vault/routing/reconciliation . For **self-sovereign Bitcoin/Lightning payments**, **BTCPay Server** provides zero-fee, non-custodial processing with WooCommerce integration . For **high-load crypto payment backends**, **dv-merchant** provides a modular Go stack with CEX integrations . For **Stripe-style API with double-entry ledger**, **Sapliy** offers payment intents, wallets, and webhooks on your own infrastructure . **No open-source project is a registered card acquirer**—card payments require a licensed PSP (Stripe, Adyen, Braintree) for network connectivity and acquiring.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration vs. acquiring are distinct layers**: **Hyperswitch** orchestrates across PSPs but does not acquire card payments itself . **BTCPay Server**, **dv-merchant**, and **Sapliy** handle crypto/stablecoin or ledger rails—not card acquiring . **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity, BIN sponsorship, and settlement.
- **International costs stack significantly**: Stripe's headline 2.9% + $0.30 is a US domestic rate—international cards add ~1.5%, currency conversion up to 2%, so cross-border orders can land near 4.5% all-in . Model the real blended cost, not the advertised rate.
- **Square raised rates in 2026**: Free-tier online processing moved from 2.9% + $0.30 to 3.3% + $0.30 in January 2026 . Verify current pricing before committing.
- **Crypto payment tools carry regulatory and custody risk**: BTCPay Server is self-custodial (you hold keys) . dv-merchant is non-custodial (private keys stay on your side) . Verify your jurisdiction's rules on crypto payment acceptance, KYC/AML obligations, and tax reporting before committing.

---

**Made for payment engineers, platform architects, and developers evaluating online payment processing and orchestration infrastructure.**  
Let's be honest about the gap between open-source orchestration/crypto rails and licensed card acquiring.
