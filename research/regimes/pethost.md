# Pethost Agent Sandboxes: pricing regimes
Sources (checked 2026-11-28):
- B = https://pethost.dev/docs/sandboxes/billing/
- L = https://pethost.dev/docs/sandboxes/limits/
- LC = https://pethost.dev/docs/sandboxes/lifecycle/
- PR = https://pethost.dev/sandboxes/pause-resume/
- T = https://pethost.dev/docs/sandboxes/templates/
- H = https://pethost.dev/docs/sandboxes/how-it-works/
- A = https://pethost.dev/docs/sandboxes/api/
- P = https://pethost.dev/sandboxes/
- PV = https://pethost.dev/privacy/
## Core model in one line
A flat price per size, per second, by state: the size's price while it runs, 30% of that while it is paused (memory and processes kept), and $0.03 a GiB-month of its own data while it is stopped. Creating a sandbox and starting a stopped one have no fee, and no plan counts them. A plan's monthly price is usage it includes that month; a balance topped up by hand pays past it. Network traffic is not metered.
## Regime table
| # | Regime | When it applies | How billed | Numbers | Source |
|---|---|---|---|---|---|
| 1 | **Size: SMALL** | `size: SMALL` | Flat $/h, per second while running | $0.018/h: 2 vCPU / 4 GiB / 10 GiB disk (= $0.009/vCPU-h, memory and disk included) | B |
| 2 | **Size: DEFAULT** | Default size | Same | $0.036/h: 4 vCPU / 8 GiB / 20 GiB | B |
| 3 | **Size: LARGE** | Not in the trial | Same | $0.072/h: 8 vCPU / 16 GiB / 40 GiB | B, L |
| 4 | **Size: XLARGE** (plan-gated) | Needs the $100 plan | Same, at a price of its own | $0.20/h: 16 vCPU / 32 GiB / 80 GiB | B, L |
| 5 | **Run minimum** | Each run: a start, a resume or a wake, until it pauses, stops or is deleted | Rounded up to a whole second, 10 s at least. No minimum when the server ended the run (out of memory or disk, its machine's restart, an unpaid workspace, a new size) | Shortest run: 10 s of SMALL = $0.00005 | B |
| 6 | **Paused** | `PauseSandbox`, or 5 idle minutes by default | 30% of the running price, by the second, no minimum. Its server keeps its memory and its place; the next call, SSH login or request to a port wakes it | SMALL $0.0054/h, DEFAULT $0.0108/h, LARGE $0.0216/h, XLARGE $0.06/h | B, PR |
| 7 | **Stopped** | `StopSandbox`, or 30 idle minutes by default | Per GiB-month of the sandbox's own data in object storage; empty space and the template's files are not counted. Processes end | $0.03/GiB-month | B |
| 8 | **Templates** | `CreateTemplate` saves a sandbox's disk and settings as a version | Not billed; the plan bounds the room they take | 5 GiB in the trial and on the $20 plan, 30 GiB on the $100 plan | B, L |
| 9 | **Starts** | A create, or the start of a STOPPED sandbox. A wake of a PAUSED one is never a start | No fee, and no plan counts them. One limit against abuse, the same for every workspace and the trial; a start past it answers `RESOURCE_EXHAUSTED` with `retry_time` | 300 starts in any sliding minute | B, L |
| 10 | **Trial** | An account's first plan of sandboxes. Card required | 7 days with $1 of usage; the balance cannot be topped up during it | 4 vCPUs at once, sizes up to DEFAULT. The plan's first payment comes when the trial ends, or when you start the plan sooner | B, L |
| 11 | **Plan $20/mo** | Up to 100 vCPUs at once | Price = usage included that month; what is left does not carry over | $20; 100 vCPUs at once (50 SMALL or 25 DEFAULT, running or paused); up to LARGE; templates 5 GiB | B, L |
| 12 | **Plan $100/mo** | Up to 600 vCPUs at once, or XLARGE | Same | $100; 600 vCPUs at once; up to XLARGE; templates 30 GiB | B, L |
| 13 | **Balance** | Usage past the plan's included usage | Topped up in the console | $10 to $1,000 at a time; never expires | B |
| 14 | **Plan change** | Costlier plan / cheaper plan | Costlier: a new month starts now and adds what was left of the included usage. Cheaper: from the next month, nothing refunded | | B |
| 15 | **Nothing pays** | Included usage and balance both used up | Running and paused sandboxes are STOPPED (reason UNPAID); nothing starts, resumes or wakes; stored data is still counted; nothing is deleted | A top-up or the next month lifts it within seconds | B, P |
| 16 | **Network** | All traffic | Not metered: the three meters are RUNNING, PAUSED and STORED_GIB | 100 Mbit/s each way per vCPU (SMALL 200, XLARGE 1,600); a server's sandboxes together 800 Mbit/s at most each way. Only TCP and DNS leave | B, L |
| 17 | **Location** | Every sandbox | Same price everywhere | Servers rented from OVHcloud in France; stopped disks and templates in OVHcloud object storage in Gravelines, France | PV, P |
| 18 | **Currency** | Every workspace | Prices in US dollars, without VAT | A workspace billed in euros pays the same numbers in euros, plus VAT in the EU | B, P |
Things **not** offered (so no regime exists): Windows or macOS sandboxes (every sandbox is a Linux VM, H), an IP address per sandbox (ports answer at `https://<port>-<id>.<server>`, SSH at the server's port 2222), volumes (a sandbox's one disk is its size's, A), a resize without a restart (H), discounts for commitment or spot capacity (B lists none).
## Gotchas
1. **The plan price is a monthly minimum.** It comes back as usage included that month, and what is left does not carry over. The balance, by contrast, never expires.
2. **Paused time is billed, at 30%, and paused sandboxes count against the plan's vCPUs at once.** 50 paused SMALL sandboxes fill the $20 plan's 100 vCPUs. Stopped sandboxes are not counted and have no count limit.
3. **The vCPU budget, not usage, can pick the plan.** 50 DEFAULT sandboxes at once are 200 vCPUs: the $100 plan (600), even when their usage is below $100.
4. **Default timers: paused after 5 idle minutes, stopped after 30, never deleted.** Each timer is set per sandbox, 0 turns it off. Idle means no call, stream, link, SSH session, port request, agent turn or `keep_awake` command; a background process alone does not count, so a long build runs with `keep_awake` (LC).
5. **A stop ends processes.** ResumeSandbox boots it again in about 0.2 s with its disk on the server, or about 10 s a GiB from object storage (H).
6. **The size is fixed for a VM's life.** A new size restarts a RUNNING sandbox in a VM of that size, its files kept and its processes ended; a PAUSED one must be resumed or stopped first (H).
7. **Disk only comes with the size.** More disk is a larger size (`UpdateSandbox` with `grow_disk`).
8. **A start past the limit is refused, not queued.** `retry_time` says when it fits.
9. **Only TCP and DNS leave a sandbox**: no UDP, so no QUIC or HTTP/3, and no ping. Private, link-local and shared address ranges, port 25 and HTTP/2 without TLS are always refused (L).
10. **vCPUs and memory are shared with other sandboxes on a server**, each held to its size. A server short of memory pauses sandboxes idle a minute or more early (P).
11. **On this page:** the idle auto-suspend option bills the idle time it catches at $0, but a paused Pethost sandbox bills 30% of its rate. With that option on, Pethost's price leaves out 30% of the caught idle time. The card's `paused_share` knob prices paused time exactly (rate × (1 − 0.7 × paused share)); use it with auto-suspend off.
## Worked example
Workload: 4 vCPU/8 GiB, 50 concurrent × 8 h/day × 22 days = **8,800 sandbox-hours**, 50 GiB snapshots retained, 100 GiB egress.
The size is DEFAULT (exact fit). 50 at once are 200 vCPUs: more than the $20 plan's 100, so the $100 plan (600). Egress is not metered.
| Regime | Compute | Stored / paused | Egress | Plan / balance | **Monthly total** |
|---|---|---|---|---|---|
| $100 plan, stopped between sessions (`StopSandbox`) | 8,800 × $0.036 = $316.80 | 50 GiB-month × $0.03 = $1.50 | $0 | $100 included + $218.30 from the balance | **$318.30** |
| $100 plan, paused between sessions (stop timer off, processes kept) | $316.80 | 50 × 554 h × $0.0108 = $299.16 | $0 | $100 included + $515.96 from the balance | **$615.96** |
| Never paused or stopped (timers off) | 50 × 730 × $0.036 = $1,314 | $0 | $0 | $100 included + $1,214 from the balance | **$1,314** |
| Trial | Not applicable: 4 vCPUs at once (one DEFAULT sandbox), $1 of usage | | | | n/a |
Starts: 50 starts a day is far inside the limit of 300 in any minute. With the default timers instead of `StopSandbox`, each session also ends with 5 idle minutes running and 25 paused: 1,100 × (5/60 × $0.036 + 25/60 × $0.0108) = $8.25 more.
