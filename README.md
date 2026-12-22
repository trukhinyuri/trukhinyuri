# Hi, I'm Yuri Trukhin

I build cloud platforms and the teams behind them, and I still take on the hard problems myself. I'm Director of Infrastructure at CloudLinux and TuxCare, and I live in Amsterdam.

- **From 1 person to 100+.** I was the first person in the new cloud development department at MTS, a telecom group with 86 million subscribers. I wrote the first version of billing in Go, made the business case and hired the team that built the company's own cloud platform.
- **GPU clouds since 2019.** I built the first one at MTS, and it [launched in July 2019](https://www.cnews.ru/news/line/2019-07-11_mts_otkryla_biznesu_dostup_k_oblachnomu_superkompyuteru). Then came [four petaflops with a team](https://www.cnews.ru/news/line/2020-11-13_mts_adaptirovala_oblachnyj) and a supercomputer built together with NVIDIA, [number 240 in the TOP500](https://top500.org/site/50875/).
- **500+ virtual machines and 1 PiB of raw Ceph storage.** That's [the private cloud](https://builtin.com/job/senior-iaas-kubernetes-platform-engineer-worldwide-remote-work-anywhere/9157440) my teams run at CloudLinux, along with Kubernetes, public clouds, databases and CI/CD for 20+ engineering teams.
- **The default terminal in JetBrains IDEs.** I was the product lead for [the new terminal](https://blog.jetbrains.com/platform/2025/07/the-reworked-terminal-becomes-the-default-in-2025-2/), Dev Containers and WSL.

The full story and my CV are at **[trukhin.com](https://trukhin.com)**.

## What I'm building

### [#CloudRING](https://cloudring.org/)

Take three or more servers, and #CloudRING turns them into a cloud that one engineer can run. People order virtual machines, disks and networks from a web console, the command line or an API. If any one server dies, every machine still has a place to run, because #CloudRING checks that before it takes an order. It's written in Go and TypeScript on top of Kubernetes, KubeVirt, Cilium and PostgreSQL. It's an open-source project under Apache 2.0, and the code for the new version is coming very soon.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/cloudring-dark.webp">
  <img src="images/cloudring.webp" alt="The list of virtual machines in the #CloudRING web console" width="800">
</picture>

### [#OwnFrontier](https://ownfrontier.com/)

An AI assistant on your computer, for things that have to be right. It works with your files, your browser and your programs, and you choose the AI model behind it. Under each answer you see what came from a source, what was calculated and what nobody has checked. It runs on macOS, Windows and Linux and is in private preview.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ownfrontier-dark.webp">
  <img src="images/ownfrontier.webp" alt="#OwnFrontier compares three offers and shows which numbers it checked (next version)" width="800">
</picture>

### [repairplan](https://github.com/trukhinyuri/repairplan)

Auto-repair is great until a network outage makes healthy servers look broken. repairplan replays your past failures against a repair policy and shows what the policy would have done, before you turn it on. Go, Kubernetes, Prometheus and Terraform. [Try it in your browser](https://trukhinyuri.github.io/repairplan/).

## How I work with AI

AI agents are part of my work every day. They're connected to my code, infrastructure and documents and share one memory, so I can take on a problem in an area that's new to me and get to a tested solution fast. I set the goal, choose the design, check the result and answer for it.

At CloudLinux I proposed AI coding agents for the whole company and led the rollout, with written rules for using them safely. I'd love to help your team work this way too.

## Fixes merged into other projects

When I find a bug in a project that many people use, I try to fix it there. All of these were merged in 2026.

| Project | What changed |
| --- | --- |
| NVIDIA NVSentinel | [A restart of the fault detector no longer makes a broken GPU node look healthy](https://github.com/NVIDIA/NVSentinel/pull/2590) |
| Ceph | [Fixed a wrong fragmentation score when a disk has one free block](https://github.com/ceph/ceph/pull/72706) |
| Ceph CSI | [Fixed a connection leak in the driver that gives Ceph volumes to Kubernetes](https://github.com/ceph/ceph-csi/pull/6651) |
| Rook | [The old Ceph network protocol is turned off when the new one is required](https://github.com/rook/rook/pull/18557), [fixed updates of storage daemons when a whole batch is skipped](https://github.com/rook/rook/pull/18564) |
| Linux kernel | [Stronger address randomization by default on 64-bit Arm](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ac9de62b1902), [fixed a memory leak in the ACPI code](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=507dee7cd671) |
| Nebius Soperator | [A failed Slurm check is no longer saved as complete](https://github.com/nebius/soperator/pull/3116) |
| Kubernetes CSI-Addons | [Fixed crashes in the disk cleanup and key rotation controllers](https://github.com/csi-addons/kubernetes-csi-addons/pull/1175), [stopped a controller from changing its own input](https://github.com/csi-addons/kubernetes-csi-addons/pull/1177) |
| GitLab Gitaly | [Old lock files no longer block replication](https://gitlab.com/gitlab-org/gitaly/-/merge_requests/9572) |
| vLLM AIBrix | [Added tests that check that model state is kept when a pod is updated](https://github.com/vllm-project/aibrix/pull/3078) |
| Chrome DevTools MCP | [A failed file write is now reported as an error](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3119), [single-file inputs no longer accept several files](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3135) |
| OpenClaw | [Clicks work again in a headless browser while a site waits for a passkey](https://github.com/openclaw/openclaw/pull/170857) |
| Apache MINA SSHD | [Fixed keep-alive settings for each SSH session](https://github.com/apache/mina-sshd/pull/930) |
| Jenkins Gerrit Trigger | [Builds no longer cancel themselves, and canceled items leave the queue](https://github.com/jenkinsci/gerrit-trigger-plugin/pull/1041) |

## Let's work together

I'm open to roles like CTO, VP or Head of Infrastructure, Head of Platform or AI Infrastructure, and hands-on Director. If you're building a cloud, an AI or GPU platform, or an internal one, or yours is too slow, too expensive or breaks too often, write to me. No job post needed.

I work remotely, hybrid or in the office in the Netherlands, and remotely for companies abroad. I need an employment contract with an IND-recognized sponsor, which can be you or an employer of record.

[yuri@trukhin.com](mailto:yuri@trukhin.com) · [LinkedIn](https://www.linkedin.com/in/trukhinyuri/) · [trukhin.com](https://trukhin.com)
