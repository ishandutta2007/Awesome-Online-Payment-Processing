# Awesome-Online-Payment-Processing 🏆

## Top Online Payment Processing Ecosystem 💳

---

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Online Payment Processing Banner" width="100%">
</p>

---

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Payment Gateways, Orchestration & Self-Hosted Payment Stacks*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Online Payment Processing**. These tools let businesses accept payments online—cards, wallets, bank transfers, and local methods—through hosted checkouts, APIs, or self-hosted infrastructure, balancing conversion, cost, and control.

**Examples** include Stripe, PayPal, Adyen, Square, Braintree, Checkout.com, Authorize.net, Worldpay, Mollie, Razorpay, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the orchestration and crypto layers**, though the tools solve different problems. **Hyperswitch** is the most complete open-source payments platform—a Rust-based orchestrator from Juspay with routing, vault, and reconciliation. **BTCPay Server** provides self-hosted Bitcoin/Lightning payments with zero fees. **dv-merchant** offers a high-load, non-custodial crypto payment backend. **Sapliy** provides a self-hosted Stripe alternative with double-entry ledger and webhooks. The gap versus SaaS is **card network connectivity and acquiring**—no open-source project is a registered acquirer or holds card network credentials. Open-source gives you orchestration, vaulting, and crypto rails; card acquiring still requires a licensed PSP.

---

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## Sector Overview & Market Dynamics 📊

The **global online payment processing market** was valued at **~$89.5 billion in 2023** and is projected to reach **~$280+ billion by 2030** (CAGR ~18%), driven by e-commerce growth, digital wallet adoption, and cross-border commerce. The sector is **moderately concentrated** at the top (Stripe, Adyen, PayPal/Worldpay command ~40%+ of enterprise volume), but **highly fragmented** in the long tail with 200+ regional PSPs, niche orchestrators, and emerging local payment methods (UPI, Pix, iDEAL, Blik, etc.). Winner-take-all dynamics apply to global card acquiring (network effects, compliance moats), while orchestration and alternative rails remain open for competition.

---

## SaaS/Hosted Platforms 🏢

