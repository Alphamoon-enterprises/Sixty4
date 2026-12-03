# SIXTY4

**Generate. Secure. Simplify.**

SIXTY4 is an independent, privacy-first online utility platform for generating secure passwords, keys, tokens, identifiers, random data and practical developer utilities.

> SIXTY4 is a standalone product, independent from Smolr.

## Vision

Build a comprehensive online utility hub that makes everyday generation and developer tasks easier, while treating privacy and security as foundational product requirements.

## Product principles

- **Privacy-first:** generate sensitive values locally in the browser wherever practical.
- **Security-focused:** use cryptographically secure randomness for security-sensitive generation.
- **Free-first:** keep essential utilities accessible without registration.
- **Developer-friendly:** provide reliable APIs and integrations for advanced use cases.
- **Lightweight:** deliver a fast, responsive, mobile-first experience.
- **Transparent:** explain how each tool works and its security limitations.

## Product roadmap

### Phase 1 — Core generators

- Random password generator
- Secure passphrase generator
- Random key and secret generator
- API key and token generator
- UUID generator
- Random number generator
- Random string generator
- Hash generator (including SHA-256 where supported)

### Phase 2 — Extended utilities

- Bulk password, key and token generation
- QR code generator
- Random colour generator
- Lorem Ipsum generator
- JSON and test-data generator
- Encoding and decoding utilities
- Developer formatting and conversion tools

### Phase 3 — SIXTY4 Pro

- Advanced generation configurations
- Bulk generation and export options
- Saved presets and reusable configurations
- Ad-free experience
- Productivity features for power users and teams

### Phase 4 — Developer API

- API authentication and customer API keys
- Generation endpoints
- Usage quotas and rate limits
- Developer usage dashboard
- Paid API plans
- API documentation and SDKs

These phases describe the planned direction, not features already delivered.

## Business model

SIXTY4 will use a hybrid freemium model:

1. **Advertising:** monetise eligible free-tool traffic through suitable advertising networks.
2. **Pro subscriptions:** offer advanced features and an ad-free experience.
3. **Developer API:** provide paid API access for applications, developers and businesses.

Essential generators should remain free. Monetisation must not compromise privacy, security or usability.

## Technical direction

- **Frontend:** lightweight, responsive web application.
- **Hosting:** Cloudflare Pages.
- **Source control:** GitHub.
- **Browser-side security:** Web Crypto API.
- **Backend:** introduce only when needed for accounts, subscriptions, billing or service-side API access.
- **Data storage:** minimise collection and retention.
- **Payments:** integrate a suitable provider when paid plans are introduced.

The implementation stack may evolve as requirements are validated.

## Security and privacy requirements

- Never use `Math.random()` for security-sensitive generation.
- Use `crypto.getRandomValues()` or an appropriate Web Crypto API primitive for cryptographically secure randomness.
- Do not transmit generated passwords, private keys or secrets to our servers by default.
- Do not log sensitive generated values.
- Make bulk generation and export behaviour clear.
- Explain the intended use and limitations of every generator.
- Do not label an ordinary random string as a cryptographic key unless it meets the relevant requirements.
- Use appropriate cryptographic algorithms and key sizes; do not make unsupported security claims.
- Review dependencies and keep the application updated.

## Product experience

- Simple tools with clear inputs and outputs.
- Copy and download actions where appropriate.
- Useful defaults with advanced controls available.
- Responsive layouts for mobile, tablet and desktop.
- Accessible controls and readable explanations.
- No account requirement for basic browser-side tools.

## Project roadmap checklist

- [x] Create a standalone public GitHub repository.
- [ ] Finalise product identity and visual system.
- [ ] Research competing tools and validate demand.
- [ ] Confirm domain and trademark considerations.
- [ ] Define application architecture and implementation stack.
- [ ] Build and test the first core generators.
- [ ] Launch the free utility platform.
- [ ] Publish tool documentation and SEO-focused guides.
- [ ] Evaluate advertising monetisation.
- [ ] Introduce SIXTY4 Pro subscriptions.
- [ ] Launch developer API services.

## Repository scope

This repository is the home for the SIXTY4 product plan and future application source code. Keep SIXTY4 independent from other products and repositories.

## Project identity

- **Product:** SIXTY4
- **Category:** Online utility and developer toolkit
- **Positioning:** Privacy-first digital generation tools
- **Tagline:** Generate. Secure. Simplify.
- **Business model:** Free + Advertising + Pro + Developer API
- **Initial hosting direction:** Cloudflare Pages

---

Built with care in India. 🌴
