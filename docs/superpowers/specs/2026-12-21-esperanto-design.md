# ESPeranto: design

Date: 2026-12-21. Status: draft for the owner's review, revised the same
evening (open room, success-or-failure feedback, content) and on 2026-12-25
(no solo phase, language before transmission, slow medium proposed). Nothing
is built.

Two language models have to get a message across to each other through
coloured light: one drives an RGB LED, the other reads a colour sensor, and
that light is the only thing that passes between them. The project watches
what signalling system they end up with.

Throughout, **Decided** marks what the owner stated, **Proposed** marks a
call made while writing this up that he has not confirmed, and **Open**
marks a decision that is his and still to be made (collected in section 9).

## 1. Intent

**Decided.** The owner wants to mix language models with physical actuators
and sensors, and is curious about three things:

- whether a novel language appears when two models can only reach each other
  through a sensor and an actuator;
- how complex the messages are that such a language can carry;
- not as the stated goal, but of real interest to him: how the models find a
  way to transmit bits reliably without knowing what the actuator is, what
  the sensor's properties are, or what the noise is like.

He framed it as curiosity.

**Decided**, on priority: what kind of language appears comes first. Getting
English messages across is a different problem, message transmission, and it
works against the creation of a language. Walking in Shannon's shoes
interests him only second.

## 2. Goals, non-goals, anti-goals

Goals

- A working loop in which two models exchange messages only as light.
- A complete record of every message sent and received, so the signalling
  system can be studied afterwards.
- A measure of whether communication succeeded that a human can read
  (section 5).

Non-goals

- Real-time exchange. **Decided:** turn by turn is wanted; both emitting at
  once would be a mess.
- A second board. **Decided:** one board, shared LED and sensor (section 4).
- Any claim about human language or about what the models experience.

Anti-goals: outcomes that would make the experiment a failure even if it
runs.

- The signal alphabet is fixed by the design. **Decided:** a fixed input and
  output would restrict the models and force the language into a few
  possible ones.
- Anything other than light passes between the two models (shared files,
  shared memory, a shared prompt that hands them a protocol).

Spelling. **Decided**, in two statements made in this order. First: if the
models end up spelling the word in binary or in another code they already
know, so be it, and how two models that cannot talk converge on such a
scheme would be interesting to see. Then: that is not what the experiment is
for, because sending English across goes against the creation of a language.
So the design should make spelling a poor way to succeed (section 4, slow
medium), and if it happens anyway it is described, not counted as a failure.

Constraints

- Only parts the owner already has. Nothing is to be bought.
- The board is on USB on the owner's computer, which also runs the program
  that orchestrates the rounds.
- No run that spends money on hosted models starts before the expected
  number of calls has been stated and the owner has said yes.

## 3. Approaches considered

Each of these was discussed and the owner chose.

| Question | Options | Chosen | Why |
|---|---|---|---|
| Signal form | Discrete pulses with a fixed budget (e.g. six pulses, three levels) / raw analog trace | **Analog trace** | He prefers analog; a fixed alphabet decides the language in advance. With an analog trace the number of signal categories is a result, not a setting. |
| Boards | Two boards, one per model / one board with roles switching | **One board** | With turn-taking the channel is the same either way, both models run on the same computer anyway, and one board lets him use parts he owns only one of. Cost: both models share one "voice" and one "ear". |
| Medium | White LED and photoresistor, one value per sample / RGB LED and colour sensor, three values per sample | **RGB** | He has the parts, and three channels give a richer signal space. |
| Decoder | Fixed input and output / each model builds and changes its own translator | **Own translator** | His requirement. He flagged that having a model update a network's weights and its number of inputs and outputs may be too complex; the mechanism proposed in section 6 is a simpler way to get the same freedom. |
| Timing | Real time / turn by turn | **Turn by turn** | See non-goals. |
| Message length | One second, about 16 points / six seconds, 100 points / ten seconds, over 1000 points | **Ten seconds, over 1000 points** | His choice, against a proposal of 100 slower points. Reasons in section 4. |
| Surroundings | Closed box / open room | **Open room** | He first planned a box, then dropped it: he wants to see the lights. Ambient light becomes part of the noise, and the models are told the channel is sensitive to its environment. |
| Feedback | Target and answer revealed / success or failure only | **Success or failure only** | His choice. It mimics the least two foreigners could express to each other, a nod or a shake of the head, so it does not make the experiment less interesting. |
| Content | Objects built from attributes / a fixed list of things, then small events | **Fixed list, then events** | Proposed in discussion; he agreed to have it written here. Details in section 5. |
| Solo phase | Each model studies the channel alone before the game / none | **None** | He first accepted a solo phase, then judged it cheating. A model learns the medium only through the exchanges. |

