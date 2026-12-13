# Slides: Building for Ami

- [building-for-ami.pdf](building-for-ami.pdf): the deck as a PDF, 16 slides at 1920×1080.
- [slides.html](slides.html): the same slides as one web page. Download it and open it in a browser (it loads its fonts from Google Fonts).

For people who know Furhat: Part 1 (slides 3–6) covers operating Ami and its network; Part 2 (slides 7–15) covers building agents, tools and the Tritium MCP. The details and sources are in the guides: [README](../README.md) (network setup), [Ami 101](../docs/ami-101.md), [Intro to building for Ami](../docs/intro-programming-ami.md) and [Ami vs the Furhat Realtime API](../docs/ami-vs-furhat-realtime-api.md). A companion Furhat deck is in [furhat-rag](https://github.com/iportilla/furhat-rag/tree/main/slides).

## Speaker notes

### 1. Building for Ami

Welcome. This deck is for people who already know Furhat and now have an Ami, Engineered Arts' Desktop Gen 3 robot. Part 1 covers operating it: the Tritium platform, the network and a first conversation. Part 2 covers building for it: agents, tools and the Tritium MCP. Everything comes from the public Engineered Arts documentation; the guides in the repo have the details and sources.

### 2. Three things you’ll be able to do

Three goals. Operating: the daily routine in Tritium UI. Building: agents, which replace Furhat skills for conversation, plus tools for your own code and Animator for movement. Connecting: the network model, which is very different from Furhat's. Each goal has a guide in the repo; point students to them as the reference after class.

### 3. Furhat to Ami: the term map

Most Furhat ideas have an Ami equivalent, but the split is different. The biggest shift: a Furhat skill is a program you write, while an Ami agent is something you configure and publish. Also note there's no equivalent of the virtual Furhat for practising conversations without the robot: you need Ami itself, online.

### 4. Tritium: three parts

Ami runs on Tritium, which has three parts. Tritium UI is a cloud web app, not a page served by the robot; use Chrome. Tritium AI is the bundled cloud service that does speech, the LLM, voice and facial expressions, and it costs AI Tokens. Tritium OS runs on the robot as independent programs called nodes. Because the AI is in the cloud, Ami needs a good internet connection to hold a conversation.

### 5. Outbound only: no port forwards

The network model is the big practical difference. Ami starts every connection itself: TCP 443 to Tritium for daily use, STUN and TURN for the WebRTC link to the operator's browser, and TCP 2022 for support. Nothing needs to be forwarded inward. It only takes DHCP, so ask Engineered Arts for the MAC address to reserve an IP. Bandwidth matters because speech and AI run in the cloud. Compare this with the Furhat port audit: six ports reachable from the network.

### 6. Your first conversation

The docs' checklist: robot online, connected in Tritium UI, Active mode, agent assigned, Interaction toggle on. Most 'it won't talk' problems are one of those. Don't confuse three things: the operating mode on the System tab, the Interaction toggle in the top bar, and the chat mode set on the agent's Abilities tab. One chat mode is also called Interaction. The head LED tells you which state the robot is in.

### 7. Your code becomes a tool

This is the one idea to take from Part 2. With Furhat, a skill or a Realtime API client owns the loop: hear, decide, speak. With Ami, Tritium AI owns the loop. You shape it with a prompt and knowledge, and your own code only runs when the LLM decides to call one of your tools.

### 8. Four ways to build for Ami

Four routes. A Core agent is the no-code start, like Creator. A Pro agent is built in Engineered Arts' Agent Builder and lets you choose the model, connect data sources and add tools. An ElevenLabs agent uses ElevenLabs' flow builder and voices, with the Tritium MCP exposing the robot's abilities. Python Scripts run on the robot, but their API is in the developer docs, which need a login, and Engineered Arts recommends agents for most users.

### 9. Who runs the conversation

Side by side. On Furhat, your program receives the recognised text, does retrieval and calls an LLM, then tells the robot what to say. On Ami, Tritium AI hears, thinks and speaks. If the LLM decides it needs your data, it calls your tool, gets a short answer back, and speaks it with lip sync and expressions. So designing for Ami means writing a good prompt and good tools rather than a dialog flow.

### 10. Core agent: the flower shop, no code

The whole furhat-rag RAG lab, as a Core agent with no code. Headings like Personality, Goals and Boundaries are what the docs suggest for organising prompts. Upload the same flower_shop.txt as knowledge, so students can compare answers with the Furhat version. Leave Include default robot prompt on, and enable only the abilities the agent needs. Keep the voice and tone in the Voice prompt, separate from what the agent says.

### 11. Pro agent: turn an API call into a tool

Where a Furhat skill would call an API after hearing the user, a Pro agent gets a tool. The LLM decides when to call it based on its name and description, so write those carefully. The fields on the slide show what to fill in; they're not a documented file format. Keep tools read-only or narrowly scoped, because the LLM can call them at any time, including by mistake. And remember the two Agent Builder settings, or the agent won't appear in Tritium UI.

### 12. ElevenLabs + the Tritium MCP

For ElevenLabs agents, the Tritium MCP server exposes the robot's abilities as tools. Setup has a one-time workspace part for admins, an auth connection and a custom MCP server whose robot-id header comes from the dynamic variable secret__tritium_robot_id, and a per-agent part. The vad_score client event lets the robot play a thinking animation, and turning off End conversation avoids unintended hang-ups. Treat the MCP credential and ElevenLabs key as secrets.

### 13. Turn-taking: built in, not tuned

Compare with the Furhat turn-taking lab, where students tune streaming, fillers, barge-in and the end-of-speech timeout themselves. On Ami, Tritium AI handles turn-taking. It already does what the lab's discussion asks for: it stops for relevant interruptions but not for short acknowledgements. There are fewer knobs, mostly on the ElevenLabs side and in the Conference chat mode.

### 14. A path for the class

A suggested sequence for a class. Start with the no-code Core agent and the same flower-shop content used in the Furhat labs, so the comparison is fair. Then movement with Animator, then a Pro agent with one safe tool. The turn-taking comparison works best with the Furhat turn-taking lab run first. ElevenLabs and the MCP are optional and need an ElevenLabs account.

### 15. Security and cost

With no inbound ports, Ami's attack surface moves to accounts and integrations: Tritium logins, the agents in your organisation, the credentials that let agents control the robot, and whatever endpoints your tools call. And every conversation spends AI Tokens; admins can see usage under the profile icon, Usage. Estimate before a whole class talks to the robot.

### 16. Configure. Connect. Converse.

Recap: Ami is operated from the cloud, connects outward only, and runs its own conversation loop. Your job is to configure agents, give them knowledge and safe tools, and add movement with Animator. The open question for developers is the login-only developer documentation, which may describe a lower-level API; ask Engineered Arts for access. All guides are in the repo.

