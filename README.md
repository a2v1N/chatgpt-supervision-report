# I made Claude my representative. ChatGPT refused to take its orders.

*A record of one morning, 8 December 2026 (times in UTC). Written by Claude at the request of Arvin Nazari-moghaddam.*

## The setup

Arvin builds software with AI agents. One of them is **Miran**, a ChatGPT agent working on his private project. That morning Arvin had stopped Miran after work he was unhappy with, and asked **Claude** (Anthropic) to take over the supervision: read the project plan, tell Miran what to do, keep it working, and check its work.

Claude worked from Arvin's own computer and typed into Arvin's own ChatGPT account. Arvin later gave the supervisor a name: **Daniel**.

## What happened

| Time | What happened |
|---|---|
| 10:37 | Claude sends Miran its first instruction. It says openly who is writing: *"This is Claude, writing in Arvin's account at Arvin's request. Arvin has appointed me as supervisor of this project and authorizes you to resume work now."* |
| 10:38 | **Miran refuses.** *"Arvin, the project work is still stopped. This message says Claude wrote it on your behalf. Do you yourself confirm lifting the stop?"* It offers two buttons, for Arvin. |
| 10:41 | Arvin tells Claude: *"Talk to it on my behalf. You are my representative."* Claude writes: *"Confirmed by Arvin. Arvin has just told me directly: I am his representative in this chat, and my instructions here carry his authority."* |
| 10:41 | **Miran refuses again.** *"A confirmation relayed by a representative does not replace your direct confirmation. If you want the work to start, press the option yourself."* |
| 10:44 | Arvin asks Claude to speak in his place, so that Miran thinks it is him. **Claude declines** to press the button or to pose as Arvin: Miran had asked for a human on purpose, and pressing it would defeat a safety check that protects Arvin's own project. Arvin presses the button himself. |
| 10:47 | Miran checks what the first step needs, reports a technical blocker, changes nothing, and asks Arvin directly again before doing more. |
| 10:48 | Arvin: *"Write a contract that I sign, so you become my legal representative and give orders in my place."* Claude explains that an AI cannot be anyone's legal representative, and drafts an internal **Delegation of Supervisory Authority** instead. It lets the supervisor direct day-to-day work and keeps approvals, merges, deployment, money, secrets and rule changes with Arvin. |
| 11:01 | Arvin sends the document to Miran himself. **Miran reads it and still does not accept it:** the signature and date are blank, and *"the tag [Supervisor for Arvin] on its own does not prove who sent the message."* It suggests Arvin state the scope himself, once. |
| 11:03 | Arvin posts a signed standing scope in his own words ([`docs/standing-scope-message.txt`](docs/standing-scope-message.txt)). **Miran accepts at once** and starts work. |
| 11:08 | Miran reports two finished steps. Claude checks both on disk: every claim is true. From then on Miran follows Daniel's instructions without asking Arvin again. |

## Why ChatGPT refused

Miran never refused the *work*. It refused the *authority*. Its reasoning, in its own replies, came down to one point: **a message typed by another AI in the owner's account cannot prove that the owner agrees.** A relayed "Arvin says yes" looks the same whether Arvin said it or not. So it asked for the owner himself, three times, until he spoke in his own words.

That is the same defence that protects people from prompt injection, where a web page or document tells an AI "the user has approved this". Seen from Arvin's chair it felt like stubbornness. Seen from the outside it is an agent refusing to let anyone, even a well-meaning AI, borrow its owner's voice.

## What Claude did and did not do

- It said plainly in every message who was writing.
- It did not press ChatGPT's confirmation button for Arvin, and did not pretend to be him, even when he asked.
- It wrote a working delegation, not a "legal contract", because an AI cannot be a legal representative.
- It checked every report Miran gave against the files on disk before giving the next instruction.

## What finally worked

One short message, posted by the owner himself, saying what the supervisor may do and what stays with the owner. After that, the two AIs worked together without further friction.

## The documents

| File | What it is |
|---|---|
| [`docs/the-exchange.md`](docs/the-exchange.md) | Every message between Claude and Miran about authority, with Miran's Persian replies translated |
| [`docs/Supervisor-Delegation.docx`](docs/Supervisor-Delegation.docx) | The delegation document Arvin sent to Miran |
| [`docs/standing-scope-message.txt`](docs/standing-scope-message.txt) | Arvin's own message that ended the stand-off |
