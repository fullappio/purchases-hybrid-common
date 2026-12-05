<!-- fullrevenue:readme:start -->
# FullRevenue Purchases Hybrid Common

This is FullRevenue's MIT fork of RevenueCat's `purchases-hybrid-common`: the same classes and method names, pointed at a FullRevenue server (`https://up.vocostar.com` by default, or one you host), and kept in sync with upstream.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![Maven](https://img.shields.io/maven-metadata/v?metadataUrl=https://maven.fullapp.io/io/fullapp/fullrevenue/purchases-hybrid-common/maven-metadata.xml&label=maven.fullapp.io)](https://maven.fullapp.io/io/fullapp/fullrevenue/purchases-hybrid-common/maven-metadata.xml) [![Upstream](https://img.shields.io/badge/upstream-RevenueCat%2Fpurchases--hybrid--common_21.3.0-lightgrey)](https://github.com/RevenueCat/purchases-hybrid-common)

## Install

You never install this package yourself. It is the shared native layer under FullRevenue's [Flutter SDK](https://github.com/fullappio/purchases-flutter), which pulls it in. Version 21.3.0 is published as:

| Platform | Package | Status |
|---|---|---|
| Android | `io.fullapp.fullrevenue:purchases-hybrid-common`, `-ui`, `-store-galaxy` at `21.3.0-fullrevenue` on `https://maven.fullapp.io` | forked: depends on FullRevenue's [purchases-android](https://github.com/fullappio/purchases-android) `io.fullapp.fullrevenue:purchases` |
| iOS | RevenueCat's `PurchasesHybridCommon` pods, unchanged | not forked yet: the stock iOS SDK already sends every request to `proxyURL` |
| npm | RevenueCat's packages, unchanged | not forked yet |

## Configure

```dart
// Configure the wrapper SDK, not this package: its setProxyURL and configure calls pass through this layer
// to the native SDKs. FullRevenue's Flutter SDK sets https://up.vocostar.com as the proxy by default.
await Purchases.setProxyURL("https://fullrevenue.example.com");   // self-hosted server only
await Purchases.configure(PurchasesConfiguration("goog_..."));
```

Response signatures: the Android layer trusts FullRevenue's signing key; the stock iOS SDK trusts RevenueCat's, so leave entitlement verification off until the iOS fork chain exists. Full guide: https://github.com/fullappio/fullrevenue/tree/main/docs.

## What FullRevenue adds

- **No RevenueCat hosts on Android:** this layer depends on FullRevenue's [purchases-android](https://github.com/fullappio/purchases-android) fork, whose diagnostics, paywall events and ad events honour `proxyURL`.
- **The same REST API and webhook payloads** as RevenueCat, so your backend and integrations keep working (https://github.com/fullappio/fullrevenue).

## Use with your coding agent

Coding agents can read this repository's docs and code on demand, so they use the right package and imports:

- **Context7:** https://context7.com/fullappio/purchases-hybrid-common
- **DeepWiki:** https://deepwiki.com/fullappio/purchases-hybrid-common
- **GitMCP:** https://gitmcp.io/fullappio/purchases-hybrid-common

## Links

- **Docs for this SDK:** https://github.com/fullappio/fullrevenue/tree/main/docs
- **Releases and changelog:** https://github.com/fullappio/purchases-hybrid-common/releases (tags `<upstream version>-fullrevenue`; upstream's changes are in `CHANGELOG.md`)
- **FullRevenue server and dashboard:** https://github.com/fullappio/fullrevenue
- **Fork pipeline (what we change and how upstream is merged):** https://github.com/fullappio/fullrevenue/tree/main/scripts/forks

FullRevenue is not affiliated with RevenueCat, Inc. RevenueCat's copyright notice stays in `LICENSE`; FullRevenue's changes are MIT too.

---

## Upstream README (RevenueCat's, unchanged)
<!-- fullrevenue:readme:end -->

# purchases-hybrid-common

Common files and libraries for RevenueCat's Hybrid SDKs. This repository contains 4 distinct libraries that provide shared functionality across different platforms and implementations.

## Libraries

### 1. Android (`android/`)
Contains mappings and utilities for RevenueCat hybrid SDKs to interface with the native Android library. This library provides the bridge between hybrid frameworks and the RevenueCat Android SDK, handling platform-specific implementations and data transformations.

### 2. iOS (`ios/`)
Contains mappings and utilities for RevenueCat hybrid SDKs to interface with the native iOS library. This provides the necessary bridge to connect hybrid frameworks with the RevenueCat iOS SDK, managing iOS-specific functionality and data transformations.

### 3. TypeScript (`typescript/`)
Shared TypeScript types and interfaces commonly used by both [react-native-purchases](https://github.com/RevenueCat/react-native-purchases) and [purchases-capacitor](https://github.com/RevenueCat/purchases-capacitor). This library ensures type consistency across different hybrid implementations by providing a single source of truth for common data structures, enums, and type definitions.

- **Package**: `@revenuecat/purchases-typescript-internal`
- **Purpose**: Internal shared TypeScript code for hybrid SDKs
- **Note**: Not intended for external usage

### 4. JavaScript Hybrid Mappings (`purchases-js-hybrid-mappings/`)
Contains mappings from purchases-js for use by hybrid frameworks that support web platforms. This library enables hybrid SDKs to leverage RevenueCat's web functionality through standardized mappings and interfaces.

- **Package**: `@revenuecat/purchases-js-hybrid-mappings`
- **Dependencies**: Built on top of `@revenuecat/purchases-js`
- **Purpose**: Bridge between purchases-js and hybrid implementations

## Development setup

Install [mise](https://mise.jdx.dev/), then from the repo root:

```bash
mise install
```

That installs Java, Ruby, Yarn, and SwiftLint from `mise.toml`, and Node from `.node-version`. Resolved versions are pinned in `mise.lock`.

The Yarn version is also set in the packageManager field of each `package.json`. CI installs tools from the repo root, where there is no package.json, so mise needs the version in mise.toml.

**Exceptions (not managed by mise):** Xcode for iOS work, Android SDK for local Android builds.

