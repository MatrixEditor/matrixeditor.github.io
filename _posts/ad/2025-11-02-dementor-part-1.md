---
title: Dementor Part 1 - Introduction
author: me
date: 2025-11-02 00:00:00
categories: ["Active Directory", "Tools", "Dementor"]
tags: [":ad", "protocols", "tool"]
render_with_liquid: false
description: What is that strange tool 'Dementor' and what does it offer?
image:
    path: /assets/img/posts/ad/2025-11-02-dementor-logo.jpg
---

# **Dementor**{: .dm-title-gradient}
{: data-toc-skip='' }

What is it ? To keep it short: it is your sidekick for poisoning local networks. You can think of it as
[*responder*](https://github.com/lgandx/Responder) on steroids.

This series is intended to explain the details and all the shortcuts of this project, because somehow the
[Dementor - Docs](https://matrixeditor.github.io/dementor/) are not enough.


## Background

The idea for *Dementor*{: .dm-title-gradient} came up when I started digging into multicast protocols (mostly in AD environments). Most blog posts showcased *responder* for multicast poisoning; back then reading the sources of Responder wasn't very helpful since most packets were pre-computed.

What I needed was a tool with a much more granular configuration. And some weekends later, *Dementor*{: .dm-title-gradient} was written (or half of it to be precise).

> **Yet another disclaimer**: the logo for *Dementor* where generated using AI; the code was originally written by hand. Yes, I know - but it was still fun.

---

## Offers

With the background covered, the obvious questions are: Why use it? If it’s similar to *responder*, why switch?

Here is why:

- No reliance on hardcoded or precomputed packets
- Per-protocol configuration
- Near-complete protocol parity with *responder* plus several additional protocols (e.g. IPP, MySQL, X11, UPnP, ...)
- Easy integration of new protocols
- Significant improvements to credential-capture reliability
- There's also a documenation available, with examples (*if you don't believe me, here it is:* [Dementor - Docs](https://matrixeditor.github.io/dementor/))

I will get into the specifics for all of these points below.

> A note of respect: *responder* is a great tool, it inspired much of *Dementor*’s design. Big thanks to the responder developers and maintainers.

### I. No hardcoded flows / packets

One major aspect is no need for hardcoded packets/testing against hardcoded patterns again. Take the following (simplified) snippet from *responder*:

```python
# ...
class RPCMap(BaseRequestHandler):
	def handle(self):
		try:
			data = self.request.recv(1024)
			self.request.settimeout(5)
			Challenge = RandomChallenge()
			if data[0:3] == b"\x05\x00\x0b":#Bind Req.
				if FindNTLMOpcode(data) == b"\x01\x00\x00\x00":
					n = NTLMChallenge(NTLMSSPNtServerChallenge=NetworkRecvBufferPython2or3(Challenge))
					n.calculate()
					RPC = RPCNTLMNego(Data=n)
					RPC.calculate()
# ...
```
{: file="Responder: servers/RPC.py"}

We know that in Windows environments everything can change without notice. *Dementor* uses impacket and scapy instead of using hardcoded packet bytes.


### II. Fine-grained configuration

Another point I observed in other tools was the lack of individual configuration. *Dementor* provides per-service configuration: you can control things like server port, server name (SMB), TTL (mDNS), and other protocol-specific response fields.

### III. Near-complete protocol parity

There is a compatibility matrix showing supported protocols and development status relative to *responder*: [Dementor - Compatibility](https://matrixeditor.github.io/dementor/compat.html).

Notable new protocols supported:

- SSDP (*multicast poisoner*)
- MySQL
- X11
- IPP
- UPnP

Protocols supported by *responder* but not included in *Dementor*:

- DHCP and DNS (*poisoner*) \*
- SNMP
- RDP \*
- HTTP_PROXY \*
- MQTT

> All protocols marked with a `*` **won't** be supported by *Dementor* *unless* a pull request is filed.
> For certain services like DNS, DHCP, I intentionally left out support, because its too eady to break
> something in the network. Yes, thats why you get that annoying banner at the startup asking you if
> you want to proceed.
>
> *Don't tell me I didn't warn you*.
{: .prompt-info }

### IV. Protocol extensions

Yes, that's right, *Dementor*{: .dm-title-gradient} supports *custom* protocols written by **you**. Adding a new protocol is as simple as referencing your Python file in the configuration. *Follow up post will be linked here...*

### V. Capture reliability improvements

Because *responder* historically uses hardcoded patterns, it sometimes fails to capture credentials from newer or slightly different client implementations. For example: *responder* does **not** distinguish between an NTLMv1/2 and NTLMv1/2-SSP hash when capturing credentials with the MSRPC server.

### VI. Documentation

Yes, yes, yes. there is documentation. Full configuration options and examples are available online: [Dementor - Docs](https://matrixeditor.github.io/dementor/).

## Next Steps

The next post in this series will dive into *Dementor*’s core architecture and explain the design decisions made during development. See *tbd*