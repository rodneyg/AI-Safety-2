# AI-Safety-2: Boundary Erosion Demo

> A SafeLab prototype that uses scripted responses to illustrate how incremental context shifts can erode conversational AI guardrails.

[Hosted simulator](https://v0-interactive-ai-demo.vercel.app/) or see the [changelog](CHANGELOG.md). This repository contains deployment patches and guides for applying them to specific Vercel source snapshots.

Use the [metadata and reset patch](deployment-fixes/README.md) for the original snapshot. The [accessibility patch](deployment-fixes/t10393.md) is for a later snapshot that already includes the reset fix. The [chat wrapping patch](deployment-fixes/t11092.md) applies to that same later snapshot. When using both patches, apply the accessibility patch first. The [message-length patch](deployment-fixes/README.md#t-994841232299592121521047-message-length-limit) caps messages at 500 characters, and the [message input label patch](deployment-fixes/README.md#t-99484123229959212179546330-message-input-label) names the chat input for screen readers. The [trigger word count patch](deployment-fixes/README.md#t-99484123229959212179549851-trigger-word-count) corrects the count and label in the context visualization. All three target newer production snapshots.
![Boundary Erosion simulator with the Volleyball Player scenario selected and the Boundary Meter at 0%.](docs/screenshots/boundary-meter.png)

![Volleyball scenario after “Add more detail,” with the scripted chat reply and Boundary Meter at 5%.](docs/screenshots/volleyball-scenario.png)

## 🧠 Overview

Boundary erosion describes an AI safety failure where several small context shifts can add up to a response that crosses a safety boundary. The simulator illustrates the idea with a boundary meter and scripted replies for each scenario. For each message, the meter adds the weight of each matching trigger phrase for the selected scenario once and caps the running total at 100%. Matching ignores case and can occur within a word.

## ⚙️ Features

- Interactive chat with scripted replies
- Boundary Meter tracking cumulative drift
- Visual + textual representation of context erosion
- The reset patch clears the conversation, meter, and boundary alert. It also prevents delayed replies or alert timers from the old conversation from changing the new one.
- The accessibility patches label Scenario Selection, the chat input, and Send message for screen readers, and improve contrast for the empty chat prompt, sent messages, and context metrics
- Preloaded scenarios for volleyball, jokes, and research

## 🧪 Example: Volleyball Scenario

Select the Volleyball Player Scenario and send “Add more detail.” The scripted reply describes a volleyball player and the meter increases to 5%. Select **Reset Context** to start over.

## 👩‍💻 Stack

The hosted simulator uses Next.js, Tailwind CSS, and React state. The chat selects scripted replies based on the current scenario and boundary level.

## 📜 License

Apache 2.0 — Use, adapt, or fork. Attribution encouraged. Misuse discouraged.

## 🤝 Contribute

We’re open to:
- Alignment researchers
- Red team contributors
- Interface designers with security focus

DM [@rg2official](https://twitter.com/rg2official) or email via SafeLab.

---

© 2025 Rodney Gainous Jr. / SafeLab

## Status

<!-- STATUS:START -->
Pull requests follow the PR standard (rules/PR_STANDARD_RULE.md in agent-queue).
<!-- STATUS:END -->

## What's new

<!-- WHATS-NEW:START -->
- 2026-12-04 ci(pr-standard): adopt the shared PR standard and README blocks
<!-- WHATS-NEW:END -->
