<p align="center">
  <img src="logo.svg" alt="F5 XC Playground" width="160">
</p>

<h2 align="center">F5 XC Playground</h2>

<p align="center">
  Side projects for <a href="https://www.f5.com/products/distributed-cloud-services">F5 Distributed Cloud</a>, built by F5ers.<br>
  Not official, not supported, hopefully useful.
</p>

---

### What's on the swings

**Kubernetes**

| Repository | What it does |
|------------|--------------|
| [f5xc-k8s-operator](https://github.com/F5xc-Playground/f5xc-k8s-operator) | Kubernetes operator that manages XC load balancers, origin pools, WAF and more as custom resources, with automatic service discovery |
| [f5xc-k8s-sigs-external-dns](https://github.com/F5xc-Playground/f5xc-k8s-sigs-external-dns) | ExternalDNS webhook provider for XC DNS |

**Security & migration**

| Repository | What it does |
|------------|--------------|
| [f5xc-waffleiron](https://github.com/F5xc-Playground/f5xc-waffleiron) | Converts BIG-IP Advanced WAF (ASM/AWAF) policy exports into XC WAF configuration, and walks you through the parts that don't map one-to-one |

**Operations**

| Repository | What it does |
|------------|--------------|
| [f5xc-chatops](https://github.com/F5xc-Playground/f5xc-chatops) | Slack bot for XC visibility: namespaces, load balancer chains, cert expiry, quotas and security posture, by slash command or plain English |
| [f5xc-namespace-backup](https://github.com/F5xc-Playground/f5xc-namespace-backup) | CLI to back up, restore, diff and revert XC namespace configuration, in dependency order across ~99 resource types |
| [f5xc-console-plus-chrome](https://github.com/F5xc-Playground/f5xc-console-plus-chrome) | Chrome extension that adds dark mode and visual tweaks to the XC Console |

---

### House rules

This is where F5ers build the things they wish XC already had: the weekend hacks, the "there has to be a better way" tools, the proofs of concept.

- **Welcome:** tools, integrations, experiments and demos that make working with XC better.
- **Not here:** customer data, credentials, internal-only material, or anything that belongs in an official F5 org.
- **Use at your own risk:** projects are maintained by their authors on a best-effort basis. Open an issue on the repo if something breaks.

Want to bring a project to the playground? Ask an org admin.
