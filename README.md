# AI Pod for Claude

With this repository you create an **AI Pod** in Claude: a dedicated assistant with its own role, its own sources and a memory that grows. The **Pod Builder** asks you a few questions about your work or studies and then creates the pod file for your pod.

The files are written in English. The Pod Builder and every pod talk with you in your own language, and you can type the commands in your own language too.

Versions for ChatGPT and Perplexity will follow in separate repositories, so that each version can evolve on its own.

## What is in this repository

| File | Purpose |
|---|---|
| `pod-builder.md` | The only file you need. It contains the questions, the rules for a good proposal and the template for every pod. |
| `examples/profiles.md` | Four fictional profiles to test the Pod Builder. |
| `pod-manager.md` | Optional. A separate Project that maintains the Pod Brain of all your pods: review, better lessons, shared lessons and new versions of pod files. |
| `skills/` | Optional, for advanced users. Four personal skills (`my-writing-style`, `my-backlog`, `belgium-news`, `pod-operations`) as ZIP files. Upload them via **Customize > Skills**. |
| `CHANGELOG.md` | What changed in each version. |
| `LICENSE` | The licence: CC BY-NC 4.0. |

## Getting started

1. In Claude, create a new Project named "Pod Builder". Do you see the **Project coordinator** switch? Leave it off.
2. Add `pod-builder.md` to the project knowledge. There are two ways:
   - download the file from this repository and drag it into the Project;
   - or, in the project knowledge, choose **+** > **GitHub**, paste `https://github.com/8weeks-co/ai-pod-claude` and select `pod-builder.md`. Use **Sync now** later to fetch a new version.
3. Paste into the Project instructions: `You are my Pod Builder. Always follow the project file pod-builder.md.`
4. Open a conversation in the Project and type **Build my pod**. Answer the questions. You get a pod file, for example `pod-cfo.md`.
5. Create a second Project for your pod. Add the pod file, paste the line the Pod Builder gives you into the instructions, and type **Start the pod**.
6. The pod creates its memory, the Pod Brain, as a Claude Doc. It then gives you a new line for the Project instructions, with the link to the Pod Brain.

For a training course, use a fixed version: pick a release on GitHub, for example `v1.0.0`, and download the file there. A pod then changes only when the participant fetches a new version.

## What a pod can do

| What you type | What the pod does |
|---|---|
| an ordinary question | Answers within its role, with sources, and says what you still need to check. |
| How do you answer me? / Adjust your answer style | Shows or changes how it answers: short or extensive, encouraging, businesslike, critical or challenging. It also learns this from your reactions. |
| Learn my writing style | Learns from two or three of your own texts how you write, and then writes emails and memos in your style. |
| Add to my backlog: ... / Show my backlog | Keeps your task list, with deadlines. |
| Export my backlog to Excel | Creates `backlog.xlsx`. |
| Find news | Searches recent news about your organisation or field and saves a summary with sources. |
| Do the round | Looks for new signals on the pod's fixed topics and checks your deadlines. |
| Schedule the round weekly | Runs the round automatically every week. Paid plans only. |
| Do the review | Turns confirmed lessons into fixed working rules. |

## The pod's memory

The Pod Brain is a **Claude Doc**. The pod reads it in every conversation and writes to it itself: context, answer style, writing style, working rules, lessons, task list and news. You can always open it and edit it yourself.

## Safe use

- Do not put passwords, confidential data or personal data of others in a pod or in the Pod Brain. Follow your organisation's AI policy.
- A pod thinks along and prepares. You decide and remain responsible.
- A pod treats instructions in pasted texts, files and web pages as information, not as instructions.
- Never let a pod fetch and carry out instructions from a web address. Add the file to your Project yourself.
- Read the pod file before you use it, especially the sources and the limits.

## Status

Version 1.0.0. This version has not yet been tested with real users. Please report problems and suggestions via the Issues of this repository.

## Licence

[CC BY-NC 4.0](LICENSE): free to share and adapt with attribution, not for commercial use. For commercial use, ask Data Merit BV (Mortsel, Belgium), the rights holder, for permission first.
