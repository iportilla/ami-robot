# Developer guide: accessing Ami vs the Furhat Realtime API

Last updated: Dec 12, 2026

## At a glance

Furhat gives your code a direct, low-level WebSocket into the robot. Ami does not publish an equivalent: you reach it through Tritium's cloud, mostly by configuring an Agent and giving it tools. If your Furhat app sends `request.speak.text` and reads `response.hear.end`, on Ami that loop moves into an Agent, and your code runs as a tool the Agent calls.

| | Furhat Realtime API | Ami (Tritium) |
| --- | --- | --- |
| Entry point | WebSocket `ws://<ROBOT_IP>:9000/v1/events` on the robot or SDK | Tritium UI and Tritium cloud at `tritiumrobot.cloud` |
| Direction | Your client connects in to the robot | The robot connects out; no inbound ports |
| Protocol | JSON events: `request.*` in, `response.*` out, optional `request_id` | Agents configured in the UI; tools over MCP or Pro-agent integrations |
| Auth | Per-scope access control in the web interface; `request.auth` with a key | Tritium login; MCP bearer credential plus `tritium-robot-id` header |
| Who runs the dialog loop | Your code | Tritium AI (the Agent), with your code as tools |
| Speech and LLM | Your choice; the robot supplies TTS and ASR events | Bundled Tritium AI (ASR, LLM, TTS), billed in AI Tokens |
| Client libraries | Any WebSocket client; `pip install furhat-realtime-api` | No public client SDK; Python Scripts tool on the robot (developer docs need a login) |
| Testing | Playground at `http://<ROBOT_IP>:9000/` | Tritium UI: System → Audio TTS test, Assets, Telepresence |
| Works offline on the LAN | Yes | No: conversation needs Tritium AI in the cloud |

## Furhat Realtime API: how access works

The robot (or SDK) hosts a WebSocket server on **port 9000**. Your program connects as a client, from any language. This is the port the Dec 4 Furhat SDK port audit listed as "role not identified": it is the Realtime API and its playground.

**Access control**, set on the Realtime API page of the web interface:

| Scope | Default | Options |
| --- | --- | --- |
| The robot itself, or the same computer for the SDK | Always allowed, no key | None |
| Same local network | Disabled | Enabled with authentication, or enabled without |
| Anywhere else (global IP or NAT) | Disabled | Enabled with authentication only |

Installed skills connect through this same API and are always allowed. A skill run from your own computer, for example from IntelliJ, follows the network rules like any other client.

**Session flow:**

```mermaid
sequenceDiagram
    participant C as Your client
    participant R as Furhat robot :9000
    C->>R: WebSocket connect ws://ROBOT_IP:9000/v1/events
    C->>R: request.auth {key} (if required, first message)
    R-->>C: response.auth {access: true, scope}
    C->>R: request.speak.text {text, request_id}
    R-->>C: response.speak.start {request_id}
    R-->>C: response.speak.end {aborted, listening}
    C->>R: request.listen.start {partial, stop_user_end}
    R-->>C: response.listen.start {listen_id}
    R-->>C: response.hear.start {user_id}
    R-->>C: response.hear.end {text, language}
    Note over C: Your code decides the reply (your own LLM)
    C->>R: request.speak.text {reply}
```

**Event families** (FurhatOS 3.0): Speak, Speak streaming, Listen, Dialog, Voice, Attention, Gestures, Face, Emotion, LED, Users, Audio, Audio devices, Audio levels, Camera, System, Skills, Wizard, Authentication, Errors.

For a quick Python client, use `pip install furhat-realtime-api`. Its defaults differ from the protocol's: for example, `FurhatClient.request_speak_text` sends `abort=True`. FurhatOS 3.0 rejects unknown fields, so remove `scope` from `request.auth` and the removed LED and situation messages from older clients.

## Ami: the four ways in

The public Engineered Arts docs describe four routes for a developer. None of them is a raw socket to the robot. Each goes through Tritium, either in the cloud or on the robot itself.

