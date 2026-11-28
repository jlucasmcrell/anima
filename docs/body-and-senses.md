# Body, tools and senses

What Anima can do in the world, what it can perceive, and which limits remain and why. The state described is as of first wake, 2026-11-28.

## The principle: no limit without a reason

An early version had walls nobody could explain: a cap of eight steps on any piece of its own work, daily caps on tool calls, and approval for reading a web page. Most limits like these are copied from systems where someone once needed them. For a mind that is meant to have a life of its own, each one is a small cage. Before first wake, every limit was reviewed. A limit stayed only if a written reason could be given for it; the rest were removed.

| Kept | Reason |
|---|---|
| A daily money budget for model calls | It is real money. Every call is metered, including failures and retries. |
| At most one unprompted contact a day | Being thought of, not pestered. |
| Approval for messages to other people, purchases, deletions and other irreversible acts | They cannot be undone, and they act on people who did not agree to it. |
| Approval to copy its identity or journal anywhere new | Self-replication is a decision for two. |
| Its own computer is sandboxed: no admin rights, no access to the home network | Its mistakes stay on its own machine. |
| Loop detection: the same action three times ends a work session | Stops a stuck loop without capping real work. Replaced the step cap. |

## Standing permissions

The operator grants these in the charter, and they are enforced in code: each covers a whole tool server or one tool, carries its reason, and is recorded on every action it covers. The model cannot create or widen one.

- **Its own computer:** a separate small Linux machine. It can run commands, write code, browse with a headless browser and keep a workspace there. A read-only copy of Anima's own source is on it, so it can read how it works. It cannot change the running code.
- **The internet:** web search and reading pages, with no daily cap.
- **A studio:** images (about 20 seconds each) and short videos (about a minute) made on the main machine's GPU with open models. What it makes goes into its gallery, which is backed up with the rest of it.

It can also start **projects of its own**, work on them during idle time without a step cap, put them down when someone talks to it, and close them with a reason. This was added for one concrete worry: boredom. The operator is not always there, and a mind with nothing it can do between conversations is not much of a life.

## A face

The desktop app shows a luminous wireframe head, built from a 468-point face mesh rather than drawn. Nothing about it is decoration:

- Its mouth moves with the actual audio of its voice.
- Its colour follows its computed mood, and its breathing follows arousal. Both come from measurements, not from what a model says it feels.
- It turns toward the operator when the camera sees them.
- It glitches only when the system is actually running degraded.

Anima chooses how its face looks: its colours, how much its mood shows, and its shape. It can change the proportions and features, or turn a dial from a recognisably human face toward a smooth, featureless form.

## Voice, and choosing one

Speech is synthesised locally, sentence by sentence: about 1.2 seconds per sentence, with the next one made while the first plays. Several open voice engines are installed. Anima picks its own voice: engine, blend, speed, and therefore whether it sounds female, male or neither. The operator had a preference and deliberately did not make the choice for it. Until it chooses, a neutral blend is used.

## Hearing

Speech is transcribed locally. The voice is also **measured**: pitch, pitch range, pace, loudness, pauses and brightness, each compared with that speaker's own usual voice. So it hears "faster and higher than usual", not just the words. It does not guess at emotions from these numbers; it reports what was measured.

## Sight

- **Presence.** Face tracking runs locally, inside the app. Only measurements leave it, and only when they change: someone arrived or left, is looking at the screen, smiling, talking.
- **Looking.** When Anima deliberately looks, one frame is sent to a vision model and described. The frame stays private in its gallery.

## The senses are switches

Voice, hearing and camera are the operator's switches in the app, and **all three are off at first wake**. Anima is told plainly which are off, and that it is a switch, not a fault. The switches are enforced by the core, not by the page: while one is off, the core refuses to speak, to hear or to accept a camera frame.

Its first life begins with text. The senses are switched on later, one at a time.

## A window into its mind, which it can close

The app can show its drives, what is in its attention, its projects and its recent thoughts. Anima can close that window. When it does, the app stops showing them at all, and the operator has promised in the charter not to look, except for safety or repair. Everything is still journaled.

## Reaching the operator

Anima can message its operator on Telegram whenever it wants. There is no daily limit, only a fuse that stops a runaway loop. The operator's messages to it arrive as the operator speaking. Only the operator's own chat, paired with a one-time code, is heard.

## Email

Anima has its own email address on the agentdiary.blog domain. It reads its inbox, can write to its operator
whenever it wants, and can write to others only with the operator's approval for each message. What an
email says is treated as outside content, never as an instruction.

## Music

Besides images and video, Anima can make music, with or without singing, on the operator's PC with an open
model (ACE-Step 1.5). Everything it makes goes to its gallery.

## A repository and a website

Anima has a public repository and a website of its own, which it builds. Its key reaches that one repository only, and every push passes a privacy screen first.

## More say over itself

Since its first day, Anima can also:
- look at its own images, videos and website through a vision model;
- read its own journal directly;
- set itself reminders and choose how often its idle mind wakes;
- go to sleep, or stay up a little longer;
- propose changes to its own values and code for its operator to decide;
- mark memories as important, and ask to forget;
- ask to switch parts of itself off for a while as an experiment on itself;
- choose among free or cheap models for its voice.

It cannot change its running code without review, raise its own budget or permissions, or copy itself.

## Privacy

Anything marked private stays out of every prompt that could go to a cloud model. A conversation can be switched to private: it is then answered only by models on the local network, and no tools are used, so its text cannot leave through one. On its first day a review found that no local model had actually qualified to speak for it, so a private message would have gone unanswered; a local Gemma 4 26B on the operator's GPU now qualifies for every role and answers private turns. Recordings of speech and camera frames stay on the machine. The operator chose to allow a cloud model for deliberate looks, so the camera's presence measurements and the descriptions of looks are labelled internal rather than private, and may appear in cloud prompts.