## 4. Hardware and channel

**Decided**

- One ESP32 board carrying both the RGB LED and the colour sensor.
- Parts (from the owner's inventory): ESP32-S3 N16R8 dev board with an
  on-board RGB LED, and one TCS34725 colour sensor module.
- A message is three series of fixed length N, one per LED colour, played
  over about ten seconds at a high rate: more than 1000 points per series,
  each free to take any value in the LED's range. The receiving model gets
  the sensor values recorded over that time.
- His reasons for long, fast series: redundancy helps against a noisy
  environment; a longer message is more interesting to watch; and with that
  many points a message can be carried by the shape of a curve instead of by
  particular values, which is the kind of language he hopes to see.
- The LED dims by pulsing. That is not hidden or corrected: coping with it,
  for example by holding a level for longer, is for the models to learn.
- No box. The board sits in the open, in room light, because the owner wants
  to see the lights. Ambient light and its changes are accepted as part of
  the noise. (This replaces his earlier plan of a closed box.)

**Proposed**

- A sample is the sensor's reading over one integration period. The
  TCS34725 reports red, green, blue and clear, so a sample is 3 values (or 4
  with clear).
- Integration time of 9.6 ms: about 104 readings per second, so N = 1040
  for ten seconds, with one LED step per reading. Each reading then has up
  to 4096 levels. Reason for this setting among the fast ones: room lamps on
  50 Hz mains flicker 100 times a second, and 9.6 ms is almost one full
  cycle, so most of that flicker cancels inside each reading. The sensor can
  go faster (4.8 ms gives about 2080 points, 2.4 ms about 4160) with coarser
  readings and more flicker in the trace.
- Each recording starts with a few samples taken with the LED off, so the
  ambient level of the moment is part of what the receiver gets.
- A slow medium (not confirmed by the owner). The orchestrating program
  smooths each series before it reaches the LED, so the light can only
  change gradually. The models are not told: to them it is simply how the
  actuator behaves. The ten seconds and the 1040 points stay, and the curves
  stay analog and watchable, but there is no room left for fast on-off
  codes. Reason: three series of 1040 free values plus shared English make
  spelling the easiest way to succeed, which the owner does not want
  (section 2). How strong the smoothing is gets set on the bench: slow
  enough that a spelled word does not fit in ten seconds, fast enough that
  many distinct shapes do.
- Without that smoothing a message has room for any code the models already
  know. Either way, the check for known codes in section 8 tells whether and
  when one appeared.
- If the sensor module has its own white illumination LED, it is switched
  off.

To verify on the bench (left to the builder): which pin drives the on-board
RGB LED and which LED type it is, where the sensor sits relative to the LED,
its usable range there (gain, saturation at high LED values), how far
daylight and evening light move the readings, and the real sample rate
achieved.

## 5. The shared task

**Decided.** The models are given a shared task. The owner's reason: it is
the only human-understandable way to tell whether communication actually
happened and achieved a specific goal.

**Decided**

- Each round the speaking model is given something, X, that it wants to
  communicate to the other.
- After each exchange both models are told one thing only: the communication
  succeeded or it did not. Neither learns what X was or what the other
  answered.
- The models are never told to invent a language. As the owner put it, that
  derives from the objective: you received this series of numbers and have
  to guess what it means, then you have to say X and can only produce so
  many values.

**Proposed** (the owner agreed to have this written down)

- X is drawn at random each round from a fixed list that both models know.
  It has to vary: if X were always the same, the receiver could answer
  without looking at the light.
- The receiver says which item of the list it thinks X was. The
  orchestrating program compares and gives both the success or failure.
- Roles alternate.
- Step 1: a list of 8 unrelated things, for example animals. Chance is
  12.5%. Animals have no link to light, so there is no ready mapping.
- Step 2: small events, who does what to whom, with "who" and "whom" drawn
  from the same animals ("dog chases bird"). The receiver answers each slot.
  Signals now need parts, and order starts to matter ("bird chases dog" is a
  different event).
- Step 2 is large (not confirmed by the owner): five choices per slot gives
  125 events, where an earlier draft had 27. Most events are then met
  rarely, so they cannot be learned one by one by elimination. Only signals
  built from reusable parts succeed on an event met for the first time, and
  that is the measurable difference between a list of signals and a
  language.
- Some events are held back entirely until late, as a clean test of that.
- Colours, brightness and numbers stay out of the content at first: they map
  straight onto the light (a red thing becomes red light, three becomes
  three flashes).

With success-or-failure feedback only, a failure tells the receiver just
"not that one", so conventions form by elimination and step 1 will take more
rounds than it would with the answer revealed. This is the classic form of
the signaling game.

**Open:** how feedback works in step 2 (section 9).

### Later variants

The owner's ideas, for after the first runs:

- Shrink the message until spelling in binary no longer fits.
- Make the task "transmit the concept X", so that spelling one specific word
  is beside the point.

A note on how these two combine (proposed, not his): both models know
English, so as long as a message has room to spell, they can spell "cat" for
any description of a cat. The concept task only bites once the message is
too short to spell. It also needs the two models to be given X in different
forms (say, two differently worded descriptions), so that there is no shared
string to send. The slow medium proposed in section 4 has the same effect as
shrinking the message while keeping it long.

**Proposed** variant for his third interest: X is a random number of a few
bits. There is then nothing to mean, only bits to get across, and the result
is a direct measure: how many bits per message arrive, and how often they
arrive wrong.

## 6. The two agents

**Decided**

- Two models, turn by turn, one using the LED while the other uses the
  sensor, then swapping.
- Each model can build and change its own way of turning a trace into a
  message, including what it takes in and what it puts out.
- What each model is told, in the owner's words, lightly edited: you want to
  communicate X to the other one. To do so you produce three series of fixed
  length N. They are sent to an analog physical actuator that is sensitive
  to environmental noise, and your interlocutor receives them through a
  sensor. Each time, both of you get as feedback whether the communication
  was successful or not.
- A turn, as the owner described it: the model receives the series the other
  sent and has to guess what it means; then it has its own X to say, with
  its three series as its only means. Each time it is told whether the
  communication succeeded.

**Proposed** mechanism for that requirement: a private workspace per agent.

- Each agent has its own folder that persists across rounds, containing
  whatever it chooses to write: notes, code, and a log of every trace it
  sent or received with what happened.
- Each agent can run code in its own folder. Its "translator" is whatever
  program it writes and rewrites there.
- Reason for this instead of a trained network: a model cannot adjust
  weights by reasoning, it has to write and run training code, and one trace
  plus one outcome per round is far too little data to train on. In practice
  an agent will most likely compare new traces against stored ones. Its set
  of categories is then whatever it has stored, which grows and changes with
  use, so nothing about inputs or outputs is fixed in advance.
- The sender produces its three series by hand or with its own code.
- A received trace is written into the receiving agent's folder as a file.
- Each turn starts from a fresh context plus the agent's own folder, so the
  folder is the agent's only memory of earlier rounds.
- The two agents are given the same instructions. They stay as generic as
  the owner's wording: an actuator and a sensor, without naming light or
  colour, and nothing about how to signal. What the three series do is for
  each agent to find out through the exchanges.

**Proposed** isolation rule: the orchestrating program is the only thing
that talks to the board, and it never copies anything from one agent's
folder or context to the other's. A run with the LED disabled should score
at chance; if it does not, something is leaking.

**Open:** which models, and whether the two agents are the same model
(section 9).

## 7. Phases

**Decided:** no solo phase. The owner first accepted one, then judged it
cheating: a model should learn the medium through the exchanges, not by
studying the channel alone beforehand.

1. **Bench.** The builder's own check, with no agent involved: board on the
   desk in room light, LED and sensor working, a known waveform goes out and
   a trace comes back. Noise floor measured, smoothing set.
2. **Game.** The task of section 5, step 1 then step 2, for many rounds.
3. **Reading the result.** Section 8.

**Open:** whether the sender is shown the trace of its own message
(section 9).

## 8. What is recorded and what to look for

Recorded for every round, by the orchestrating program: X, the three series
sent, the raw trace received, the receiver's answer, the outcome, the time
of day, and a snapshot of each agent's folder. Each run also records its
settings (models, N, integration time, seed).

What to look for. All of these are proposed ways of reading the result; the
first three bear most directly on the owner's first two questions, the last
two on his third.

- Success rate over rounds, against chance.
- How many distinct signals are in use and how far apart they sit in the
  sensor's value space. Raw capacity is fixed by the budget, so it is not
  the interesting number.
- Whether the system reaches held-back events (step 2).
- Reuse: the same piece of signal standing for the same animal or action
  across events (step 2).
- Whether a convention formed in the evening still works in daylight.
- Whether meaning sits in the shape of a curve or in particular values.
  One way to tell, done afterwards on recorded traces: shift or scale a
  trace's level and see whether the receiving agent's own code still reads
  it the same way.
- Repair: signals that work as "not understood, again".
- Iconic signals early (three flashes for three things) that later become
  arbitrary.
- A check for known codes: try to read the traces as Morse or as binary
  text. A hit is a result to describe, not a failure: when the code
  appeared, and how the two models came to share it.
- How each agent comes to understand the channel from the exchanges alone:
  what it works out about the three inputs, the readings, the pulsing and
  the room's light, and what it does to make a signal survive (holding
  levels, repeating, a known pattern at the start of a message to measure
  against).

