# Ami kickoff meeting: agenda

**Date:** Dec 15, 2026 · **Length:** 45 minutes

**Goal:** agree on what we want Ami to do first, understand how its UI compares with Furhat skills, and leave with owners for getting it online.

**The idea to start from:** on Furhat, a skill is a program that runs the conversation. On Ami, you configure an **Agent** in Tritium UI and Tritium AI runs the conversation. Your own code, if you need any, becomes a tool the Agent calls.

| Time | Topic | Outcome |
|---|---|---|
| 0–5 | [1. Goals](#1-goals-5-min) | One first use for Ami |
| 5–15 | [2. Ami's UI compared with Furhat skills](#2-amis-ui-compared-with-furhat-skills-10-min) | Shared vocabulary |
| 15–25 | [3. Live demo](#3-live-demo-10-min) | Seen a Core agent run, or a date to see one |
| 25–40 | [4. Decisions](#4-decisions-15-min) | Answers, or an owner for each |
| 40–45 | [5. Next steps](#5-next-steps-5-min) | Owners and dates |

## 1. Goals (5 min)

- What should Ami do first: greet visitors, answer questions, teach a class, run a study?
- Who will use it, and where?
- Which existing Furhat skills, if any, do we want to bring over?

## 2. Ami's UI compared with Furhat skills (10 min)

| In a Furhat skill | In Tritium UI |
|---|---|
| Personality or LLM prompt in code | **Agents:** Main prompt |
| Documents or RAG code | **Agents:** Knowledge tab (Core agent) |
| Voice and language settings | **Agents:** Voice & languages tab |
| States and dialog flow (`onResponse`, `goto`) | No direct equivalent in Core or Pro agents; steer with the prompt. ElevenLabs agents have a flow builder |
| API calls | A tool on a **Pro agent**, built in Agent Builder |
| `furhat.gesture(...)` | **Animator** sequences, saved in **Assets**; expressions are automatic in conversation |
| Wizard buttons | **Telepresence** |
| Starting the skill | **Robots:** assign the agent. **System:** set Active mode. Then turn on **Interaction** |
| Testing on the virtual Furhat | No stand-alone conversation simulator found in the public docs; Ami must be online |

**What we gain:** conversation without code, with interruptions, lip sync and expressions built in.

**What we give up:** exact control over what is said and when, fine turn-taking settings, and running the LLM locally. Conversations run in the cloud and use AI Tokens.

To present this, use slides 3, 8 and 9 of [Building for Ami](../slides/building-for-ami.pdf).

## 3. Live demo (10 min)

If Ami is online and someone has a Tritium login:

1. Create a **Core** agent with a short prompt, and **Publish** it.
2. Assign it to Ami on the **Robots** tab.
3. Set **Active** mode on the **System** tab, then turn on **Interaction**.
4. Ask it a question, interrupt it, and say "mm-hmm" while it talks.

If not, walk through the [first session steps](ami-101.md#your-first-session-with-ami) and set a date for the demo.

## 4. Decisions (15 min)

**Access and network**

- [ ] Who has Tritium logins, and who is the admin?
- [ ] Is Ami online? Has IT approved the [outbound firewall rules](../README.md)?
- [ ] Where will Ami be installed, and on Ethernet or Wi-Fi?

**What we build**

- [ ] Is a no-code Core agent enough, or do we need our own data sources or APIs (Pro)?
- [ ] Does anything need a fixed script or strict dialog order? That is the hardest part to move from a skill.
- [ ] Which tasks stay on Furhat?

**Cost and support**

- [ ] What is the AI Token budget, especially for class use?
- [ ] Who asks Engineered Arts for developer documentation access? It may cover Python Scripts or a direct API.

## 5. Next steps (5 min)

| Action | Owner | Due |
|---|---|---|
| Submit or confirm the firewall request | | |
| Set up Tritium logins | | |
| Write the first Core agent's prompt and knowledge file | | |
| Request developer documentation access | | |
| Schedule the next session, with Ami | | |

This repository is public, so keep names, network details and credentials out of this file.

## Read before or after

- [Ami 101](ami-101.md): operating the robot, for Furhat users
- [Intro to building for Ami](intro-programming-ami.md): agents, tools and the Tritium MCP
- [Setup guide](../README.md): network and installation

The comparison comes from the public Engineered Arts documentation (read Dec 12–13, 2026), not from testing on Ami.
