# DNS records explained

Three DNS records decide whether mailbox providers trust email from your domain. Here is what each one does, in plain language.

## SPF

A TXT record that lists which servers may send mail for your domain.

```text
example.com.  TXT  "v=spf1 include:_spf.your-provider.com ~all"
```

- Keep one SPF record per domain. Two records make SPF fail.
- Stay under 10 DNS lookups; every `include:` counts.

## DKIM

A public key published in DNS. Your sending service signs each message with the matching private key, so receivers can check the message wasn't altered and really came from you.

```text
s1._domainkey.example.com.  CNAME  s1.domainkey.your-provider.com.
```

## DMARC

Tells receivers what to do when SPF and DKIM don't line up with the From address, and where to send reports.

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```

Start with `p=none`, read the reports for two weeks, then move to `p=quarantine` and later `p=reject`.

## A sensible order

1. Send product email from a subdomain such as `mail.example.com`, so marketing and transactional reputation stay separate.
2. Add SPF and DKIM, then send a test and check the headers show `spf=pass` and `dkim=pass`.
3. Add DMARC at `p=none` and tighten it once the reports are clean.

[Elma](https://elma.sh) is a transactional email API that shows the exact records to add for your domain and checks them for you.

---

Maintained by Shubham Nigam, Founder of [Elma](https://elma.sh), San Francisco, California, USA. X [@richexplorer_](https://x.com/richexplorer_), Instagram [@rich.explorer_](https://www.instagram.com/rich.explorer_/).