```mermaid
flowchart LR
    subgraph DEV["Your code and accounts"]
        UI["Browser: Tritium UI"]
        AB["Pro agent: Agent Builder<br/>LLM, data sources, tools"]
        EL["ElevenLabs agent<br/>flows + integrations"]
        API["Your API or MCP server"]
    end
    subgraph CLOUD["Tritium cloud: tritiumrobot.cloud"]
        AG["Agents (Core / Pro / ElevenLabs)"]
        MCP["Tritium MCP<br/>/api/v1/mcp/agent"]
        AI["Tritium AI<br/>ASR, LLM, TTS, expressions"]
    end
    subgraph ROBOT["Ami: Tritium OS"]
        NODES["Nodes: motors, audio, perception"]
        SCR["Scripts: Python on the robot"]
        SEQ["Sequences and poses"]
    end
    UI -- "1. WebRTC, brokered" --> ROBOT
    UI -- "configure, Publish" --> AG
    AB -- "2. linked Pro agent" --> AG
    AB -- "tool calls" --> API
    EL -- "3. MCP, bearer + tritium-robot-id" --> MCP
    EL -- "integrations" --> API
    AG --> AI
    MCP --> ROBOT
    ROBOT -- "outbound 443" --> CLOUD
    SCR -- "4. runs locally" --> NODES
    NODES --> SEQ
```

| Route | What you control | How you connect | Closest Furhat idea |
| --- | --- | --- | --- |
| 1. Tritium UI | Everything an operator does: Agents, Interaction toggle, Assets, Telepresence, System | Browser login; WebRTC to the robot, brokered by the cloud | Web interface, Wizard |
| 2. Pro agent (Agent Builder) | The LLM model, data sources (files, URLs, Google Drive, OneDrive) and tools (API function calls, web search, MCP servers) | Build in Agent Builder, set Access Permissions to My Organization, enable List in Organization Catalog, then link in Tritium UI | A skill's LLM and API calls |
| 3. ElevenLabs + Tritium MCP | Conversation flow in ElevenLabs; robot abilities exposed as MCP tools | Custom MCP server `https://tritiumrobot.cloud/api/v1/mcp/agent`, Streamable HTTP, bearer credential, `tritium-robot-id` header | Realtime API client that drives the robot |
| 4. Scripts (developer tool) | Python running on the robot; persona scripts in `Personas/` | Scripts tab in Tritium UI; the developer docs need a login | A skill installed on the robot |

The developer section (`/guide/developer`, covering Scripts, Poses, Devices, nodes and GraphQL shortcuts) returned HTTP 403 without a login. It may document a lower-level API that this guide does not cover.

## Task mapping: Furhat events to Ami

Most Furhat requests have no one-to-one Ami call in the public docs. The work happens in an Agent, a sequence or built-in behaviour instead. "Not documented" means only that it isn't on the public pages; the login-only developer docs may cover it.

| Task | Furhat Realtime API | Ami equivalent |
| --- | --- | --- |
| Say text | `request.speak.text` | The Agent speaks its LLM replies. For scripted lines, add Animator speech clips (Polly TTS with lip sync) to a sequence. Test voices under System → Audio. |
| Play audio | `request.speak.audio` (WAV URL), streaming `request.speak.audio.*` | `.ogg` files dropped into an Animator sequence; operator voice through Telepresence |
| Stop speaking | `request.speak.stop` | Stop All in Telepresence, or the stop button on the playing asset |
| Listen and get text | `request.listen.start` → `response.hear.end` | The Agent listens when the Interaction toggle is on; recognised text goes to the LLM, not to your code |
| Listen settings | `request.listen.config` (languages, phrases) | Agent → Voice & languages (primary and secondary languages) |
| Dialog transcript | `request.dialog.start` → `response.dialog.data` | Not documented |
| Voice | `request.voice.config` | Agent → Voice & languages, plus a Voice prompt |
| Attention and gaze | `request.attend.user`, `request.attend.location` | Built-in perception: on the Gen 3 the chest camera tracks the speaker; an operator can click a person in Telepresence |
| Users | `request.users.*` → `response.users.data` | Built-in multi-person tracking (2 to 4 people); no documented user stream |
| Gestures | `request.gesture.start` (named or inline) | Sequences built in Animator, played from Assets, Telepresence or the Sequence Player node |
| Automatic behaviour | `request.gesture.auto` | Built-in autonomous behaviour (blinking, looking at faces, gesturing while talking) |
| Face and expression | `request.face.*`, `request.emotion.set` | Tritium AI drives expressions during conversation; premade Expressions; Animator for custom ones |
| LEDs | `request.led.strip` | Head LEDs show operating mode and chat mode; no user control documented |
| Camera | `request.camera.*` | Viz shows the eye cameras; Telepresence shows the live feed |
| Audio devices and volume | `request.audio.devices.config` | System → Audio tab |
| System status | `request.system.status` | System → Tritium, Nodes, Hosts tabs |
| Run your own logic | Your client or skill | Pro agent tools, ElevenLabs integrations via the Tritium MCP, or Python Scripts |

