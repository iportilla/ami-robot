# Intro: building for Ami with Agents, tools and the Tritium MCP

Last updated: Dec 13, 2026

This guide is for people who have programmed **Furhat** (Kotlin skills, the Realtime API, or Creator) and now want to build for **Ami**, Engineered Arts' robot. It is the Ami companion to the Furhat guide [Intro: programming Furhat with Kotlin skills and the Realtime API](https://github.com/iportilla/furhat-rag/blob/main/guides/intro-kotlin-skills-and-realtime-api.md).

The biggest change: **on Furhat your code runs the conversation; on Ami an Agent runs it and your code becomes a tool the Agent calls.**

New to Ami? Start with [Ami 101](ami-101.md) for operating the robot, and see [Ami vs the Furhat Realtime API](ami-vs-furhat-realtime-api.md) for a detailed event-by-event mapping.

> Everything here comes from the public Engineered Arts documentation (read Dec 12–13, 2026). The developer section, which covers Python Scripts, nodes and lower-level APIs, needs a login and isn't covered. Where this guide says "not documented", it means not on the public pages.

---

## 1. Four ways to build for Ami

```mermaid
flowchart TB
    subgraph Cloud["Tritium cloud: tritiumrobot.cloud"]
        direction LR
        Core["Core agent<br/>prompt + knowledge<br/>(no code)"]
        Pro["Pro agent<br/>Agent Builder: model,<br/>data, tools"]
        EL["ElevenLabs agent<br/>+ Tritium MCP"]
        AI["Tritium AI<br/>speech, LLM, voice, expressions"]
        Core --> AI
        Pro --> AI
    end
    subgraph Robot["Ami: Tritium OS"]
        direction LR
        Body["Listening · speaking · face<br/>gaze · gestures · perception"]
        Scripts["Python Scripts<br/>(developer tool)"]
        Seq["Sequences<br/>made in Animator"]
    end
    Cloud <-->|"robot connects out on 443"| Robot
    API["Your API or MCP server"]
    Pro -->|"tool calls"| API
    EL -->|"tool calls"| API
    EL -->|"robot abilities via the Tritium MCP"| Robot
```

| | Core agent | Pro agent | ElevenLabs agent | Python Scripts |
|---|---|---|---|---|
| What you write | A prompt, plus knowledge files | A prompt, model choice, data sources and tools in Agent Builder | A conversation flow in ElevenLabs | Python that runs on the robot |
| Where it's built | Tritium UI | Engineered Arts Agent Builder, linked into Tritium UI | Your ElevenLabs account, linked into Tritium UI | Scripts tab in Tritium UI |
| Choose the LLM | No | Yes | In ElevenLabs | — |
| Call your own code | No | API function calls, web search, MCP servers | Integrations and MCP servers | Yes |
| Needs another account | No | Agent Builder | ElevenLabs | No |
| Closest Furhat idea | Creator | A Kotlin skill that calls APIs | A Realtime API client with its own voice stack | A skill installed on the robot |

The Engineered Arts docs recommend Agents for most customers. Python Scripts and persona scripts are for advanced workflows.