| Company | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Best For |
|---------|------------------------|-------------------------|----------------------------------|----------|
| **[Adyen](https://www.adyen.com/)** | Interchange++ from 0.6% + €0.11 (EU); blended ~1.5–2.5% + €0.11 | No free tier; 30-day sandbox/test mode with unlimited test transactions | **€1.3B revenue (2023)** · **~€35B market cap** | High-volume enterprises wanting transparent interchange-plus pricing, global acquiring |
| **[Stripe](https://stripe.com/)** | 2.9% + $0.30 (US domestic); +1.5% intl cards, +1% currency conversion | No free tier; unlimited test mode; $0 revenue until first live charge | **$14B+ revenue (2023)** · **~$65B valuation (2024 secondary)** | Developers wanting broadest API surface, global reach (190+ countries, 135+ currencies) |
| **[PayPal](https://www.paypal.com/)** | 3.49% + $0.49 (US PayPal Checkout); 2.59% + $0.49 (Braintree) | No free tier; Sandbox with unlimited test transactions | **$29.8B revenue (2023)** · **~$70B market cap** | Businesses wanting wallet acceptance & buyer recognition at checkout (200+ countries) |
| **[Worldpay](https://www.worldpay.com/)** | Custom/interchange-plus; gateway ~$0.10/txn + daily batch fee | No free tier; test environment available | **~$7.5B revenue (FIS segment, 2023)** · **FIS ~$35B market cap** | Large UK/EU merchants needing scale, redundancy (146 countries, 135 currencies) |
| **[Checkout.com](https://www.checkout.com/)** | Interchange-plus or tailored blended; ~£500k+/mo volume typical | No free tier; sandbox with test cards | **~$1.2B+ revenue (est. 2023)** · **~$11B valuation (2024)** | Digital-first brands & marketplaces with high cross-border volume (145+ currencies) |
| **[Square](https://squareup.com/)** | 3.3% + $0.30 online (Free plan, raised Jan 2026); 2.6% + $0.10 (Plus $29/mo) | Free POS & online plan (no monthly fee); no transaction volume cap on free tier | **$6.5B+ revenue (2023, Block)** · **~$45B market cap (Block)** | SMBs wanting integrated in-person + online payments; strong US focus (~10 currencies) |
| **[Braintree (PayPal)](https://www.braintree.com/)** | 2.59% + $0.49 standard; Venmo 3.49% + $0.49; ACH 0.75% capped $5 | No free tier; sandbox with unlimited test transactions | **Part of PayPal ($29.8B revenue)** · **PayPal ~$70B market cap** | SaaS & mobile-first businesses needing recurring billing, PayPal ecosystem |
| **[Authorize.net](https://www.authorize.net/)** | $25/mo + 2.9% + $0.30 (All-in-One); or $0.10/txn + daily batch w/ merchant account | No free tier; 30-day free trial (up to 1,000 test transactions) | **~$1.5B+ revenue (est., CyberSource/ Visa)** · **Visa ~$550B market cap** | SMBs wanting proven gateway with fraud tools (AVS, CVV2, risk scoring) |
| **[Mollie](https://www.mollie.com/)** | 1.8% + €0.25 (EEA cards); iDEAL €0.29; SEPA €0.25 | No free tier; test mode unlimited; no monthly fees | **~€200M+ revenue (est. 2023)** · **~€6.5B valuation (2022)** | European ecommerce wanting broad local methods (iDEAL, SEPA, Klarna, Bancontact) |
| **[Razorpay](https://razorpay.com/)** | ~2% domestic (UPI/cards); 3% + GST intl cards | No free tier; test mode unlimited; no setup fees | **~$150M+ revenue (est. 2023)** · **~$7.5B valuation (2022)** | Indian ecommerce/SaaS wanting API-driven local payments (UPI, netbanking) |

---

## Open-Source GitHub Projects 🌟

| Project | GitHub_Stars | Description | Best For |
|---------|-------|-------------|----------|
| **[Hyperswitch](https://github.com/juspay/hyperswitch)** [![GitHub Repo stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social)](https://github.com/juspay/hyperswitch/stargazers) | ![Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=flat&color=yellow) | Rust-based open-source **payments platform** from Juspay—LFX Insights score 94/100 "Excellent". Two offerings: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries). Horizontally scalable, works with external or in-house vault. | Teams wanting enterprise-grade payment orchestration without vendor lock-in |
| **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)** [![GitHub Repo stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social)](https://github.com/btcpayserver/btcpayserver/stargazers) | ![Stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=flat&color=yellow) | Self-hosted, open-source **Bitcoin and Lightning payment gateway** with **zero fees**, no middlemen, no KYC. Direct P2P payments to your wallet, self-custodial, Lightning integrated, CSV exports, advanced invoice management, refunds, versatile plugin system for altcoins. **WooCommerce plugin** bridges to e-commerce stores. | Merchants wanting self-sovereign crypto payments without processor fees |
| **[dv-merchant](https://github.com/dv-net/dv-merchant)** [![GitHub Repo stars](https://img.shields.io/github/stars/dv-net/dv-merchant?style=social)](https://github.com/dv-net/dv-merchant/stargazers) | ![Stars](https://img.shields.io/github/stars/dv-net/dv-merchant?style=flat&color=yellow) | High-load, self-hosted **cryptocurrency payments platform** (Go 1.24, Fiber v3, PostgreSQL, Redis). **Non-custodial**: private keys always stay on your side. Accept and send crypto without mandatory KYC/KYB, notifications/webhooks, fee management with TRON/EVM resource optimization, integrations with major CEXs (Binance, OKX, HTX, KuCoin, Bybit). | Operators wanting high-performance self-hosted crypto payment backend |
| **[Sapliy](https://github.com/Sapliy/sapliy-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/Sapliy/sapliy-core?style=social)](https://github.com/Sapliy/sapliy-core/stargazers) | ![Stars](https://img.shields.io/github/stars/Sapliy/sapliy-core?style=flat&color=yellow) | Open-source **self-hosted Stripe alternative** with three core primitives: **Payments** (intents, confirmations), **Transaction Ledger** (double-entry accounting—single source of truth), **Wallets** (logic layer over ledger), and **Webhooks** (reliable event delivery with retries and signing). Design rule: balances never updated directly—every movement is a ledger transaction. Tech: Go 1.24+, gRPC, Docker Compose/Kubernetes. | Fintech developers wanting self-hosted Stripe-style API with immutable ledger primitives |
| **[BananaCrystal Payment Gateway](https://github.com/BananaCrystal/payment-gateway)** [![GitHub Repo stars](https://img.shields.io/github/stars/BananaCrystal/payment-gateway?style=social)](https://github.com/BananaCrystal/payment-gateway/stargazers) | ![Stars](https://img.shields.io/github/stars/BananaCrystal/payment-gateway?style=flat&color=yellow) | Open-source WooCommerce plugin connecting to BananaCrystal's AI agent payment platform; settles instantly with no chargebacks and no fees from 150+ countries. | WooCommerce stores wanting fee-free crypto-rails payments; depends on BananaCrystal's hosted platform |
| **[Fusio Payment](https://github.com/apioo/fusio-payment)** [![GitHub Repo stars](https://img.shields.io/github/stars/apioo/fusio-payment?style=social)](https://github.com/apioo/fusio-payment/stargazers) | ![Stars](https://img.shields.io/github/stars/apioo/fusio-payment?style=flat&color=yellow) | Open-source payment abstraction layer for the Fusio API management platform. Supports multiple providers (Stripe, PayPal, Mollie, etc.) with unified interface. | Developers using Fusio wanting payment provider abstraction |
| **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub Repo stars](https://img.shields.io/github/stars/killbill/killbill?style=social)](https://github.com/killbill/killbill/stargazers) | ![Stars](https://img.shields.io/github/stars/killbill/killbill?style=flat&color=yellow) | Open-source subscription billing & payments platform (Java). Supports catalogs, invoicing, payment plugins (Stripe, Braintree, Adyen, etc.), dunning, multi-tenancy. Used by enterprises for complex billing. | Teams needing full-featured subscription billing with payment orchestration |
| **[Lago](https://github.com/getlago/lago)** [![GitHub Repo stars](https://img.shields.io/github/stars/getlago/lago?style=social)](https://github.com/getlago/lago/stargazers) | ![Stars](https://img.shields.io/github/stars/getlago/lago?style=flat&color=yellow) | Open-source metering & usage-based billing (Go/React). Handles complex pricing (tiered, volume, prepaid), invoicing, payments integration (Stripe, Adyen, GoCardless), customer portal. | SaaS companies needing usage-based/metered billing with payment integration |
| **[Saleor](https://github.com/saleor/saleor)** [![GitHub Repo stars](https://img.shields.io/github/stars/saleor/saleor?style=social)](https://github.com/saleor/saleor/stargazers) | ![Stars](https://img.shields.io/github/stars/saleor/saleor?style=flat&color=yellow) | Headless e-commerce platform (Python/Django/GraphQL) with built-in payment integrations (Stripe, Braintree, etc.), multi-channel, multi-currency, plugins. | Teams building custom e-commerce with flexible payment integration |

---

### Frameworks for Building Custom Systems

For **enterprise-grade payment orchestration** across multiple PSPs, **Hyperswitch** is the most complete open-source option—Rust-based, LFX "Excellent" health score, modular vault/routing/reconciliation. For **self-sovereign Bitcoin/Lightning payments**, **BTCPay Server** provides zero-fee, non-custodial processing with WooCommerce integration. For **high-load crypto payment backends**, **dv-merchant** provides a modular Go stack with CEX integrations. For **Stripe-style API with double-entry ledger**, **Sapliy** offers payment intents, wallets, and webhooks on your own infrastructure. For **subscription billing & metering**, **Kill Bill** and **Lago** provide enterprise-grade solutions. **No open-source project is a registered card acquirer**—card payments require a licensed PSP (Stripe, Adyen, Braintree) for network connectivity, BIN sponsorship, and settlement.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration vs. acquiring are distinct layers**: **Hyperswitch** orchestrates across PSPs but does not acquire card payments itself. **BTCPay Server**, **dv-merchant**, and **Sapliy** handle crypto/stablecoin or ledger rails—not card acquiring. **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity, BIN sponsorship, and settlement.
- **International costs stack significantly**: Stripe's headline 2.9% + $0.30 is a US domestic rate—international cards add ~1.5%, currency conversion up to 2%, so cross-border orders can land near 4.5% all-in. Model the real blended cost, not the advertised rate.
- **Square raised rates in 2026**: Free-tier online processing moved from 2.9% + $0.30 to 3.3% + $0.30 in January 2026. Verify current pricing before committing.
- **Crypto payment tools carry regulatory and custody risk**: BTCPay Server is self-custodial (you hold keys). dv-merchant is non-custodial (private keys stay on your side). Verify your jurisdiction's rules on crypto payment acceptance, KYC/AML obligations, and tax reporting before committing.

---

---

**Made for payment engineers, platform architects, and developers evaluating online payment processing and orchestration infrastructure.**  

Let's be honest about the gap between open-source orchestration/crypto rails and licensed card acquiring.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Online-Payment-Processing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Online-Payment-Processing&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Online-Payment-Processing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Online-Payment-Processing&type=date&legend=top-left)

---

## Support ❤️

Thank you for using **Awesome-Online-Payment-Processing**! If you find this list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and growing!

---
