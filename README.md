# claude-analysis
> Check the environment you use Claude from, and crowdsource which environments get accounts banned: exit IP and device fingerprint checks, open source and privacy-first

Detector: <https://claude-analysis.ohaze.workers.dev> | Survey: <https://claudeban.ohaze.workers.dev> | Source: <https://github.com/Nooobhh/claude-analysis>

One repository, two sites, both with a Chinese interface:

- The **detector** is the main project and is maintained for the long term. Open the page and it checks, in your browser, the network environment and device fingerprint you reach Claude with. You get a verdict in a few seconds, with no sign-up and no extension.
- The **survey** is a side site for a limited time. It anonymously collects which environments and which kinds of use got an account banned. It may go offline once there is enough data; the detector is not affected.

**English · [简体中文](README.zh-CN.md)**

## Why

The question people in mainland China ask most about Claude is "will my setup get me banned?" Most checker sites only answer whether the IP is clean, then add a score with no visible basis. Nobody has used data to show which factors are actually linked to bans.

This project tries to do both properly:

- **Checks with stated reasons**: every check states its rule and why. When IP databases disagree, their answers are shown side by side; the site does not pick one and gives no overall score.
- **Conclusions from data**: a crowdsourced survey links the environment to the ban outcome, and the summary is public, so you can see which factors are related to bans and which are only a worry.

All code and privacy handling are public. The commit link in every page footer is the code running live, so you can check it line by line.

## What the detector shows

At the top is a verdict card: how many checks are abnormal, need attention or are normal; whether the network environment and the device fingerprint pass; and a list of problems found (click one to jump to it). Below it are five sections:

- **IP info**: the exit IP Claude sees, with its region, whether it is a native IP, the network type (home broadband, business line, datacenter, mobile network and so on), ASN, ISP and location; and risk flags such as VPN, proxy, Tor, abuse reports and a risk score. proxycheck.io and ipapi.is are queried side by side.
- **Exits**: which exit claude.ai, api.anthropic.com, sites inside China, WebRTC and the DNS resolvers each go through, compared in one table. It also checks whether Claude traffic goes through the proxy, whether 8 Anthropic domains share one exit, and whether the exit IP changes within 10 seconds.
- **Leaks**: one card per WebRTC STUN server and per DNS resolver, showing whether any of them bypasses the proxy and exposes a Chinese IP or a Chinese resolver. Each can be re-run on its own.
- **Availability**: latency to claude.ai and api.anthropic.com, and Claude's official service status. Can be re-run on its own.
- **Environment fingerprint**: system time zone, browser language, region format, Chinese fonts, and Chinese browsers or devices; then a cross-check of whether the time zone and language contradict where the IP is.

IPs are shown in full by default. Turn off the 显示 IP (show IP) switch at the top right to mask them before taking a screenshot to ask for help.

## Survey and data summary

- **Filling it in**: five steps (account status, where the account came from, network environment, usage habits, confirm and submit), mostly multiple choice. In the network step you can take the answers from the detector: paste its 结果码 (result code) instead of filling them in by hand. The result code holds only the detector's verdicts and no IP; the IP attributes carry the detector's signature, so the survey can confirm they were not changed.
- **Updating later**: after submitting you get a management link. If the account is banned later or restored on appeal, come back and update its status, or delete the whole response. When questions are added, responses already submitted can answer them too.
- **Reading the data**: the survey's 数据汇总 (data summary) page plots responses in four quadrants, by whether the environment is clean and whether the usage breaks the rules, one dot per response. Below it, sections on the account, the network environment and usage habits compare the share of banned accounts for each option. Numbers from small samples are marked 低样本 (low sample): not hidden, not overstated.

## Privacy

- Your Chinese exit IP (your real broadband IP) is only shown in your browser and never sent to any server.
- The detector's server only receives the Claude exit IP, to look up its attributes. The cache key is a salted hash that expires after 24 hours, and there are no access logs.
- The environment fingerprint is computed locally and not uploaded. The result code is put together in the browser and holds no IP; it only leaves your device if you paste it into the survey yourself.
- The survey does not read or store IPs, and collects no email or account. The data summary only sends counts per group; no single response's answers can be seen.
- No analytics, ads or tracking scripts, and no scripts or fonts from a CDN. The privacy pages of both sites list every third-party service the browser contacts.

## Credits

- [MyIP](https://github.com/jason5ng32/MyIP) (MIT): the approach to IP, WebRTC and DNS leak checks
- [flag-icons](https://github.com/lipis/flag-icons) (MIT): flag icons
- [APNIC](https://www.apnic.net) delegation data: IP ranges of mainland China

## License

[AGPL-3.0](./LICENSE)

## History

Release notes are in [Releases](https://github.com/Nooobhh/claude-analysis/releases); earlier versions are in the [CHANGELOG](https://github.com/Nooobhh/claude-analysis/blob/bb63685e7d6da871f3737286a921aa342c19d120/CHANGELOG.md) (Chinese).