**Movement is separate from all four.** Gestures are **sequences** keyframed in Animator and played from Assets, Telepresence or code. During conversation, Tritium AI drives lip sync and facial expressions automatically. See [Ami 101: Movement](ami-101.md#movement-animator-sequences-and-expressions).

---

## 2. Who runs the conversation loop

```mermaid
sequenceDiagram
    actor U as User
    participant F as Furhat
    participant C as Your code
    U->>F: speaks
    F-->>C: response.hear.end {text}
    C->>C: retrieve + call your LLM
    C->>F: request.speak.text {answer}
    F->>U: speaks
```

On **Furhat**, your program owns the loop: it receives what was heard, decides, and tells the robot what to say.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Ami + Agent<br/>(Tritium AI)
    participant T as Your tool<br/>(API or MCP server)
    U->>A: speaks
    A->>A: LLM reads prompt + knowledge
    opt the LLM decides it needs your data
        A->>T: tool call, e.g. lookup_room("library")
        T-->>A: {"floor": 2}
    end
    A->>U: speaks, with lip sync and expressions
```

On **Ami**, the Agent owns the loop: Tritium AI hears, thinks and speaks. Your code only runs when the LLM decides to call one of your tools. Designing for Ami means writing **a good prompt and good tools** rather than a dialog flow.

---

## 3. Core agents: the no-code start

Create one under **Agents → Create agent → Core**. It has four tabs:

| Tab | What you set |
|---|---|
| **Agent** | The Main prompt: personality and goals. Leave **Include default robot prompt** on unless you want to control every instruction. |
| **Voice & languages** | Primary language and voice, secondary languages in priority order (ISO 639-3 codes), and a **Voice prompt** for tone and delivery |
| **Knowledge** | Files the agent can draw on: FAQs, product details, venue information |
| **Abilities** | Which chat modes (Interaction, Silent, Conference) and robot capabilities the agent may use. Enable only what it needs. |

The docs suggest organising long prompts with headings. A flower-shop example, matching the furhat-rag labs:

```text
# Personality
You are a cheerful assistant at Rose Avenue Flowers. Keep answers to two or three short sentences.

# Goals
Answer questions about opening hours, delivery and flower care, using the knowledge files.

# Boundaries
If the answer isn't in your knowledge, say you don't know and suggest calling the shop.
```

Upload `flower_shop.txt` under **Knowledge**, then **Publish**, assign the agent to Ami on the Robots tab, and turn on the **Interaction** toggle. That is Ami's equivalent of the whole RAG lab, without code.

---

## 4. Pro agents: your model, your data, your tools

A Pro agent is built in the **Engineered Arts Agent Builder** and linked into Tritium UI. On top of a prompt, you can:

- **choose the LLM** from several models;
- **connect data sources:** files, website URLs, Google Drive, Microsoft OneDrive and more;
- **add tools:** API function calls, web search, MCP servers and more.

In Tritium UI a Pro agent has three tabs: **Agent builder** (opens Agent Builder), **Voice & languages** and **Abilities**. Prompt and knowledge live in Agent Builder.

**To make it appear in Tritium UI**, set **Access Permissions** to **My Organization** and enable **List in Organization Catalog** in Agent Builder. Otherwise it won't show in the agents list.

### Turning a skill's API call into a tool

Where a Furhat skill would call an API after hearing the user, a Pro agent gets a **tool** with a clear name and description, and the LLM decides when to call it:

```text
Main prompt:
# Goals
Help visitors find rooms. When someone asks for a room,
call the lookup_room tool and tell them the floor.

Tool (Agent Builder → Tools → API function call):
name:        lookup_room
description: Find which floor a room is on
input:       room name (string)
endpoint:    https://your-api.example/rooms?name={name}
```

These fields show what to fill in; they are not a documented file format. Agent Builder's own documentation is linked from the Agents page.

**Tool design tips:**

- Name and describe tools so the LLM knows when to use them: the description is part of the prompt.
- Keep them **read-only or narrowly scoped**. The LLM calls them whenever it decides to, including by mistake.
- Return short, plain data. The robot will speak whatever the agent makes of it.

---

## 5. ElevenLabs agents and the Tritium MCP

An ElevenLabs agent is designed in your ElevenLabs account (visual flow builder, voices, integrations) and linked into Tritium UI. The **Tritium MCP** server lets that agent use the robot's own abilities as tools.

```mermaid
flowchart LR
    EL["ElevenLabs agent<br/>flows, voice, integrations"] -->|"MCP: Streamable HTTP<br/>Bearer: Tritium MCP Credential<br/>header tritium-robot-id"| MCP["Tritium MCP<br/>tritiumrobot.cloud/api/v1/mcp/agent"]
    MCP --> R["Ami's abilities"]
    EL -->|"integrations, MCP servers"| Y["Your services"]
```

**Setup**, from the Engineered Arts ElevenLabs page:

1. **Connect the account:** Agents → Create agent → ElevenLabs → Manage. Create an ElevenLabs API key with **Write** access for ElevenLabs Agents and paste it into the Integration tab.
2. **Workspace setup, once (admins):**
   - In ElevenLabs Agent Builder, add an auth connection **Tritium MCP Credential** (Bearer Token, provider Engineered Arts), using the MCP credential from the ElevenLabs management panel in Tritium UI.
   - Add a custom MCP server **Engineered Arts Robot Tools**: Streamable HTTP, URL `https://tritiumrobot.cloud/api/v1/mcp/agent`, that credential, and a request header `tritium-robot-id` from the dynamic variable `secret__tritium_robot_id`.
3. **Per agent:**
   - Add the **Engineered Arts Robot Tools** MCP server to the agent.
   - Add the **`vad_score`** client event, so the robot can play a thinking animation while the agent generates.
   - Turn off the **End conversation** system tool, to avoid unintended hang-ups.
   - Optionally turn off **Take Turn After Silence**, for a quieter, more patient robot.
4. **In Tritium UI:** set Abilities, choose whether to **Include default robot prompt**, **Publish**, assign to Ami, and turn on Interaction.

Which tools the Tritium MCP exposes isn't listed in the public docs. Connect it and look at the tool list in ElevenLabs.

---

## 6. Python Scripts on the robot

The **Scripts** developer tool in Tritium UI develops and runs Python directly on Ami. Persona scripts live in a `Personas/` folder there; press Play next to one to make it active. System services (motors, speech, audio) run as Tritium OS **nodes**, which you can watch and restart under System → Nodes.

That's as far as the public docs go. The Python API is in the developer documentation, which needs a login. Use Scripts when no agent or tool can do the job, and ask Engineered Arts for developer access first.

---

## 7. Turn-taking on Ami

On Furhat, you tune turn-taking yourself, as in the [turn-taking lab](https://github.com/iportilla/furhat-rag/tree/main/furhat-turn-taking): streaming, fillers, barge-in, end-of-speech timeout. On Ami, Tritium AI handles it. What the docs describe:

| Furhat lab setting | On Ami |
|---|---|
| Barge-in | Built in: users can interrupt with a new question or comment, and Ami **usually stops if what they say is relevant**. Short acknowledgements such as "mm-hmm" or "okay" may not interrupt it. |
| Filler / thinking cue | ElevenLabs agents: with the `vad_score` client event on, the robot plays a thinking animation while the agent generates. Not described for Core and Pro agents. |
| Speaking after silence | ElevenLabs agents: **Take Turn After Silence** (turn off for a patient robot) |
| Groups | **Conference** chat mode: waits for pauses in the group and may reply with gestures instead of words |
| Listen without replying | **Silent** chat mode |
| End-of-speech timeout, streaming | Not exposed in the public docs |

A good class exercise: run the same questions on Furhat (with the lab's settings) and on Ami, and compare how each handles interruptions, "mm-hmm" and group conversation.

---

## 8. The same task on both robots

| Task | Furhat Kotlin skill | Furhat Realtime API | Ami |
|---|---|---|---|
| Answer from documents | Your RAG code in a skill | Your RAG code in a client | Core agent **Knowledge** tab, or Pro agent data sources |
| Personality | Prompt in your code | Prompt in your code | **Main prompt** + **Voice prompt** |
| Call an API | HTTP call inside `call { }` | Any code in your client | Pro agent **API function call** tool, or an MCP server |
| Choose the LLM | Any | Any | Pro agent, or ElevenLabs |
| Gesture | `furhat.gesture(Gestures.Nod)` | `request.gesture.start` | Animator **sequence**; expressions are automatic in conversation |
| Speak a fixed line | `furhat.say("…")` | `request.speak.text` | A speech clip in a sequence (Animator, Polly TTS with lip sync), or trigger speech manually from Tritium UI |
| Start / stop | Run or stop the skill | Connect / disconnect | **Interaction** toggle (Active mode only) |
| Operator control | Wizard buttons (`onButton`) | — | **Telepresence**: live video, wheel and hotbar of sequences |
| Network | Skill runs on the robot or SDK | Inbound WebSocket on port 9000 | Robot connects out; no inbound ports documented |

---

## 9. Which route should I use?

```mermaid
flowchart TD
    Q1{"Is it conversation?"} -->|Yes| Q2{"Need your own model,<br/>data sources or API calls?"}
    Q2 -->|No| C["Core agent<br/>prompt + knowledge"]
    Q2 -->|Yes| Q3{"Prefer ElevenLabs voices<br/>and flow builder?"}
    Q3 -->|No| P["Pro agent<br/>Agent Builder tools"]
    Q3 -->|Yes| E["ElevenLabs agent<br/>+ Tritium MCP"]
    Q1 -->|No| Q4{"Movement or<br/>a scripted line?"}
    Q4 -->|Yes| S["Animator sequence"]
    Q4 -->|No| Q5{"Live operator?"}
    Q5 -->|Yes| T["Telepresence"]
    Q5 -->|No| Y["Python Scripts<br/>(needs developer docs)"]
```

A path for a class:

1. **Core agent** with the flower-shop prompt and `flower_shop.txt` as knowledge. Compare its answers with the furhat-rag labs.
2. **A sequence** in Animator: a greeting wave with a spoken line, played from Assets.
3. **Pro agent** with one read-only tool (for example "is the shop open now?").
4. **Turn-taking comparison** with Furhat (section 7).
5. **ElevenLabs + Tritium MCP**, if your organisation has an ElevenLabs account.

---

## 10. Security and cost

- **No inbound ports** are documented on Ami, so the attack surface is your **Tritium login**, your organisation's agents, and the **tool endpoints** agents call. See the [setup guide](../README.md) for the outbound firewall rules.
- The **Tritium MCP credential** and the **ElevenLabs API key** give control of the robot's abilities. Store them as secrets and limit which agents use them.
- **AI Tokens** pay for conversations through Tritium AI. Admins see usage under profile icon → Usage. Estimate before long sessions or class-wide use.
- Enable only the **Abilities** an agent needs.

## Open questions

- Is there a supported direct API to the robot, like Furhat's Realtime API? The developer docs (login only) may say.
- Which tools does the Tritium MCP expose, and can a Pro agent or your own MCP client use it, or only ElevenLabs?
- Can conversation transcripts be exported for analysis? Not in the public docs.

## Sources

Engineered Arts User Documentation, read Dec 12–13, 2026:

- [Agents Interface](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_agents)
- [ElevenLabs agents](https://docs.engineeredarts.co.uk/guide/reference/software/eleven_labs)
- [Interacting with your robot](https://docs.engineeredarts.co.uk/guide/getting_started/interact_with_your_robot)
- [Tritium AI](https://docs.engineeredarts.co.uk/guide/reference/software/tritium-ai), [Tritium OS](https://docs.engineeredarts.co.uk/guide/reference/software/tritium-os), [Configuring Personas](https://docs.engineeredarts.co.uk/guide/reference/software/configuring_personas)
- [Animator](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_animator), [Telepresence](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_telepresence)

Furhat details come from the [furhat-rag](https://github.com/iportilla/furhat-rag) guides and the Furhat SDK 2.9.3 skill library.
