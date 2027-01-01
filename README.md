<p align="center">
  <a href="https://github.com/Mindbaz/awesome-opensource-email/">
    <img src="https://github.com/Mindbaz/awesome-email/blob/main/assets/icone.png" alt="Awesome Opensource Email">
  </a>
</p>

# awesome-opensource-email with stars

Awesome Opensource Email Resources

A curated list of resources on Email tools, server, framework, technology...

## Sponsors

<p align="center">
  <a href="https://www.sweego.io/" target="_blank">
    <img src="https://www.sweego.io/wp-content/uploads/2023/12/logo_sweego.svg" alt="Sweego Logo" width="300">
  <br>Sweego is a multichannel notification platform for developers
  </a>
</p>
<br>
<p align="center">
  <a href="https://www.sweego.io/" target="_blank">
    <img src="https://www.mindbaz.com/wp-content/uploads/2024/02/mindbaz-bleu.png" alt="Mindbaz Logo" width="300">
  <br>Mindbaz is an email marketing service provider
  </a>
</p>

## Table of Contents

* [Sending](#sending)
  * [SMTP Server](#smtp-server)
  * [Email Testing Application](#email-testing-application)
  * [IMAP/POP Server](#imappop-server)
  * [JMAP Server & others](#jmap-server--others)
  * [Complete Email Server](#complete-email-server)
  * [SPAM Filtering](#spam-filtering)
  * [Inbox API](#inbox-api)
  * [Forwarding](#forwarding)
  * [SMTP Testing](#smtp-testing)
  * [Inbound](#inbound)
* [Deliverability](#deliverability)
  * [Email Verification](#email-verification)
  * [Reputation](#reputation)
* [Email Platform](#email-platform)
  * [Marketing Platform](#marketing-platform)
  * [Newsletter Platform](#newsletter-platform)
  * [Email API](#email-api)
* [Code](#code)
  * [Framework](#framework)
  * [Templating](#templating)
  * [Library](#library)
  * [Other](#other)
* [Editing](#editing)
  * [Email Builder & Visual Editing Component](#email-builder--visual-editing-component)
* [Email Solution](#email-solution)
  * [Groupware / Webmail](#groupware--webmail)
  * [CLI](#cli)
* [Security](#security)
  * [Security Check](#security-check)
  * [DMARC](#dmarc)
  * [Privacy](#privacy)
* [Disposable emails domain list](#disposable-emails-domain-list)
* [Other](#other)

## Sending

### SMTP Server

* [Postal](https://github.com/postalserver/postal) ⭐ 17,054 | 🐛 119 | 🌐 Ruby | 📅 2026-12-31 - A fully featured open source mail delivery platform for incoming & outgoing e-mail
* [Maddy](https://github.com/foxcpp/maddy) ⭐ 6,154 | 🐛 135 | 🌐 Go | 📅 2026-12-30 -  Composable all-in-one mail server - `GPLv3`, `Go`
* [Cuttlefish](https://github.com/mlandauer/cuttlefish) ⭐ 1,626 | 🐛 151 | 🌐 Ruby | 📅 2024-06-27 - Transactional email server with a lovely web interface - `AGPLv3`, `Ruby`
* [James](https://github.com/apache/james-project) ⭐ 1,058 | 🐛 26 | 🌐 Java | 📅 2027-01-01 - James stands for Java Apache Mail Enterprise Server! - `Apache License Version 2.0`, `Java`
* [Chasquid](https://github.com/albertito/chasquid) ⭐ 982 | 🐛 9 | 🌐 Go | 📅 2026-12-24 - SMTP (email) server with a focus on simplicity, security, and ease of operation - `Ruby`
* [Zone-MTA](https://github.com/zone-eu/zone-mta) ⭐ 677 | 🐛 42 | 🌐 JavaScript | 📅 2026-12-18 - Modern outbound MTA cross platform and extendable server application - `Nodejs`
* [SMTPRelay](https://github.com/decke/smtprelay) ⭐ 648 | 🐛 7 | 🌐 Go | 📅 2026-12-31 -  Simple Golang SMTP relay/proxy server - `MIT`, `Go`
* [KumoMTA](https://github.com/KumoCorp/kumomta) ⭐ 613 | 🐛 172 | 🌐 Rust | 📅 2026-12-30 - The first Open-Source high-performance MTA developed from the ground-up for high-volume email sending environments. - `Rust`, `Lua`
* [MailWhale](https://github.com/muety/mailwhale) ⚠️ Archived - A bring-your-own-SMTP-server mail relay with REST API and web UI
* [DragonFly](https://github.com/corecode/dma) ⭐ 268 | 🐛 60 | 🌐 C | 📅 2026-08-30 - A small MTA for home and office use - `Linux`, `UNIX`, `BSD`, `C`
* [Postfix](http://www.postfix.org/) - The most famous email server - `IPL-1.0`, `C`
* [Haraka](https://haraka.github.io/) - A modern, high performance, flexible SMTP server - `Nodejs`
* [hMailServer](https://www.hmailserver.com/) - A user friendly IMAP, SMTP and POP3 server with admin GUI and spam protection. - `Windows`, `AGPLv3`, `C++`
* [EmailRelay](https://emailrelay.sourceforge.net/) - A small SMTP and POP3 server that is easy to configure - `Windows`, `Linux`, `OpenWrt`, `GPLv3`, `C++`

### Email Testing Application

* [Maildev](https://github.com/maildev/maildev) ⭐ 6,180 | 🐛 36 | 🌐 TypeScript | 📅 2026-12-29 -  mailbox SMTP Server + Web Interface for viewing and testing emails during development.
* [SMTP4dev](https://github.com/rnwood/smtp4dev) ⭐ 4,051 | 🐛 20 | 🌐 Lua | 📅 2026-12-30 - the fake smtp email server for development and testing
* [Inbucket](https://github.com/inbucket/inbucket) ⭐ 2,323 | 🐛 32 | 🌐 Go | 📅 2026-12-12 - Disposable webmail server (similar to Mailinator) with built in SMTP, POP3, RESTful servers; no DB required.
* [Opentrashmail](https://github.com/HaschekSolutions/opentrashmail) ⭐ 978 | 🐛 2 | 🌐 PHP | 📅 2026-12-14 - Selfhosted trashmail solution - Receive Emails via Web UI, JSON API and RSS feed
* [Blackhole](https://github.com/kura/blackhole) ⭐ 61 | 🐛 3 | 🌐 Python | 📅 2022-10-28 -  Blackhole is an MTA written on top of asyncio, utilising async and await statements that dumps all mail it receives to /dev/null.
* [TestMSG](https://github.com/yaroslaff/testmsg) ⭐ 7 | 🐛 0 | 🌐 Python | 📅 2026-01-21 - Generate RFC-compliant e-mail messages for sending over SMTP. DKIM signed (optionally). - `MIT`, `Python`
* [inbox-otp](https://github.com/stavares843/inbox-otp) ⭐ 0 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-12 - Waits for the email an end-to-end test triggered in Mailpit, MailHog or an IMAP mailbox and returns the one-time code or link from it, with a Playwright fixture and Cypress commands - `MIT`, `TypeScript`

### IMAP/POP Server

* [Dovecot](https://github.com/dovecot/core) ⭐ 1,318 | 🐛 37 | 🌐 C | 📅 2027-01-01 -  Dovecot mail server
* [James](https://github.com/apache/james-project) ⭐ 1,058 | 🐛 26 | 🌐 Java | 📅 2027-01-01 - James stands for Java Apache Mail Enterprise Server! - `Apache License Version 2.0`, `Java`
* [Cyrus](https://github.com/cyrusimap/cyrus-imapd) ⭐ 659 | 🐛 358 | 🌐 C | 📅 2026-12-31 - Cyrus IMAP is an email, contacts and calendar server
* [Wildduck](https://wildduck.email/) -  Modern mail server software for IMAP and POP3. Modern being scalable, Unicode-first, and API-controlled

### JMAP Server & others

* [JMAP](https://github.com/jmapio/jmap) ⭐ 1,395 | 🐛 32 | 🌐 Makefile | 📅 2026-12-14 -  JSON Meta Application Protocol Specification (JMAP) Specification
* [James](https://github.com/apache/james-project) ⭐ 1,058 | 🐛 26 | 🌐 Java | 📅 2027-01-01 - James stands for Java Apache Mail Enterprise Server! - `Apache License Version 2.0`, `Java`
* [Bulwark legacy-proxy](https://github.com/bulwarkmail/legacy-proxy) ⭐ 54 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-30 - JMAP server that sits in front of an existing IMAP/SMTP/ManageSieve/CardDAV stack, so JMAP clients work without migrating the mail - `AGPLv3`, `TypeScript`
* [JMAP Mail for Home Assistant](https://github.com/bulwarkmail/homeassistant-jmap) ⭐ 10 | 🐛 2 | 🌐 Python | 📅 2026-12-30 - Home Assistant integration for any JMAP server: push new-mail events, send mail, unread sensors - `MIT`, `Python`
* [Gomap](https://github.com/cwinters8/gomap) ⭐ 4 | 🐛 5 | 🌐 Go | 📅 2026-06-04 -  Go module for interfacing with JMAP servers
* [Bulwark JMAP Mail for WordPress](https://github.com/bulwarkmail/wordpress-jmap) ⭐ 2 | 🐛 0 | 🌐 PHP | 📅 2026-12-30 - WordPress plugin that sends `wp_mail()` through a JMAP server instead of SMTP - `AGPLv3`, `PHP`

### Complete Email Server

* [Docker Mailserver](https://github.com/docker-mailserver/docker-mailserver) ⭐ 19,839 | 🐛 3 | 🌐 Shell | 📅 2026-12-30 -  Production-ready fullstack but simple mail server (SMTP, IMAP, LDAP, Antispam, Antivirus, etc.) running inside a container.  - `MIT`
* [Stalwart](https://github.com/stalwartlabs/mail-server) ⭐ 17,417 | 🐛 31 | 🌐 Rust | 📅 2026-12-29 -  Secure & Modern All-in-One Mail Server (IMAP, JMAP, POP3, SMTP) - `GNU AGPLv3` & `Stalwart Enterprise License 1.0 (SELv1) Agreement`, `Rust`
* [Mailinabox](https://github.com/mail-in-a-box/mailinabox) ⭐ 15,497 | 🐛 619 | 🌐 Python | 📅 2026-12-25 - Mail-in-a-Box helps individuals take back control of their email by defining a one-click, easy-to-deploy SMTP+everything else server: a mail server in a box.
* [Mailu](https://github.com/Mailu/Mailu) ⭐ 7,715 | 🐛 79 | 🌐 Python | 📅 2027-01-01 -  Insular email distribution - mail server as Docker images
* [Mox](https://github.com/mjl-/mox) ⭐ 6,025 | 🐛 236 | 🌐 Go | 📅 2026-12-25 -  modern full-featured open source secure mail server for low-maintenance self-hosted email - `MIT`, `Go`
* [Forward Email](https://github.com/forwardemail/forwardemail.net) ⭐ 1,749 | 🐛 32 | 🌐 JavaScript | 📅 2027-01-01 - All-in-one 100% open-source mail server alternative to Gmail/Mailchimp/Sendgrid (IMAP, POP3, SMTP, CalDAV) - `BUSL-1.1` & `MPL-2.0`, `JavaScript`
* [Zimbra Open Source Edition](https://github.com/Zimbra/zm-build) ⭐ 253 | 🐛 13 | 🌐 Perl | 📅 2026-12-24 - A full featured email service.
* [Excision-Mail](https://github.com/Excision-Mail/Excision-Mail) ⭐ 161 | 🐛 11 | 🌐 Jinja | 📅 2022-10-30 -  Fullstack, security focused, personal mail server based on OpenSMTPD for OpenBSD `ISC License`
* [Erooster Email Server](https://github.com/erooster-mail/erooster) ⭐ 61 | 🐛 77 | 🌐 Rust | 📅 2026-08-28 -  A mail suite written in rust meant to be easy to use.
* [iRedMail](https://iredmail.org/) - Open Source Mail Server Solution
* [Modoboa](https://modoboa.org/en/) - Modoboa brings together Open Source's finest in a single interface.

### SPAM Filtering

* [Rspamd](https://github.com/rspamd/rspamd) ⭐ 2,591 | 🐛 305 | 🌐 C | 📅 2027-01-01 - Advanced spam filtering system and email processing framework.
* [Spamscope](https://github.com/SpamScope/spamscope) ⭐ 314 | 🐛 1 | 🌐 Python | 📅 2025-08-06 -  Fast Advanced Spam Analysis Tool.
* [AgentJ](https://github.com/Probesys/agentj) ⭐ 34 | 🐛 94 | 🌐 PHP | 📅 2026-12-31 -  AgentJ is a free software anti-spam solution with human authentication and admin panel - `AGPL`, `PHP`
* [Guardian](https://github.com/Mailuminati/Guardian) ⭐ 19 | 🐛 6 | 🌐 Go | 📅 2026-03-12 -  Fast and privacy-preserving email threat detection with shared intelligence.
* [Spammish](https://github.com/nickfrench-gtm/spammish) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-02 - Local-first Gmail filtering that uses deterministic evidence scoring to move unwanted email into a recoverable Abyss label - `MIT`, `JavaScript`
* [ASSP](https://sourceforge.net/p/assp/wiki/Main_Page/) - The Anti-Spam SMTP Proxy (ASSP).
* [Spamassassin](https://spamassassin.apache.org/) - Open Source anti-spam platform - `Apache License Version 2.0`, `Perl`, `C`
* [Proxmox Mail Gateway](https://www.proxmox.com/en/proxmox-mail-gateway/overview) - Full-featured, open-source mail proxy and protects your mail server from spam, viruses, trojans, and phishing emails - `GNU AGPLv3`

### Inbox API

### Forwarding

* [Anonaddy](https://github.com/anonaddy/anonaddy) ⭐ 4,996 | 🐛 63 | 🌐 PHP | 📅 2026-12-23 -  Anonymous email forwarding

### SMTP Testing

* [MailHog](https://github.com/mailhog/MailHog) ⭐ 16,226 | 🐛 254 | 🌐 Go | 📅 2024-02-13 - Web and API based SMTP testing  - `MIT`, `Go`
* [MailPit](https://github.com/axllent/mailpit) ⭐ 11,332 | 🐛 1 | 🌐 Go | 📅 2027-01-01 - An email and SMTP testing tool with API for developers  - `MIT`, `Go`
* [MailCrab](https://github.com/tweedegolf/mailcrab) ⭐ 1,009 | 🐛 4 | 🌐 Rust | 📅 2027-01-01 - Email test server for development, written in Rust - `Apache License`, `Rust`
* [Robin](https://github.com/mimecast/robin) ⭐ 18 | 🐛 6 | 🌐 Java | 📅 2025-10-10 -  Debug and development tool for MTA architects! Robin is a highly configurable SMTP client for testing and debugging SMTP servers. - `Java`, `Apache License 2.0`
* [MailKite Server](https://github.com/mailkite/server) ⭐ 9 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-22 - Programmable mail server for apps and AI agents: Haraka-based SMTP (MX + submission), IMAP server, SQLite backend and web console; self-hosted via Docker Compose - `AGPL-3.0`, `Nodejs`
* [MailCatcher](https://mailcatcher.me/) - Catches mail and serves it via a webui  - `MIT`, `Ruby`

### Inbound - Mail Parser

* [Mail-Parser](https://github.com/SpamScope/mail-parser) ⭐ 461 | 🐛 0 | 🌐 Python | 📅 2026-12-31 -  A tool that parses emails by enhancing the Python standard library, extracting all details into a comprehensive object. `Apache License 2.0`, `Python`
* [Libratom](https://github.com/libratom/libratom) ⭐ 130 | 🐛 7 | 🌐 Python | 📅 2026-01-31 -  Python library and supporting utilities to parse and process PST and mbox email sources  - `MIT`, `Python`
* [Inbound SMTP to Webhook](https://github.com/sendbetter/inbound-email) ⭐ 77 | 🐛 0 | 🌐 JavaScript | 📅 2025-10-09 - Receive email and sent parsed content/headers to webhook, attachments to S3.

## Deliverability

### Email Verification

* [EmailValidator](https://github.com/egulias/EmailValidator) ⭐ 11,645 | 🐛 52 | 🌐 PHP | 📅 2026-12-28 - PHP Email address validator
* [Mailchecker](https://github.com/FGRibreau/mailchecker) ⭐ 1,933 | 🐛 4 | 🌐 PHP | 📅 2026-12-29 - Cross-language email validation. Backed by a database of over 55 000 throwable email domains.
* [Email-Verifier](https://github.com/AfterShip/email-verifier) ⭐ 1,679 | 🐛 15 | 🌐 Go | 📅 2026-12-31 - A Go library for email verification without sending any emails.  - `MIT`, `Go`
* [python-email-validator](https://github.com/JoshData/python-email-validator) ⭐ 1,467 | 🐛 18 | 🌐 Python | 📅 2026-12-01 -  A robust email syntax and deliverability validation library for Python.  `The Unlicense`, `Python`
* [Truemail](https://github.com/truemail-rb/truemail) ⭐ 1,303 | 🐛 3 | 🌐 Ruby | 📅 2026-10-16 - Configurable framework agnostic plain Ruby email validator/verifier. Verify email via Regex, DNS, SMTP and even more. Be sure that email address valid and exists.  - `MIT`, `Ruby`
* [email-validator-js](https://github.com/devmehq/email-validator-js) ⚠️ Archived -  Verify email address checking MX records, and SMTP connection, check for disposable email addresses and free email providers. - `MIT`, `Typescript`
* [validate-email](https://github.com/centminmod/validate-emails) ⭐ 104 | 🐛 4 | 📅 2026-06-24 -  Self-hosted email verification script to clean up bad invalid email address lists. Supports various commercial email verification provider APIs all in one script - `PHP`
* [CustomerOS MailSherpa](https://github.com/customeros/mailsherpa) ⭐ 27 | 🐛 1 | 🌐 Go | 📅 2025-03-10 - A CLI for verifying email address deliverability over SMTP without sending an email. - `AGPL-3.0`, `Go`
* [Selfsend - email-sanitizer-api](https://github.com/SelfSend/email-sanitizer-api) ⭐ 8 | 🐛 35 | 🌐 Rust | 📅 2025-08-19 - A high-performance and secure REST/GraphQL API built with Rust, MongoDB & Redis for cleaning email subscriber lists. Maintains sender reputation by validating, deduplicating, and pruning inactive emails.  - `MIT`, `Rust`
* [BounceLens go-email-check](https://github.com/bouncelens/go-email-check) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-03 - A Go library and Docker image that checks email addresses for bad format, dead domains, typos and disposable domains. No SMTP connection. - `MIT`, `Go`
* [email-check-lite](https://github.com/tidybytetools/email-check-lite) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-16 - A Python command-line tool that checks a list of email addresses: address shape, MX records, disposable domains, role addresses and domain typos, with a suggested fix. No SMTP connection. - `MIT`, `Python`
* [Reacher](https://github.com/reacherhq) - Check if an email exists without sending any email. - `Dual Licence Commercial/AGPL`, `Rust`

### Reputation

* [Google Postmaster Datas](https://github.com/Mindbaz/python-gpostmaster-domains-datas) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-09-03 - Downloads and flattends datas from Google Postmaster Tools (GPT)
* [Python Hetrixtools Blacklist](https://github.com/Mindbaz/python-hetrixtools-blacklist) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2023-03-06 - Tool to retrieve @hetrixtools data from their API and store them in flat file or in a database

## Email Platform

### Marketing Platform

* [Mautic](https://github.com/mautic/mautic) ⭐ 11,315 | 🐛 499 | 🌐 PHP | 📅 2027-01-01 - Open Source Marketing Automation Software
* [Plunk](https://github.com/useplunk/plunk) ⭐ 5,697 | 🐛 39 | 🌐 TypeScript | 📅 2026-12-31 - Open-Source Email Platform - `GNU Affero General Public License v3.0`, `typescript`
* [Sendportal](https://github.com/mettle/sendportal) ⭐ 2,198 | 🐛 54 | 🌐 PHP | 📅 2026-10-22 - Open-source self-hosted email marketing. Manage your own newsletters at a fraction of the cost.
* [Xem](https://xem.email/) - Open-source email marketing with campaigns, editable templates, contact lists, and bring-your-own SMTP delivery. ([Source code](https://github.com/mailxem/xem.go)) - `GPLv3`, `Go`, `TypeScript`

### Newsletter Platform

* [Listmonk](https://github.com/knadh/listmonk) ⭐ 24,939 | 🐛 60 | 🌐 Go | 📅 2027-01-01 - High performance, self-hosted, newsletter and mailing list manager with a modern dashboard. Single binary app.
* [Mailtrain](https://github.com/Mailtrain-org/mailtrain) ⭐ 5,745 | 🐛 119 | 🌐 JavaScript | 📅 2026-12-01 -  Self hosted newsletter app
* [Notifuse](https://github.com/Notifuse/notifuse) ⭐ 2,351 | 🐛 7 | 🌐 Go | 📅 2027-01-01 - Notifuse is an open-source & modern emailing platform - `GNU Affero General Public License v3.0`, `go`, `typescript`
* [Keila](https://github.com/pentacent/keila) ⭐ 2,285 | 🐛 102 | 🌐 Elixir | 📅 2027-01-01 - Keila is an Open Source alternative to newsletter tools like Mailchimp or Sendinblue.
* [phplist3](https://github.com/phpList/phplist3) ⭐ 888 | 🐛 82 | 🌐 PHP | 📅 2026-12-29 - Fully functional Open Source email marketing manager for creating, sending, integrating, and analysing email campaigns and newsletters.
* [RSS2Newsletter](https://github.com/ElliotKillick/rss2newsletter) ⭐ 282 | 🐛 6 | 🌐 Python | 📅 2024-08-17 - Convert RSS/Atom feed to email newsletters - `GNU Affero General Public License v3.0`, `Python`
* [MailCarrier](https://github.com/mailcarrierapp/mailcarrier) ⭐ 163 | 🐛 2 | 🌐 PHP | 📅 2026-07-16 - Mailing platform with templates and logs included. - `MIT`, `php`, `Laravel`
* [Ownlist](https://github.com/pfstr/ownlist) ⭐ 14 | 🐛 0 | 🌐 TypeScript | 📅 2026-09-23 - Serverless newsletter on your own Cloudflare account (Workers + D1): signup form, one-click unsubscribe, queued campaigns, RSS-to-email; bring your own email API. - `MIT`, `typescript`, `Cloudflare Workers`

### Email API

* [Hyvor](https://github.com/hyvor/) - `GNU AGPLv3`, `php`, `symfony`, `go`, `SvelteKit`, `Postgresql`

## Code

### Framework

* [MJML](https://github.com/mjmlio/mjml) ⭐ 18,334 | 🐛 73 | 🌐 JavaScript | 📅 2026-12-29 - Framework to make responsive-email easy
* [Maizzle](https://github.com/maizzle/framework) ⭐ 1,630 | 🐛 0 | 🌐 TypeScript | 📅 2027-01-01 -  HTML email development framework

### Templating

* [Foundation for Emails 2](https://github.com/foundation/foundation-emails) ⚠️ Archived -  Quickly create responsive HTML emails that work on any device and client. Even Outlook. - `MIT`, `HTML`
* [Cerberus](https://github.com/TedGoas/Cerberus) ⭐ 5,143 | 🐛 13 | 🌐 HTML | 📅 2026-09-14 -  A few simple, but solid patterns for responsive HTML email templates and newsletters. Even in Outlook and Gmail.
* [Hermes](https://github.com/matcornic/hermes) ⭐ 3,047 | 🐛 23 | 🌐 Go | 📅 2025-04-04 -  Golang package that generates clean, responsive HTML e-mails for sending transactional mail
* [Maud](https://github.com/lambda-fairy/maud) ⭐ 2,679 | 🐛 56 | 🌐 Rust | 📅 2026-12-28 - Compile-time HTML templates for Rust  - `MIT`, `Apache License`, `Rust`
* [Inky](https://github.com/foundation/inky) ⭐ 713 | 🐛 0 | 🌐 Rust | 📅 2027-01-01 - Convert a simple HTML syntax into tables compatible with Foundation for Emails.
* [HEML](https://heml.io/) -  HEML is an open source markup language for building responsive email.

### Library

* [PHPMailer](https://github.com/PHPMailer/PHPMailer) ⭐ 22,358 | 🐛 10 | 🌐 PHP | 📅 2026-12-31 -  The classic email sending library for PHP
* [MailKit](https://github.com/jstedfast/MailKit) ⭐ 6,889 | 🐛 7 | 🌐 C# | 📅 2027-01-01 -  A cross-platform .NET library for IMAP, POP3, and SMTP.
* [lettre](https://github.com/lettre/lettre) ⭐ 2,295 | 🐛 83 | 🌐 Rust | 📅 2026-12-28 - a mailer library for Rust - `MIT`, `Rust`
* [go-smtp](https://github.com/emersion/go-smtp) ⭐ 2,077 | 🐛 40 | 🌐 Go | 📅 2026-12-30 - An SMTP client & server library written in Go - `MIT`, `Go`
* [MimeKit](https://github.com/jstedfast/MimeKit) ⭐ 2,023 | 🐛 10 | 🌐 C# | 📅 2027-01-01 -  A .NET MIME creation and parser library with support for S/MIME, PGP, DKIM, TNEF and Unix mbox spools.
* [Anymail](https://github.com/anymail/django-anymail/) ⭐ 1,919 | 🐛 26 | 🌐 Python | 📅 2026-12-15 - Django email backends and webhooks for multiple ESP - `BSD 3-Clause`, `Python`
* [go-mail](https://github.com/wneessen/go-mail) ⭐ 1,534 | 🐛 15 | 🌐 Go | 📅 2027-01-01 - Easy to use, yet comprehensive library for sending mails with Go - `MIT`, `Go`
* [Swoosh](https://github.com/swoosh/swoosh) ⭐ 1,530 | 🐛 7 | 🌐 Elixir | 📅 2027-01-01 -  Compose, deliver and test your emails easily in Elixir - `MIT`, `Elixir`
* [Nette Mail](https://github.com/nette/mail) ⭐ 492 | 🐛 0 | 🌐 PHP | 📅 2026-12-28 - Handy email creation and transfer library for PHP with both text and MIME-compliant support.
* [Stampie](https://github.com/Stampie/Stampie) ⚠️ Archived - Library for using online Email providers for PHP
* [Play-Mailer](https://github.com/playframework/play-mailer) ⭐ 252 | 🐛 22 | 🌐 Scala | 📅 2026-12-28 - Play mailer plugin for Scala
* [go-msgauth](https://github.com/emersion/go-msgauth) ⭐ 233 | 🐛 28 | 🌐 Go | 📅 2026-12-26 -  🔏 A Go library and tools for DKIM, DMARC and Authentication-Results  - `MIT`, `Go`
* [mailparse](https://github.com/staktrace/mailparse) ⭐ 226 | 🐛 0 | 🌐 Rust | 📅 2026-12-30 - Rust library to parse mail files - `BSD Zero Clause`, `Rust`
* [ballerina-email](https://github.com/ballerina-platform/module-ballerina-email) ⭐ 121 | 🐛 2 | 🌐 Java | 📅 2026-12-23 - Easy to use, yet comprehensive library for sending mails with Ballerina - `Apache 2.0`, `Ballerina`
* [rfc5322](https://github.com/AH64-dll/rfc5322) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-08-22 - Strict RFC 5322 email-address parser for Python, full ABNF grammar, strict + permissive modes - `MIT`, `Python`
* [Sisimai](https://libsisimai.org/) - Mail Analyzing Interface: A library to parse RFC5322 bounce emails and generating structured data as JSON from parsed results. For Perl, Go & Ruby
* [Nodemailer](https://nodemailer.com/) - A Node.js library

### Other

* [Vue-Email](https://github.com/vue-email/vue-email) ⭐ 1,088 | 🐛 26 | 🌐 TypeScript | 📅 2026-04-10 - Write email templates with vue  - `MIT`, `Typescript`
* [Premail](https://github.com/peterbe/premailer/) ⭐ 1,081 | 🐛 81 | 🌐 Python | 📅 2023-12-16 -  Turns CSS blocks into style attributes `BSD 3-Clause`, `Python`
* [Can I email](https://github.com/hteumeuleu/caniemail) ⭐ 958 | 🐛 107 | 🌐 HTML | 📅 2026-09-16 - Can I email… Support tables for HTML and CSS in emails.
* [Email CSS Resets](https://github.com/JayOram/email-css-resets/tree/main) ⭐ 107 | 🐛 3 | 🌐 CSS | 📅 2026-12-14 - List of email CSS normalise/resets.
* [HowToTarget.email](https://github.com/customerio/howtotarget) ⭐ 57 | 🐛 9 | 🌐 SCSS | 📅 2026-04-29 - How to target email clients for email development.
* [Emailens Engine](https://github.com/emailens/engine) ⭐ 22 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-31 - Lint HTML emails against 250+ CSS properties across 15 email clients: compatibility scoring, dark mode simulation, accessibility and spam checks - `MIT`, `Typescript`
* [EMAIL.md](https://github.com/kingadow/email-design-md) ⭐ 14 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-03 - A free design system for email that AI can follow, with a Figma checklist, Claude skills and a full demo brand - `MIT`, `Markdown`
* [Email provider settings](https://github.com/Emails-help/email-providers) ⭐ 0 | 🐛 2 | 🌐 Python | 📅 2026-12-28 - Open dataset of IMAP, POP3 and SMTP settings for 31 email providers, every value cited to the provider's own documentation and dated, with settings the provider never states marked as undocumented - `CC BY 4.0`, `JSON`

## Editing

### Email Builder & Visual Editing Component

* [GrapesJS](https://github.com/artf/grapesjs) ⭐ 26,551 | 🐛 52 | 🌐 TypeScript | 📅 2026-12-23 - Free and Open source Web Builder Framework. Next generation tool for building templates without coding
* [React Email Editor](https://github.com/unlayer/react-email-editor) ⭐ 5,271 | 🐛 255 | 🌐 TypeScript | 📅 2026-11-21 -  Drag-n-Drop Email Editor Component for React.js
* [maily.to](https://github.com/arikchakma/maily.to) ⭐ 4,054 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-31 -  Craft beautiful emails effortlessly with Maily, the powerful email editor that ensures impeccable communication across all major clients. - `MIT`, `Typescript`
* [Easy Email](https://github.com/zalify/easy-email) ⭐ 2,979 | 🐛 29 | 🌐 TypeScript | 📅 2026-12-14 -  DnD Email Editor based on React.js and MJML.
* [Drag-and-Drop-Email-Designer](https://github.com/SendWithSES/Drag-and-Drop-Email-Designer) ⭐ 2,314 | 🐛 2 | 🌐 TypeScript | 📅 2026-06-08 - Drag and drop HTML email designer - `MIT`, `Typescript`
* [email-builder-js](https://github.com/usewaypoint/email-builder-js) ⭐ 1,801 | 🐛 53 | 🌐 TypeScript | 📅 2026-02-09 -  A free and open-source block-based email template builder - `MIT`, `Typescript`
* [Mosaico](https://github.com/voidlabs/mosaico) ⭐ 1,784 | 🐛 18 | 🌐 HTML | 📅 2026-09-22 - Responsive Email Template Editor
* [emailmd](https://github.com/unmta/emailmd) ⭐ 1,406 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-25 -  Render markdown into email-safe HTML  - `MIT`, `Typescript`
* [Vue Email Editor](https://github.com/unlayer/vue-email-editor) ⭐ 661 | 🐛 70 | 🌐 Vue | 📅 2026-03-27 -  Drag-n-Drop Email Editor Component for Vue.js
* [MySigMail Card](https://github.com/mysigmail/card) ⭐ 439 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-03 - An open source html email template builder with drag & drop editor
* [LePatron](https://github.com/Badsender-com/LePatron.email) ⭐ 91 | 🐛 265 | 🌐 JavaScript | 📅 2027-01-01 -  LePatron is an opensource email builder allowing to industrialize your email template production. Build tailor made email templates and make them available to your non-technical users.
* [Paperbits emails](https://github.com/paperbits/paperbits-emails) ⭐ 73 | 🐛 2 | 🌐 TypeScript | 📅 2025-10-08 - Paperbits editors and generators for email templates.
* [email-builder-wysiwyg](https://github.com/stefanraath3/email-builder-wysiwyg) ⭐ 6 | 🐛 1 | 🌐 TypeScript | 📅 2025-12-13 - A Resend Template-style WYSIWYG email editor with Notion-like editing that generates email-safe React Email templates.  - `Typescript`
* [mdx-to-email](https://github.com/getvero/mdx-to-email) ⭐ 6 | 🐛 2 | 🌐 JavaScript | 📅 2026-06-30 -  Convert MDX files to HTML emails, fast!  - `MIT`, `Javascript`

## Email Solution

### Groupware / Webmail

* [Tutanota](https://github.com/tutao/tutanota) ⭐ 8,309 | 🐛 994 | 🌐 TypeScript | 📅 2026-12-31 - Tutanota is an email service with a strong focus on security and privacy that lets you encrypt emails, contacts and calendar entries on all your devices.
* [Roundcube](https://github.com/roundcube/roundcubemail) ⭐ 7,358 | 🐛 536 | 🌐 PHP | 📅 2027-01-01 -  The Roundcube Webmail suite - `GPLv3`, `PHP`
* [Cypht](https://github.com/cypht-org/cypht) ⭐ 1,858 | 🐛 145 | 🌐 PHP | 📅 2026-12-21 -  Cypht: Lightweight Open Source webmail written in PHP and JavaScript - `GNU Lesser General Public License v2.1`, `PHP`, `Javascript`
* [Bulwark Webmail](https://github.com/bulwarkmail/webmail) ⭐ 1,832 | 🐛 78 | 🌐 TypeScript | 📅 2027-01-01 - Self-hosted JMAP webmail for Stalwart with mail, calendar, contacts and files in one client - `AGPLv3`, `TypeScript`
* [Egroupware](https://github.com/EGroupware/egroupware) ⭐ 304 | 🐛 16 | 🌐 PHP | 📅 2027-01-01 - Web based groupware server written in PHP - `GPLv2`, `PHP`
* [Aster Mail](https://github.com/Aster-Privacy/Aster-Mail) ⭐ 164 | 🐛 25 | 🌐 TypeScript | 📅 2027-01-01 - Encrypted email with post-quantum encryption between Aster accounts, OpenPGP, aliases, custom domains, Tor access and web, desktop and Android apps - `AGPLv3`, `TypeScript`
* [Bluemind](https://www.bluemind.net/en/) - Collaborative messaging solution
* [Mailcow](https://mailcow.email/) - The mailserver suite with the 'moo' – 🐮 + 🐋 = 💕

### CLI

* [Himalaya](https://github.com/soywod/himalaya) ⭐ 8,102 | 🐛 14 | 🌐 Rust | 📅 2026-12-26 - CLI to manager email - `MIT`, `Rust`

## Security

### Security Check

* [E-Mail Header Analyzer](https://github.com/cyberdefenders/email-header-analyzer) ⭐ 699 | 🐛 23 | 🌐 HTML | 📅 2026-10-14 - E-Mail Header Analyzer
* [Trustymail](https://github.com/cisagov/trustymail) ⭐ 225 | 🐛 29 | 🌐 Python | 📅 2026-12-14 -  Scan domains and return data based on trustworthy email best practices
* [Mailgoose](https://github.com/CERT-Polska/mailgoose) ⭐ 214 | 🐛 12 | 🌐 Python | 📅 2027-01-01 -  A web application that allows the users to check whether their SPF, DMARC and DKIM configuration is set up correctly. - `BSD 3-Clause "New" or "Revised" License`, `Python`
* [Domain Security Scanner](https://github.com/GlobalCyberAlliance/domain-security-scanner) ⭐ 186 | 🐛 2 | 🌐 Go | 📅 2026-11-02 -  Scan domains and receive advice based on their BIMI, DKIM, DMARC, and SPF records - `Apache License version 2.0`, `Go`
* [mxcheck](https://github.com/steffenfritz/mxcheck) ⭐ 153 | 🐛 1 | 🌐 Go | 📅 2026-12-20 -  mxcheck is an info and security scanner for e-mail servers. `GPL v-3`, `Go`
* [mailsec-check](https://github.com/foxcpp/mailsec-check) ⭐ 67 | 🐛 0 | 🌐 Go | 📅 2024-01-20 -  Another utility to analyze state of deployment of security-related email protocols.
* [smtp-dane-verify](https://github.com/sys4/smtp-dane-verify) ⭐ 24 | 🐛 10 | 🌐 Python | 📅 2026-01-22 - SMTP DANE verify is a service that let’s you monitor and detect typical DANE related problems for DANE-enabled inbound SMTP services. `AGPL v-3`, `Python`
* [Postmaster of Puppets](https://github.com/randyesperben/postmaster-of-puppets) ⭐ 3 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-25 - Checks a domain's MX, SPF, DKIM and DMARC records over DNS-over-HTTPS and says whether anyone can send email as it, with the records that fix it. Runs in the browser or Node. - `MIT`, `TypeScript`
* [Spamhaus-Intelligence-API-CLI](https://github.com/Mindbaz/Spamhaus-Intelligence-API-CLI) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2025-06-25 -  CLI to query Spamhaus Intelligence API `GPL v-3`, `Python`
* [inboxproof-cli](https://github.com/jtc268/inboxproof-cli) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-08-22 -  CLI that audits a domain's email deliverability (MX, SPF, DKIM, DMARC, PTR, SMTP STARTTLS) and prints a 0-100 spam-risk score

### DMARC

* [parsedmarc](https://github.com/domainaware/parsedmarc) ⭐ 1,329 | 🐛 2 | 🌐 Python | 📅 2026-12-29 -  A Python package and CLI for parsing aggregate and forensic DMARC reports  - `Apache License version 2.0`, `Python`
* [checkdmarc](https://github.com/domainaware/checkdmarc) ⭐ 332 | 🐛 2 | 🌐 Python | 📅 2026-12-21 -  A parser for SPF and DMARC DNS records - `Apache License version 2.0`, `Python`
* [DmarcSrg](https://github.com/liuch/dmarc-srg) ⭐ 304 | 🐛 42 | 🌐 PHP | 📅 2026-11-30 -  A php parser, viewer and summary report generator for incoming DMARC reports.
* [dmarc-report-converter](https://github.com/tierpod/dmarc-report-converter) ⭐ 284 | 🐛 13 | 🌐 Go | 📅 2026-12-31 - Convert DMARC report files from xml to human-readable formats
* [Open DMARC Analyzer](https://github.com/userjack6880/Open-DMARC-Analyzer) ⭐ 273 | 🐛 14 | 🌐 PHP | 📅 2024-06-17 -  Open DMARC Analyzer is an Open Source DMARC Report Analyzer to be used with DMARC reports that have been parsed by John Levine's rrdmarc script or techsneeze's dmarcts-report-parser.
* [dmarcts-report-parser](https://github.com/techsneeze/dmarcts-report-parser) ⭐ 244 | 🐛 5 | 🌐 Perl | 📅 2026-12-20 -  A Perl based tool to parse DMARC reports from an IMAP mailbox or from the filesystem, and insert the information into a database. ( Formerly known as imap-dmarcts ) - `GNU GPL v3`, `Perl`
* [Viesti-Reports](https://github.com/antedebaas/Viesti-Reports) ⭐ 117 | 🐛 23 | 🌐 PHP | 📅 2026-12-17 - DMARC & SMTP-TLS Reports processor and visualizer and BIMI file hoster - `GPL v2`, `PHP`
* [DMARC Analyzer](https://github.com/dmarc-analyzer-net/DmarcAnalyzerApp) ⭐ 35 | 🐛 5 | 🌐 C# | 📅 2027-01-01 -  Self-hosted DMARC aggregate report monitoring with per-client dashboards and multi-tenant separation; also ingests MTA-STS and TLS-RPT reports  - `Apache License version 2.0`, `C#`
* [dmarc-rua](https://github.com/domaincanary/dmarc-rua) ⭐ 2 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-01 - Parses DMARC aggregate reports from XML, .xml.gz and .zip and extracts them from report email. Runs on Deno, Node.js, Bun and Cloudflare Email Workers - `MIT`, `TypeScript`
* [dmarc-report-reader](https://github.com/jaimepaslart/dmarc-report-reader) ⭐ 0 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-27 - Zero-dependency parser for DMARC aggregate reports (.xml, .xml.gz, .zip) that summarises sending sources with SPF/DKIM alignment and p=reject readiness. Runs in the browser and Node.js - `MIT`, `TypeScript`
* [dmarcpulse-cli](https://github.com/karimdjermoun-svg/dmarcpulse-cli) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-24 - CLI, GitHub Action, and MCP server for auditing DMARC, SPF, DKIM, BIMI, and MTA-STS DNS records in CI/CD - `MIT`, `JavaScript`

### Privacy

* [SimpleLogin](https://github.com/simple-login/app) ⭐ 7,239 | 🐛 284 | 🌐 Python | 📅 2026-12-23 - Protect your online identity with email alias

### Disposable emails domain list

* [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) ⭐ 6,018 | 🐛 65 | 🌐 Python | 📅 2027-01-01 - a list of disposable and temporary email address domains - `Public Domain`, `Python`
* [disposable](https://github.com/disposable/disposable) ⭐ 1,512 | 🐛 3 | 🌐 Python | 📅 2027-01-01 -  A list of disposable/temporary email address domains - `MIT`, `Python`
* [disposable-email-domain-list](https://github.com/groundcat/disposable-email-domain-list) ⭐ 110 | 🐛 0 | 🌐 Python | 📅 2026-12-29 -  A list of disposable email domains, cleaned and validated by scanning MX records. - `MIT`, `Python`
* [disposable-email-domains (another one)](https://github.com/amieiro/disposable-email-domains) ⭐ 89 | 🐛 4 | 🌐 PHP | 📅 2027-01-01 -  Disposable email domain lists, used in disposable email services, generated every quarter of an hour, in txt and JSON format. - `MIT`, `PHP`
* [email\_data](https://github.com/fnando/email_data) ⭐ 37 | 🐛 4 | 🌐 Ruby | 📅 2026-12-27 -  This project is a compilation of datasets related to emails. Includes disposable emails, disposable domains, and free email services.  - `MIT`, `Ruby`
* [disposable-email-domains (another one too)](https://github.com/kslr/disposable-email-domains) ⭐ 31 | 🐛 4 | 🌐 Shell | 📅 2027-01-01 -  Anti-cheating, temporary (disposable/throwaway) email list - `MIT`, `Javascript`
* [disposable-email-domains (Verifly)](https://github.com/james-sib/disposable-email-domains) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2027-01-01 -  Daily-refreshed master list of \~162,000 disposable/temporary email domains, plus role-account local-parts and verified dead-MX domains, in txt and JSON. - `MIT`, `Python`

## Other

* [Imapsync](https://github.com/imapsync/imapsync) ⭐ 4,240 | 🐛 206 | 🌐 Shell | 📅 2026-12-11 -  Imapsync is an IMAP transfers tool. The purpose of imapsync is to migrate IMAP accounts or to backup IMAP accounts. IMAP is one of the three current standard protocols to access mailboxes, the two others are POP3 and HTTP with webmails, webmails are often tied to an IMAP server. Upstream website is   - `No Public License`, `Shell`
* [MailFathom](https://github.com/Krzysztof318/MailFathom) ⭐ 23 | 🐛 252 | 🌐 C# | 📅 2026-12-26 - Self-hosted AI brain for email that synchronizes IMAP mailboxes into PostgreSQL and provides lexical and semantic search, cited question answering, local-model support, and MCP access - `AGPL-3.0`, `C#/.NET 10`
* [Email-Expiration-Manager](https://github.com/Mindbaz/Email-Expiration-Manager) ⭐ 7 | 🐛 1 | 🌐 JavaScript | 📅 2026-04-07 - Thunderbird extension for managing emails with expiration dates  - `GPL v-3`, `Javascript`

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-01._
