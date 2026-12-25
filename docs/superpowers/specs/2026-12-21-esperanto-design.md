# ESPeranto: design

Date: 2026-12-21. Status: draft for the owner's review, revised the same
evening (open room, success-or-failure feedback, content) and on 2026-12-25
(no solo phase, language before transmission; then a common task on shapes
with no name as the main experiment, and a visualiser). Nothing is built.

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
So the design should make spelling a poor way to succeed (section 5: what
the models have to share has no name), and if it happens anyway it is
described, not counted as a failure.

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
| Content | Named things (a list of animals, then small events) / a common task on things that have no name | **Common task, nameless content** | His idea: a common, abstract goal instead of "transmit X", so that the models do not end up encoding English. He judged the list of named things to be at most a proof that hardware and software work together. Details in section 5. |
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
- No smoothing in the first version. A slow medium (the program smoothing
  each series before the LED so the light can only change gradually) was
  proposed and then withdrawn for the first version: with a thousand free
  values per colour, only very heavy smoothing would stop a code, so it
  decides little. It stays available as a later variant (section 5).
- A message therefore has room for any code the models already know. The
  check for known codes in section 8 tells whether and when one appeared.
- The LED is a WS2812 type: the board sends it three numbers of 0 to 255
  over one wire, and a chip inside the LED makes the brightness by switching
  each colour on and off, 400 or 2000 times a second depending on the part.
  So there are 256 levels per colour going out and up to 4096 coming in.
- If the sensor module has its own white illumination LED, it is switched
  off.

To verify on the bench (left to the builder): which pin drives the on-board
RGB LED (GPIO48 is usual on this kind of board), whether a solder pad marked
RGB has to be bridged before the LED responds, which LED version it is, where the sensor sits relative to the LED,
its usable range there (gain, saturation at high LED values), how far
daylight and evening light move the readings, and the real sample rate
achieved.

## 5. The shared task

**Decided**

- The models are given a shared task. The owner's reason: it is the only
  human-understandable way to tell whether communication actually happened
  and achieved a specific goal.
- After each exchange both models are told one thing only: it succeeded or
  it did not.
- The models are never told to invent a language. As the owner put it, that
  derives from the objective: you received this series of numbers and have
  to guess what it means, then you have your own thing to say and can only
  produce so many values. Saying or not saying "invent a language" changes
  nothing: the models will understand that they need a shared code.
- The task is a common, abstract goal, not "transmit this word". His reason:
  it could avoid the whole problem of the models ending up encoding English
  messages.

**Proposed**, and welcomed by the owner in discussion: what the models have
to share has no name.

- Why: a common task alone does not prevent spelling. The models think in
  English, so whatever one needs from the other gets put into words, and if
  the channel has room the words get spelled. What prevents it is content
  with no word for it. Describing a shapeless thing in English is long and
  imprecise; sending it as a curve of light is short and natural.
- The content: abstract shapes made by the program (smooth random outlines),
  each cut into two halves.
- The round (**Decided**): one model holds a fixed half. The other has to
  adjust its own shape until the two fit.
- How that runs (proposed): the fixed side sends light. The adjusting side
  changes its shape from what it received and can send light back. After
  each adjustment both are told whether the shapes now fit, within a
  tolerance, or not. This repeats for several turns per shape, until it fits
  or a turn limit is reached. The fixed and adjusting roles swap from one
  shape to the next.
- Two conditions, run as separate experiments (**Decided:** the owner wants
  more than one experiment rather than a single choice):
  - *With sight.* After each adjustment the fixed side is shown what the
    other has made. Its next message can then correct ("wider here"), which
    invites a dialogue and signs for relations such as more, less, here.
  - *Without sight.* The fixed side gets only the nod. It has to convey its
    whole shape without knowing what went wrong.
- Order (proposed): with sight first. A nod alone carries very little about
  a continuous target, so the blind condition may never converge; the
  sighted one shows whether the task works at all and gives the comparison.
- Each model is given its shapes privately, in a form it can work with (an
  image and the list of outline points).
- Some shapes come back many times over a run and others appear once. The
  recurring ones give conventions a chance to form; the new ones test
  whether the system extends to things never signalled before.

What to expect, as told to the owner: at first, imitation. The curve of
light mimics the outline. That is signalling but not yet language.
Conventions appear when the same shapes recur and the models start
abbreviating. The shift from mimicry to shorthand is the thing to watch.