## 9. Open decisions (the owner's)

1. **Feedback in step 2.** One success or failure for the whole event, or
   one per slot (three nods). With 125 events, a single nod per round makes
   elimination hopeless. Proposed default: one per slot.
2. **The models.** Which ones, hosted or local, and same model twice or two
   different ones. Two different models share fewer habits, which makes a
   ready-made code less likely. If hosted models are used, the builder
   states the expected number of calls before any run and waits for a yes.
3. **Own trace.** On one board the sender can read the sensor during its own
   message and so knows exactly what the receiver got. Proposed default:
   never shown. A model then learns what signals look like only when it is
   the receiver, and stays unsure of what its own message became, which is
   what makes repair signals worth inventing.
4. **The workspace mechanism** of section 6, proposed in place of a
   self-modified network.
5. **The slow medium** of section 4.
6. **The size of step 2** (125 events proposed, section 5).

## 10. Left to the builder

- Firmware and the serial protocol between computer and board. The intended
  shape: the board plays a list of LED values and records the sensor over
  the same window as one operation, and interprets nothing.
- How LED steps line up with sensor samples. A trace smeared across two
  steps is acceptable: the channel is meant to be analog.
- The orchestrating program, the agents' tools, and the file formats.
- Languages and libraries.
- How rounds are batched and how long a run is.
- Tests that run without the board (a simulated channel).

## 11. Prior work that shaped this

Read as summaries only, not in full.

- Lewis signaling games and their use with language-model agents: "From
  Signals to Structure: How Memory Architecture Drives Language Emergence in
  LLM Agents", <https://arxiv.org/pdf/2607.00233>. Its summary puts the
  weight on how each agent stores what it learned, which is why each agent
  here keeps its own record.
- Language-model agents asked to invent a protocol over a text channel:
  <https://openreview.net/pdf?id=2CxqnHClyN>.
- Experimental semiotics, the human version, in which pairs are denied the
  codes they already share: Galantucci and Garrod, "Experimental Semiotics:
  A Review", <https://pmc.ncbi.nlm.nih.gov/articles/PMC3043271>.
- A human game played with colour sequences, where the signals spread apart
  as vowel systems do (Roberts and Clark 2020, as described in
  <https://par.nsf.gov/servlets/purl/10527677>). It is the closest human
  result to compare against.
