# AI Horse Race (prototype, 2026-11-22)

Kong's idea: AI models and assistants shown as horses. How far each runs is driven by a sourced metric that changes by era. Nothing is invented; every figure has a source URL and a date.

## Eras and metrics

- **Era 1a (2012–2017):** ImageNet ILSVRC top-5 accuracy (100 minus official/paper top-5 error). Starts with AlexNet (Krizhevsky, Sutskever, Hinton) winning ILSVRC 2012 on Fei-Fei Li's ImageNet.
- **Era 1b (2018–Nov 2022):** Language-model training compute (FLOP) from Epoch AI's public notable-models database, plus parameter counts on the labels. No comparable user counts exist yet.
- **Era 2 (30 Nov 2022–now):** Company-reported active users, held as a step function from each announcement (no interpolation between announcements). Weekly and monthly counts are not comparable.

Model-version releases (GPT-3→6, Claude 1→4, Gemini, Grok 1→4, Llama, DeepSeek, and later sourced flagships) are timeline markers. A horse shows a short visual burst when the playhead passes its release. The burst is an event annotation, not a measured change in position.

## Files

- `data-sources.md` — evaluation of candidate feeds, including switching data.
- `latest-users.csv` — latest official user figures plus one consistent cross-model web-traffic proxy (Similarweb, October 2026).
- `imagenet-ilsvrc.csv` — sourced ImageNet results.
- `language-models-epoch.csv` — Epoch AI compute/parameters for milestone models.
- `user-announcements.csv` — official active-user announcements over time.
- `model-releases.csv` — official model-version release dates.
- `switching.md` is folded into `data-sources.md` (Recon Analytics AI Pulse, Stack Overflow, overlap studies).

Open question still in force: there is no single public feed that is truly “active users” for every assistant, on the same definition, at the same time.