**Open:** how shapes are made and adjusted (section 9).

### Hardware and software check

**Decided:** a first step with named things is at most a proof that the
hardware and software work together. It says nothing about what will happen
in the real experiment.

**Proposed** form: a short list of unrelated things, for example 8 animals.
One model is told which one; the other answers. Only the answering model
sees the list, so the first cannot simply point at a position in it. Any
code that gets the answer across is fine here, spelling included.

### Later variants

The owner's ideas:

- Shrink the message until spelling in binary no longer fits.
- Make the task "transmit the concept X", so that spelling one specific word
  is beside the point.

Proposed:

- A slow medium (section 4), which has the effect of shrinking the message
  while keeping it long and watchable.
- For his interest in how bits get through an unknown channel: the content
  is a random number of a few bits. There is then nothing to mean, and the
  result is a direct measure: how many bits per message arrive, and how
  often they arrive wrong.
- Small events (who does what to whom) from a large set met rarely, where
  only signals built from reusable parts can succeed on a first meeting.

## 6. The two agents

**Decided**

- Two models, turn by turn, one using the LED while the other uses the
  sensor, then swapping.
- Each model can build and change its own way of turning a trace into a
  message, including what it takes in and what it puts out.
- What each model is told, in the owner's words, lightly edited (X is now
  what the model holds in the common task): you want to communicate X to the
  other one. To do so you produce three series of fixed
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
   a trace comes back. Noise floor measured.
2. **Check.** The hardware and software check of section 5, with two agents.
3. **Main experiment.** The common task on shapes, for many rounds.
4. **Reading the result.** Section 8.

**Open:** whether the sender is shown the trace of its own message
(section 9).

## 8. What is recorded, the visualiser, and what to look for

Recorded for every round, by the orchestrating program: the shapes each
model held, the three series sent, the raw trace received, the answer, the
outcome, the time of day, and a snapshot of each agent's folder. Each run
also records its settings (models, N, integration time, seed).

**Decided:** a visualiser, in an app or similar, to see progress.

**Proposed** contents, all read from the record:

- Replay of any round: the shape halves, the three series sent as coloured
  lines over the ten seconds, what the sensor recorded next to them, and the
  outcome.
- Success rate over rounds.
- One shape across time: the curves used for the same shape early, midway
  and late in a run, side by side. This is the view where mimicry turning
  into shorthand would show.

What to look for. All proposed ways of reading the result.

- Success rate over rounds, against chance.
- Mimicry or shorthand: how closely a curve follows the outline it stands
  for, and whether that closeness falls over time for recurring shapes.
- How many distinct signals are in use and how far apart they sit in the
  sensor's value space.
- Whether the system reaches shapes never met before.
- Whether a convention formed in the evening still works in daylight.
- Whether meaning sits in the shape of a curve or in particular values.
  One way to tell, done afterwards on recorded traces: shift or scale a
  trace's level and see whether the receiving agent's own code still reads
  it the same way.
- Repair: signals that work as "not understood, again".
- A check for known codes: try to read the traces as Morse or as binary
  text. A hit is a result to describe, not a failure: when the code
  appeared, and how the two models came to share it.
- How each agent comes to understand the channel from the exchanges alone:
  what it works out about the three inputs, the readings, the pulsing and
  the room's light, and what it does to make a signal survive (holding
  levels, repeating, a known pattern at the start of a message to measure
  against).

## 9. Open decisions (the owner's)

1. **The shapes.** How they are made, what the adjusting side can change
   (a few sliders, or the outline point by point), how close counts as a
   fit, the turn limit per shape, and how many shapes recur.
2. **The models.** Which ones, hosted or local, and same model twice or two
   different ones. Advice given: prove the task with a capable hosted model
   first, then try local ones as a comparison (small local models are weak
   at writing and keeping their own code and notes over hundreds of rounds;
   untested here). Two different models share fewer habits, which makes a
   ready-made code less likely. If hosted models are used, the builder
   states the expected number of calls before any run and waits for a yes.
3. **Own trace.** On one board the sender can read the sensor during its own
   message and so knows exactly what the receiver got. Proposed default:
   never shown. A model then learns what signals look like only when it is
   the receiver, and stays unsure of what its own message became, which is
   what makes repair signals worth inventing.
4. **The workspace mechanism** of section 6, proposed in place of a
   self-modified network.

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