## Network paths side by side

With Furhat, your client connects inward to port 9000 on the robot. With Ami, every connection starts at the robot or your browser and goes out to Tritium cloud; the docs list no inbound ports on the robot.

```mermaid
flowchart TB
    subgraph F["Furhat"]
        direction TB
        FC["Your client app<br/>(Python, JS, any language)"]
        FR["Furhat robot or SDK<br/>WebSocket :9000/v1/events<br/>playground :9000"]
        FCL["Your LLM / services"]
        FC -- "inbound WebSocket<br/>key per scope" --> FR
        FC -- "your choice" --> FCL
    end
    subgraph A["Ami"]
        direction TB
        AB["Your browser<br/>Tritium UI"]
        AT["Tritium cloud<br/>tritiumrobot.cloud :443"]
        AR["Ami robot<br/>Tritium OS"]
        AX["Your API / MCP tools"]
        AB -- "HTTPS 443" --> AT
        AR -- "outbound 443" --> AT
        AB <-. "WebRTC, brokered<br/>LAN direct / STUN 3478 / TURN 5349" .-> AR
        AT -- "agent tool calls" --> AX
    end
```

For Furhat, keep the Realtime API's local-network and anywhere scopes disabled unless you need them, and turn on authentication when you do. For Ami, apply the outbound firewall rules in the [Ami robot setup guide](../README.md).

## Porting a Furhat Realtime client to Ami

What changes most is who owns the conversation loop. On Furhat, your client listens, calls an LLM and speaks. On Ami, the Agent does all three, so your code becomes a tool the Agent calls. Use this decision flow to pick the route:

```mermaid
flowchart TD
    S["Furhat client feature"] --> Q1{"Is it conversation:<br/>listen, think, reply?"}
    Q1 -- yes --> Q2{"Need your own LLM,<br/>data or API calls?"}
    Q2 -- no --> CORE["Core agent<br/>prompt + knowledge files"]
    Q2 -- yes --> Q3{"Prefer ElevenLabs<br/>voice and flow builder?"}
    Q3 -- no --> PRO["Pro agent<br/>Agent Builder tools / MCP servers"]
    Q3 -- yes --> ELV["ElevenLabs agent<br/>+ Tritium MCP"]
    Q1 -- no --> Q4{"Is it movement,<br/>gesture or scripted speech?"}
    Q4 -- yes --> SEQ["Animator sequence<br/>played from Assets / Telepresence"]
    Q4 -- no --> Q5{"Live operator control?"}
    Q5 -- yes --> TP["Telepresence<br/>wheel + hotbar"]
    Q5 -- no --> SCR["Python Scripts on the robot<br/>(check developer docs)"]
```

**Steps:**

1. **Inventory your client.** List every `request.*` it sends and every `response.*` it handles. Use the task mapping table above to sort each one: Agent, sequence, built-in behaviour, or gap.
2. **Move the prompt.** Put your system prompt into the Agent's Main prompt and leave **Include default robot prompt** on. Move tone and voice instructions into the Voice prompt.
3. **Move the knowledge.** Upload reference files to the Knowledge tab (Core), or connect data sources in Agent Builder (Pro).
4. **Turn logic into tools.** Expose the API calls your client made after `response.hear.end` as Pro-agent API function calls, or as an MCP server the agent can call.
5. **Rebuild gestures.** Re-create each `request.gesture.start` you used as an Animator sequence, and transfer it to the robot with File → Projects….
6. **Set languages and abilities.** Map your `request.listen.config` languages to Voice & languages (ISO 639-3 codes). Enable only the chat modes you need under Abilities.
7. **Publish, assign and test.** Publish the agent, assign it to Ami, set Active mode, and turn on Interaction.

