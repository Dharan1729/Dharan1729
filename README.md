<picture>
  <source media="(max-width: 600px)" srcset="assets/header-small.jpg">
  <img src="assets/header.jpg" width="100%" alt="Dharan Datta. I design the control layer for AI agents. Three balanced granite boulders over a still lake at sunset, with a small figure standing at the water’s edge.">
</picture>

What agents are authorized to do, what they’re allowed to know, and how you verify what they did. One rule runs through all of it: **the check never lives inside the thing it checks.**

<a href="https://github.com/Dharan1729/aegis"><picture><source media="(max-width: 600px)" srcset="assets/aegis-small.jpg"><img src="assets/aegis.jpg" width="100%" alt="Aegis. Fail-closed authorization for AI agents."></picture></a>

**[Aegis](https://github.com/Dharan1729/aegis)** · *If the lamp goes out, nobody passes.*

The gate every agent request goes through: two verified identities, Cedar policies, a hash-chained audit log. When a dependency goes down, it stays shut: [200 of 200 requests](https://github.com/Dharan1729/aegis/blob/main/results/fail_closed.json) denied across five outages. It also refused [19 of 19 attacks](https://github.com/Dharan1729/aegis/blob/main/results/attacks.json). The median decision takes 4.6 ms.

<a href="https://github.com/Dharan1729/kairos"><picture><source media="(max-width: 600px)" srcset="assets/kairos-small.jpg"><img src="assets/kairos.jpg" width="100%" alt="Kairos. Permission-aware context and cache."></picture></a>

**[Kairos](https://github.com/Dharan1729/kairos)** · *He can only reach his own jars.*

The wall is what a company knows. Kairos scopes it to the reader before it ranks anything, and makes the reader part of the cache key. [Nine attacks on the cache](https://github.com/Dharan1729/kairos/blob/main/docs/benchmarks.md), none got through. 87% recall in 200 tokens.

<a href="https://github.com/Dharan1729/techne-ai-computation-cache"><picture><source media="(max-width: 600px)" srcset="assets/techne-small.jpg"><img src="assets/techne.jpg" width="100%" alt="Techne. A computation cache for LLMs."></picture></a>

**[Techne](https://github.com/Dharan1729/techne-ai-computation-cache)** · *The steps stay. The climbers change.*

The steps are the operation, the climbers are the numbers. Techne caches the operation instead of the answer, so it still works when the numbers change. An operation is promoted only after five agreements on different inputs. [20 logged experiments](https://github.com/Dharan1729/techne-ai-computation-cache/blob/main/docs/experiment-log.md), with real GPTCache and RedisVL among the baselines.

<a href="https://github.com/Dharan1729/ARVO"><picture><source media="(max-width: 600px)" srcset="assets/arvo-small.jpg"><img src="assets/arvo.jpg" width="100%" alt="ARVO. Satellite change detection for Hyderabad’s lakes."></picture></a>

**[ARVO](https://github.com/Dharan1729/ARVO)** · *Rain turns soil green. Concrete stays grey.*

In the dry season, both look alike from orbit. ARVO watches 571 lakes with optical and radar imagery, and uses the monsoon as its confirmation test. On areas it never trained on, its land model reaches [0.670 mIoU against 0.500](https://github.com/Dharan1729/ARVO/blob/main/docs/eval/RESULTS.md) for a tuned baseline, measured as agreement with a reference map. Detection is automated. Judgment stays with an officer.

<picture><source media="(max-width: 600px)" srcset="assets/voiceops-small.jpg"><img src="assets/voiceops.jpg" width="100%" alt="VoiceOps. Failure tracing for AI phone agents."></picture>

**VoiceOps** · *An ear for the first wrong word.*

Voice agents went from talking to doing. VoiceOps checks the doing: it tests an agent before launch, follows every call from the caller’s voice to the saved record, and turns each mistake into a test the next version has to pass. [Watch the film](https://dharandatta.com/work/voiceops/#film). Private code.

## From perception to permission

I started with models that see, moved to models that retrieve, and now work on models that act.

| | |
|:--|:--|
| **Cornerstone OnDemand** | AI that acts inside large companies, and its permissions.<br><sub>AI Engineer, 2026 to now</sub> |
| **U.S. Pharmacopeia** | Search over medicine standards, with every passage tied to its section.<br><sub>Data Scientist, 2025 to 2026</sub> |
| **TAO Digital Solutions** | Aerial images and laser scans, stock forecasts, clinical recordings.<br><sub>ML Engineer, 2024 to 2025</sub> |
| **Intel** | A prototype that spots riders without helmets and reads number plates.<br><sub>Computer Vision Intern, 2023</sub> |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/close-night-small.jpg">
  <source media="(max-width: 600px)" srcset="assets/close-dawn-small.jpg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/close-night.jpg">
  <img src="assets/close-dawn.jpg" width="100%" alt="Putting agents into production? I’d like to talk. The same three boulders, at dawn or at night to match your GitHub theme.">
</picture>

[dharandatta.com](https://dharandatta.com) · [LinkedIn](https://www.linkedin.com/in/dharan-datta)
