# Email Deliverability Checklist

A plain checklist for getting transactional and marketing email into the inbox, with links to the primary sources. Works with any email provider.

Put together while building [Elma.sh](https://elma.sh), email infrastructure for transactional email, campaigns and automation from one API and dashboard (free plan: 1,000 emails a month).

## 1. Authentication
- [ ] **SPF** record lists every service that sends as your domain, and stays under 10 DNS lookups. Spec: [RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208)
- [ ] **DKIM** signing is on, with a 2048-bit key, for every sending service. Spec: [RFC 6376](https://datatracker.ietf.org/doc/html/rfc6376)
- [ ] **DMARC** record published, starting at `p=none` with reports, then moving to `quarantine` or `reject`. Spec: [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489)
- [ ] The visible From domain aligns with the SPF or DKIM domain.

## 2. Bulk sender rules (Gmail and Yahoo)
- [ ] Read [Google's email sender guidelines](https://support.google.com/a/answer/81126) and [Yahoo's sender best practices](https://senders.yahooinc.com/best-practices/).
- [ ] Marketing email has one-click unsubscribe headers. Spec: [RFC 8058](https://datatracker.ietf.org/doc/html/rfc8058)
- [ ] Unsubscribes are honoured within two days.
- [ ] Spam complaint rate stays under 0.3% (aim for under 0.1%). Track it in [Google Postmaster Tools](https://postmaster.google.com/).

## 3. List hygiene
- [ ] Hard bounces are suppressed after the first bounce.
- [ ] Complaints and unsubscribes are suppressed across every stream, not just the one they came from.
- [ ] People who have not opened or clicked in 6 to 12 months get a re-permission email, then are removed.
- [ ] Never send to bought or scraped lists.

## 4. Separate streams
- [ ] Transactional email (receipts, password resets) and marketing email use different subdomains or IP pools, so a bad campaign cannot block password resets.
- [ ] New domains and IPs are warmed up gradually.

## 5. Content
- [ ] Every email has a plain-text part.
- [ ] Links point to your own domain, not URL shorteners.
- [ ] Images have alt text and the email still makes sense without them.

## 6. Test before you send
- [ ] Send a test to [mail-tester.com](https://www.mail-tester.com/) and fix what it flags.
- [ ] Check your domain and IPs against blocklists with [MXToolbox](https://mxtoolbox.com/).

## Contributing
Corrections and additions welcome by pull request. Primary sources preferred.

---
Maintained by Shubham Nigam, who builds [Elma.sh](https://elma.sh). Instagram [@rich.explorer_](https://www.instagram.com/rich.explorer_/) · X [@richexplorer_](https://x.com/richexplorer_)
