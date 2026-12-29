<!-- ========================================================= -->
<!-- AFTERPACKET PROFILE                                       -->
<!-- Edit TEMPLATE.md, not README.md. README is generated.     -->
<!-- ========================================================= -->
<p align="center">
<img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/bog.gif" width="100%" alt="Pixel art: a wild bot walks up to a sundew plant and tries admin/admin. It works. The plant grabs it. The bot is now evidence."/>
</p>

<p align="center">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=I+build+honeypots+that+lie+convincingly.;Bots+do+math+here.+Humans+don%27t+do+CAPTCHAs.;I+break+chatbots+on+purpose.;I+watch+the+internet+fall+over.;I+gave+an+AI+god+mode+in+Pok%C3%A9mon." alt="Things I do, typed out one at a time"/>
</p>

<p align="center">
<img src="https://komarev.com/ghpvc/?username=AfterPacket&label=Profile+Views&color=1F6FEB&style=for-the-badge" alt="Profile views"/>
<img src="https://img.shields.io/github/followers/AfterPacket?style=for-the-badge&color=1F6FEB" alt="Followers"/>
<img src="https://img.shields.io/github/stars/AfterPacket?style=for-the-badge&color=1F6FEB" alt="Stars"/>
</p>

---

## Whoami

I got my handle at DEF CON 25 in 2017. It was my first time there, I didn't have
an official name beyond a gaming tag, and a name generator spat out "AfterPacket."
It stuck. Everything since has been under that banner.

I build tools for defenders who'd rather **understand** attackers than just block
them: honeypots that lie, proof-of-work gates instead of CAPTCHAs, a platform
that breaks LLMs on purpose, and a monitor that watches when the wires go dark.

I don't trust third-party services with my data, so I self-host everything,
document it, and publish the source. If you can't read the code, you can't trust
the defense.

---

## You found an open port

It's 3 a.m. Port 22 is open. Nobody's watching, as far as you know.

**What do you do?** *(click one)*

<details>
<summary><b>Try <code>admin / admin</code></b></summary>
<br>

It works. It always works. **That should worry you.**

There's a nice little company website, a few believable users, and a config file
with a database password just lying there. Lucky you.

<details>
<summary><b>Download the big backup file</b></summary>
<br>

It says 10 MB. It's arriving at about 3 KB per second. You'll be here for an hour.