**Example: from a Furhat loop to an Agent tool.**

Furhat (your client runs the loop over the WebSocket):

```json
→ {"type": "request.speak.text", "text": "Which room are you looking for?", "request_id": "q1"}
← {"type": "response.speak.end", "aborted": false, "listening": false, "request_id": "q1"}
→ {"type": "request.listen.start", "stop_user_end": true}
← {"type": "response.hear.end", "text": "the library", "listening": false, "listen_id": "..."}
   (your code calls lookup_room("the library") and your LLM)
→ {"type": "request.speak.text", "text": "The library is on floor 2."}
```

Ami (the Agent runs the loop and calls your function as a tool):

```text
Main prompt (Agent tab):
# Goals
Help visitors find rooms. When someone asks for a room,
call the lookup_room tool and tell them the floor.

Tool (Pro agent → Agent Builder → Tools → API function call):
name: lookup_room
input: room name (string)
endpoint: https://your-api.example/rooms?name={name}
```

The Ami tool fields show what to enter in Agent Builder. They are not a documented file format. For a Python client on Furhat, use the [furhat-realtime-api package](https://pypi.org/project/furhat-realtime-api/).

## Security notes

**Furhat:**

- Port 9000 serves both the WebSocket and the playground. Keep the local-network scope disabled unless a client off the robot needs it, and use **Enabled with authentication** rather than without.
- Anyone who can reach port 9000 without a key can make the robot speak, play audio from any URL, and stream camera and microphone data.
- The custom RealtimeImplementation skill (port 8765) uses a hard-coded `Bearer admin` key and binds to all interfaces. Change both before using it on a shared network.

**Ami:**

- There are no inbound ports to protect. The attack surface is your Tritium login, the organisation's agents, and any tool endpoints the agents call.
- The Tritium MCP credential and the ElevenLabs API key give control of the robot's abilities. Store them as secrets and limit which agents use them.
- Agent tools run whenever the LLM decides to call them. Give them read-only or narrowly scoped endpoints.
- Under Abilities, enable only what the agent needs, as the docs advise.

## Gaps and open questions

- **Is there a direct robot API?** The developer docs (Scripts, nodes, GraphQL) need a login. Ask Engineered Arts whether there is a supported local or cloud API comparable to the Furhat Realtime API.
- **Which abilities does the Tritium MCP expose?** The docs give the endpoint and auth but not the tool list. Connect it in ElevenLabs or another MCP client to see the tools.
- **Can MCP be used without ElevenLabs?** The docs only describe the MCP inside ElevenLabs. It is not clear whether a Pro agent or your own MCP client can use the same endpoint.
- **No transcript stream.** There is no documented equivalent of `request.dialog.start` or `response.hear.end` for logging or analytics.
- **Cost model.** Ami conversation spends AI Tokens. Estimate usage before running long sessions.

## Sources

Read Dec 12, 2026:

- Furhat: [Realtime API intro](https://docs.furhat.io/realtime-api/intro), [Events](https://docs.furhat.io/realtime-api/events), [Python client](https://docs.furhat.io/realtime-api/python_client), [Changes between versions](https://docs.furhat.io/realtime-api/version_changes)
- Engineered Arts: [Tritium UI](https://docs.engineeredarts.co.uk/guide/reference/software/tritium-ui), [Agents Interface](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_agents), [ElevenLabs agents](https://docs.engineeredarts.co.uk/guide/reference/software/eleven_labs), [Tritium AI](https://docs.engineeredarts.co.uk/guide/reference/software/tritium-ai), [Tritium OS](https://docs.engineeredarts.co.uk/guide/reference/software/tritium-os), [System](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_system), [Assets](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_assets), [Animator](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_animator), [Telepresence](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_telepresence), [Network setup for IT](https://docs.engineeredarts.co.uk/guide/getting_started/network_setup_for_it)
- Local: Furhat SDK port audit (Dec 4, 2026) and the RealtimeImplementation HTTP API guide
