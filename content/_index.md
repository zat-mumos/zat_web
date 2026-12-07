---
layout: landing
---

<div class="book-hero">

# ZAT Project {anchor=false}
A real-time sensor monitoring and recording interface.

{{< button href="/docs/getting-started/" >}}Get Started{{< /button >}}

</div>

---

## Download

| Version | Date        | Source                                       | Signature                                                     |
|---|-------------|----------------------------------------------|---------------------------------------------------------------|
| **v1.0.0** *(latest)* | 2026-06-015 | [⬇ zat-mumos-1.0.tar.gz](/downloads/zat-mumos-1.0.tar.gz) | [⬇ mumos-1.0.tar.gz.sig](/downloads/zat-mumos-1.0.tar.gz.sig) |

---
## Verification

 - You can download our **public key** from here: [⬇ Public Key](/downloads/zat-mumos.key).
 - Run the following commands where you have download the files:
```bash
gpg --import zat-mumos.key
gpg --verify <release-file>.sig
```
- Replace ‘<release-file>.sig’ with the name of the signature file you downloaded.

---

## Documentation

{{% columns %}}
- ## [Getting Started](/docs/getting-started/)
  Installation and setup.

- ## [Sensors](/docs/sensors/)
  More about the Supported Sensors

- ## [UI Guide](/docs/ui-guide/)
  Full interface reference.
{{% /columns %}}