You are now standing in **[Drosera](https://github.com/AfterPacket/Drosera)**. Every key you pressed was
recorded, and the session is being turned into a video.

<details>
<summary><b>Keep poking until it bans you</b></summary>
<br>

You get one last redirect on the way out.

It's a rickroll. That's a real feature. If you came in over SSH, you get it in
ASCII art.

🏁 **Ending: Evidence**

</details>
</details>
</details>

<details>
<summary><b>Forget SSH. There's a water pump on port 502</b></summary>
<br>

A real industrial controller, right there on the internet. You tell it to flip a
switch.

It says yes. Nothing moves, because there is no pump. There's just
**[Utricularia](https://github.com/AfterPacket/Utricularia)**, a pretend pumping station, and it has started
keeping score.

<details>
<summary><b>Dig deeper for passwords</b></summary>
<br>

You find some, four layers down. They were planted there. Nobody else in the
world has them, so if they ever turn up, I'll know where they came from.

🏁 **Ending: Bait taken**

</details>
</details>

<details>
<summary><b>Send ten thousand bots at the website</b></summary>
<br>

Each one is handed a math problem. The more suspicious it looks, the harder the
math gets.

Congratulations, you're now paying for a lot of electricity.
**[Pow-Shield](https://github.com/AfterPacket/pow-shield-php)** thanks you for your work.

🏁 **Ending: Homework**

</details>

<details>
<summary><b>Close the laptop and go outside</b></summary>
<br>

Best opsec anyone's shown all week.

🏆 **Ending: You win**

</details>

---

## The bog

My honeypots are named after carnivorous plants, and each one traps attackers
differently. That's not a metaphor, it's the design spec.

| | <a href="https://github.com/AfterPacket/Drosera"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/drosera.gif" width="144" alt="Drosera, a smiling sundew with sticky red leaves"/></a><br>[Drosera](https://github.com/AfterPacket/Drosera)<br>*the sundew* | <a href="https://github.com/AfterPacket/Utricularia"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/utricularia.gif" width="144" alt="Utricularia, a round underwater bladderwort eating a small bot"/></a><br>[Utricularia](https://github.com/AfterPacket/Utricularia)<br>*the bladderwort* |
|---|:---:|:---:|
| **Looks like** | A small business with bad passwords | A water pump controller somebody left online |
| **Actually is** | Seven fake services and a lot of glue | A simulated pumping station with nothing attached |
| **Diet** | Password guessers, scanners, worms | People who touch industrial controls that aren't theirs |
| **Signature move** | A 10 MB file at 3 KB per second | Four layers of loot, with fake passwords at the bottom |
| **Parting gift** | A rickroll | A score that remembers you next time |
| **The real plant** | Its glue looks exactly like morning dew | Snaps shut in about half a millisecond |

---

## Today's menu

Real malware that flew into Drosera. Every name links to the full writeup.

| Specimen | What it does | Tasting notes |
|---|---|---|
| [MIRAI_OHSHIT](https://github.com/AfterPacket/drosera-threat-intel/blob/main/reports/MIRAI_OHSHIT_analysis_8b1a2fb6.md) | Tries 15 kinds of processor until one runs | Saves itself in a file called `WTF`. My reaction too |
| [PERLBOT_SHELLBOT](https://github.com/AfterPacket/drosera-threat-intel/blob/main/reports/PERLBOT_SHELLBOT_analysis_03a4f492.md) | A Perl bot that takes orders over IRC | Aged like it's 2004. Its twin differs by one line, and VirusTotal had never seen it |
| [BOTKILL_PROCWIPE](https://github.com/AfterPacket/drosera-threat-intel/blob/main/reports/BOTKILL_PROCWIPE_analysis_41d9a2a0.md) | Breaks in, then evicts the other malware | One of the two arrived broken and couldn't run |
| [GSOCKET_SSHIT](https://github.com/AfterPacket/drosera-threat-intel/blob/main/reports/GSOCKET_SSHIT_analysis_22585585.md) | Hides in five places and tells its owner if you remove it | Clingy |

**Takeout:** a blocklist of the kitchens, safe to `curl` on a schedule. Shared CDN
ranges never make the list.

```bash
curl -fsSL https://raw.githubusercontent.com/AfterPacket/drosera-threat-intel/main/blocklist.txt
```

Full kitchen: **[drosera-threat-intel](https://github.com/AfterPacket/drosera-threat-intel)** (TLP:WHITE).

---

## Newest arrival: Maria

<a href="https://github.com/AfterPacket/maria-pokemon-agent">
<img src="https://raw.githubusercontent.com/AfterPacket/maria-pokemon-agent/main/docs/images/banner.png" width="100%" alt="Maria standing in six strips of Pokémon Crystal, each in a different color"/>
</a>

> "These walls are made of numbers. Let me poke one."

**[Maria](https://github.com/AfterPacket/maria-pokemon-agent)** is an AI that plays Pokémon and hacks it while
it runs. She rewrites the game's memory live, talks out loud, and listens through
my microphone. As far as she knows, I'm a voice from the sky.

Her goal is to become Champion by any means necessary, and she's done it in Red,
Blue, Gold and Crystal. In Red she flipped one byte so the final battle counted as
a wild encounter, then caught her rival's Pokémon to win. She has also set a
mountain on fire.

**[Read the full story](https://blog.lassiter.eu/i-gave-an-ai-god-mode-in-pokemon-she-became-champion-five-times/)**
or bring your own ROM and prompt and [build your own](https://github.com/AfterPacket/maria-pokemon-agent#setup).

---

## The rest of the party

<table>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/maria-pokemon-agent"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/maria.gif" width="96" alt="Maria sprite"/></a></td>
<td>

**[Maria](https://github.com/AfterPacket/maria-pokemon-agent)** · *the chaos mage*<br>
Plays Pokémon. Cheats at Pokémon. Believes I am the sky.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/maria-pokemon-agent?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/maria-pokemon-agent?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/vexor"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/vexor.gif" width="96" alt="Vexor sprite"/></a></td>
<td>

**[Vexor](https://github.com/AfterPacket/vexor)** · *the interrogator*<br>
Red-teams LLMs across the OWASP GenAI Top 10 with automated jailbreaks, mutation engines and PromptFoo imports. If your model can be talked into saying "ok", Vexor finds out before someone else does.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/vexor?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/vexor?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/pow-shield-php"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/pow-shield.gif" width="96" alt="Pow-Shield sprite"/></a></td>
<td>

**[Pow-Shield](https://github.com/AfterPacket/pow-shield-php)** · *the tank*<br>
Adaptive SHA-256 puzzles for PHP and WordPress. No CAPTCHA, no tracking. Your browser does a little math and you are in. Nobody has to find the traffic lights.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/pow-shield-php?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/pow-shield-php?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/partially.online"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/partially-online.gif" width="96" alt="partially.online sprite"/></a></td>
<td>

**[partially.online](https://github.com/AfterPacket/partially.online)** · *the lookout*<br>
Watches the internet go dark in real time, using IODA, OONI and Cloudflare Radar. When a country drops off the map, the "why" matters more than the "what". <a href="https://partially.online">See the live map</a>.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/partially.online?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/partially.online?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/Social-Hunt"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/social-hunt.gif" width="96" alt="Social Hunt sprite"/></a></td>
<td>

**[Social Hunt](https://github.com/AfterPacket/Social-Hunt)** · *the ranger*<br>
OSINT toolkit: usernames across hundreds of sites, breach lookups, reverse image search. Self-hosted, no API keys needed to start.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/Social-Hunt?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/Social-Hunt?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
<tr>
<td width="120" align="center"><a href="https://github.com/AfterPacket/secure-blog-cms"><img src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/main/assets/secure-blog.gif" width="96" alt="Secure Blog CMS sprite"/></a></td>
<td>

**[Secure Blog CMS](https://github.com/AfterPacket/secure-blog-cms)** · *the scribe*<br>
A blog with no database to steal. Argon2id, CSP headers, 2FA and alerting, because every other flat-file CMS treated security as an afterthought.<br><br><img src="https://img.shields.io/github/stars/AfterPacket/secure-blog-cms?style=flat-square&color=1F6FEB&labelColor=161B22" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/AfterPacket/secure-blog-cms?style=flat-square&color=79C0FF&labelColor=161B22" alt="Last commit"/>

</td>
</tr>
</table>

<details>
<summary><b>Side quests</b></summary>
<br>

| Repo | What it does |
| --- | --- |
| [War Room](https://github.com/AfterPacket/War-Room) | Geopolitical intelligence dashboard |
| [CDN Origin Audit](https://github.com/AfterPacket/cdn-origin-audit) | Finds exposed origins behind CDNs |
| Network Tools | Packet analysis and debugging |
| AI Security Labs | Prompt injection and jailbreak research notes |
| Cryptography Experiments | Applied crypto: PoW, signed cookies, adaptive difficulty |
| Web Security Utilities | Misc defensive tooling |

</details>

<details>
<summary><b>Inventory</b> (the stack)</summary>
<br>

**Languages:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Infrastructure:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=for-the-badge&logo=elastic&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

**Security tooling:**
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge&logo=suricata&logoColor=white)
![YARA](https://img.shields.io/badge/YARA-0A0A0A?style=for-the-badge)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C31E39?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge)

</details>

---

## Quest log

What I'm working on right now:

- **Drosera v1.0** — getting the core platform to a stable release
- **Utricularia protocol expansion** — adding DNP3 and S7comm so the PLC
  deception covers more vendor ecosystems
- **Attacker replay system** — record a session from one honeypot, replay it
  against another to see if detection catches it
- **Public REST API** for honeypot telemetry so other tools can pull feeds
  programmatically
- **AI-powered IOC enrichment** — correlating captures against threat feeds
  without manual triage
- **Internet censorship timeline** — a historical record, not just a live view

---

## Stats

<p align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=AfterPacket&theme=github-azure&hide_border=true&area=true&color=1F6FEB&line=58A6FF&point=79C0FF" alt="Activity Graph" width="100%"/>
</p>

<p align="center">
<img src="https://streak-stats.demolab.com?user=AfterPacket&theme=github-dark-blue&hide_border=true" alt="Streak stats"/>
</p>

<p align="center">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AfterPacket&theme=github_dark" alt="GitHub stats"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AfterPacket&theme=github_dark" alt="Top languages by repo"/>
</p>

<!-- The contribution snake eats through the graph above.
     Generated daily by GitHub Actions → output branch.
     Matches the carnivorous plants theme: the snake consumes. -->
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AfterPacket/AfterPacket/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AfterPacket/AfterPacket/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/AfterPacket/AfterPacket/output/github-snake.svg" />
</picture>
</p>

### Recent activity

* ![push](https://img.shields.io/badge/push-4c9be8?style=flat-square) ⬆️ Pushed to [`main`](https://github.com/AfterPacket/maria-pokemon-agent/tree/main) in **[AfterPacket/maria-pokemon-agent](https://github.com/AfterPacket/maria-pokemon-agent)** ([`1560acb`](https://github.com/AfterPacket/maria-pokemon-agent/commit/1560acb37db556b6499b3461dd3ce059bf8382bf)) — `19 hours ago`
* ![push](https://img.shields.io/badge/push-4c9be8?style=flat-square) ⬆️ Pushed to [`main`](https://github.com/AfterPacket/maria-pokemon-agent/tree/main) in **[AfterPacket/maria-pokemon-agent](https://github.com/AfterPacket/maria-pokemon-agent)** ([`2bb3e6f`](https://github.com/AfterPacket/maria-pokemon-agent/commit/2bb3e6f1285fb043f2c361e367fe035e1374e76e)) — `21 hours ago`
* ![push](https://img.shields.io/badge/push-4c9be8?style=flat-square) ⬆️ Pushed to [`output`](https://github.com/AfterPacket/AfterPacket/tree/output) in **[AfterPacket/AfterPacket](https://github.com/AfterPacket/AfterPacket)** ([`efb84a9`](https://github.com/AfterPacket/AfterPacket/commit/efb84a9b2d2c8ca67b40011f1c8372bfb1a46b69)) — `a day ago`
* ![push](https://img.shields.io/badge/push-4c9be8?style=flat-square) ⬆️ Pushed to [`main`](https://github.com/AfterPacket/maria-pokemon-agent/tree/main) in **[AfterPacket/maria-pokemon-agent](https://github.com/AfterPacket/maria-pokemon-agent)** ([`acc3f1c`](https://github.com/AfterPacket/maria-pokemon-agent/commit/acc3f1cda625dc81cd663a192246674154ccdd91)) — `21 hours ago`
* ![push](https://img.shields.io/badge/push-4c9be8?style=flat-square) ⬆️ Pushed to [`main`](https://github.com/AfterPacket/maria-pokemon-agent/tree/main) in **[AfterPacket/maria-pokemon-agent](https://github.com/AfterPacket/maria-pokemon-agent)** ([`4b4a320`](https://github.com/AfterPacket/maria-pokemon-agent/commit/4b4a32064fd1b36e4e91241b21c08221c28869a3)) — `21 hours ago`

---

## How I think about this work

I'd rather watch an attacker for an hour than block them in a second. Blocking
teaches you nothing. Every probe, every credential attempt, every lateral
move is a data point — and enough data points become a profile, and enough
profiles become a pattern, and patterns are what actually let you get ahead
of the next attack instead of reacting to the last one.

I build everything privacy-first and self-hostable because defenders shouldn't
have to hand their telemetry to a third party to get value from it. If I
wouldn't run it on my own infrastructure, I don't ship it.

Open source isn't charity — it's force multiplication. Every person who runs
Drosera makes the blocklist smarter. Every person who runs Vexor makes the
next LLM harder to jailbreak. That's the whole point.

---

## Contact

**Humans:** email or Mastodon is the best way to reach me.<br>
**Bots:** the door's open. That should worry you.

<p align="center">
<a href="https://github.com/AfterPacket"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github" alt="GitHub"/></a>
<a href="https://mastodon.social/@AfterPacket"><img src="https://img.shields.io/badge/Mastodon-6364FF?style=for-the-badge&logo=mastodon&logoColor=white" alt="Mastodon"/></a>
<a href="https://x.com/AfterPacket"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
<a href="https://mewe.com/afterpacket"><img src="https://img.shields.io/badge/MeWe-17377F?style=for-the-badge&logo=mewe&logoColor=white" alt="MeWe"/></a>
<a href="mailto:AfterPacketTru@protonmail.com"><img src="https://img.shields.io/badge/ProtonMail-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email"/></a>
</p>

<p align="center">
<a href="https://buymeacoffee.com/galorr"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"/></a>
<a href="https://paypal.me/ThatGuyJ89"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="PayPal"/></a>
</p>

---

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:0D1117,20:161B22,40:1F6FEB,70:58A6FF,100:79C0FF" width="100%" alt=""/>
</p>

<p align="center">
<b>Build. Defend. Share.</b><br/>
<i>Every attacker interaction is an opportunity to learn.</i>
</p>
