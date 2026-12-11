# mohaseri_network_msn_national_digital_business_ecosystem_platform
Mohaserei System Network (MSN) — National Digital Business Ecosystem Platform

The Mohaserei National Digital Business Ecosystem Platform (mohaserei-network-ecosystem-platform) is an enterprise-grade web platform designed to support multi-region commerce, Product Information Management (PIM), supplier and business verification, member trust scoring, USD ($) and KHR (៛) settlement, enterprise ERP, national analytics, governance/security, and multi-app experiences across Cambodia and regional partner markets.

Platform Architecture & Modules

Command Center & Dashboard:

Central overview for active regional context, exchange rate (USD / KHR), notifications, and quick entry into core workflows.

Members & Trust Score:

Tracks member onboarding status, verification tier, loyalty points, coins, and multi-factor trust profiles.

Businesses & Supplier Portal:

Manages manufacturers, suppliers, distributors, and retailers along with registration numbers, regional hubs, verification status, and compliance documentation.

Marketplace & PIM Center:

Supports product catalog management, GS1 barcode/SKU identifiers, multi-variant attributes (such as size, weight, color, pricing, and stock), wishlist/comparison lists, cart/orders, and direct sharing workflows.

Wallet & Digital Value:

Tracks points, coins, and settlement balances in USD ($) and KHR (៛) with live exchange rate configuration.

Enterprise ERP, National Analytics, AI Copilot & Governance:

Provides operational modules for enterprise workflows, provincial/regional analytics across Cambodia, assistant support, and security/compliance governance (ISO 9001, ISO 27001, ISO 27701, ISO 42001, GS1, OpenAPI 3.1, WCAG 2.1, SOC 2).

Mobile Super App Preview:

Showcases role-based mobile experiences across member, merchant/supplier, and operational views.

Localization & Regional Scope

Multilingual Interface: Designed for Khmer (KM), English (EN), Korean (KO), and Chinese (ZH), with Khmer/English typography (Noto Sans Khmer, Kantumruy Pro, Inter).

Regional Context: Supports Cambodia (KH) and international partner regions (KR, CN, ASEAN, GLOBAL) with provincial and district/commune/village hierarchy selection.

Running Locally

Serve the project directory over a local static web server so external assets and relative paths load cleanly:

python3 -m http.server 8080



Then open the platform in your browser at http://localhost:8080/mohaserei-network-ecosystem-platform/index.html.

Integration & Naming Notes

Maintain consistent Mohaserei branding and MSN identifiers across modules, documentation, and datasets.

Connect client-side sample catalogs, orders, and audit events to authenticated backend APIs, persistent databases, and verified GS1 / e-KYC services for production deployment.
