# ESPeranto: design

Date: 2026-12-21. Status: draft for the owner's review. Nothing is built.

Two language models have to get a message across to each other through
coloured light: one drives an RGB LED, the other reads a colour sensor, and
that light is the only thing that passes between them. The project watches
what signalling system they end up with.

Throughout, **Decided** marks what the owner stated, **Proposed** marks a
call made while writing this up that he has not confirmed, and **Open**
marks a decision that is his and still to be made (collected in section 9).

## 1. Intent

**Decided.** The owner wants to mix language models with physical actuators
and sensors, and is curious about two things:

- whether a novel language appears when two models can only reach each other
  through a sensor and an actuator;
- how complex the messages are that such a language can carry.

He framed it as curiosity.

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

- The models fall back on a code they already know (Morse, binary ASCII, a
  home-made modem carrying English). That is recall, not a new language.
- The signal alphabet is fixed by the design. **Decided:** a fixed input and
  output would restrict the models and force the language into a few
  possible ones.
- Anything other than light passes between the two models (shared files,
  shared memory, a shared prompt that hands them a protocol).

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

## 4. Hardware and channel

**Decided**

- One ESP32 board carrying both the RGB LED and the colour sensor.
- Parts (from the owner's inventory): ESP32-S3 N16R8 dev board with an
  on-board RGB LED, and one TCS34725 colour sensor module.
- A message is about one second of sensor values handed to the receiving
  model.
- First experiments run with the board in a closed box, so ambient light
  does not interfere. Noise from the parts themselves is accepted.

**Proposed**

- A sample is the sensor's reading over one integration period. The
  TCS34725 reports red, green, blue and clear, so a sample is 3 values (or 4
  with clear) and a one-second message is 3 × N values.
- Integration time of about 24 ms (N ≈ 40) or 50 ms (N ≈ 20). Not shorter:
  the LED is dimmed by fast pulsing and a very short integration reads the
  pulses instead of the brightness.
- The window length and the integration time are the only budget on how much
  one message can carry. This sensor has no lag, so nothing physical stops a
  model from packing many symbols into a second; if the models start
  spelling, shorten the window or lengthen the integration time.
- If the sensor module has its own white illumination LED, it is switched
  off.

To verify on the bench (left to the builder): which pin drives the on-board
RGB LED and which LED type it is, the sensor's usable range inside the box
(gain, saturation at high LED values), and the real sample rate achieved.

## 5. The shared task

**Decided.** The models are given a shared task. The owner's reason: it is
the only human-understandable way to tell whether communication actually
happened and achieved a specific goal.

**Proposed** form: a reference game.

- Each round, both models are shown the same small set of candidate objects.
  The sender alone is told which one is the target.
- The sender emits one message. The receiver gets the trace and picks a
  candidate.
- After the pick, both are told the target and the pick. Nothing else is
  shared.
- Roles alternate.
- About four candidates per round, so chance is 25%.
- Objects are combinations of attributes, for example 3 attributes with 3
  values each (27 objects). With that many, learning one signal per object
  is slow and reusing parts of a signal pays, which is the pressure towards
  structure.
- Some combinations are held back and only appear late, to test whether the
  system extends to things never signalled before.

**Open:** what the objects are, and whether this is the task at all
(section 9).

## 6. The two agents

**Decided**

- Two models, turn by turn, one using the LED while the other uses the
  sensor, then swapping.
- Each model can build and change its own way of turning a trace into a
  message, including what it takes in and what it puts out.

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
- The sender produces its message as an array of LED values over the window
  (by hand or with its own code).
- A received trace is written into the receiving agent's folder as a file.
- Each turn starts from a fresh context plus the agent's own folder, so the
  folder is the agent's only memory of earlier rounds.
- The two agents are given the same instructions, which describe the task
  and the tools and say nothing about how to signal.

**Proposed** isolation rule: the orchestrating program is the only thing
that talks to the board, and it never copies anything from one agent's
folder or context to the other's. A run with the LED disabled should score
at chance; if it does not, something is leaking.

**Open:** which models, and whether the two agents are the same model
(section 9).

## 7. Phases

**Decided:** a solo self-test phase comes before the two-agent game.

1. **Bench.** Board in the box, LED and sensor working, a known waveform
   goes out and a trace comes back. Noise floor measured.
2. **Solo.** One agent alone drives the LED and reads the sensor, to learn
   what the medium does to a signal: how many levels can be told apart, how
   the three colours leak into each other's channels, how repeatable a trace
   is. It keeps what it learns in its own folder. This also answers a
   question worth having on its own: can a language model characterise an
   analog channel by experiment?
3. **Game.** The reference game of section 5, for many rounds.
4. **Reading the result.** Section 8.

**Open:** in the game, whether the sender is shown the trace of its own
message (section 9).

## 8. What is recorded and what to look for

Recorded for every round, by the orchestrating program: the candidates and
the target, the LED values sent, the raw trace received, the receiver's
pick, the outcome, and a snapshot of each agent's folder. Each run also
records its settings (models, window, integration time, seed).

What to look for. All of these are proposed ways of reading the result; the
first three bear most directly on the owner's two questions.

- Success rate over rounds, against chance.
- How many distinct signals are in use and how far apart they sit in the
  sensor's value space. Raw capacity is fixed by the budget, so it is not
  the interesting number.
- Whether the system reaches held-back combinations.
- Reuse: the same piece of signal standing for the same attribute across
  objects.
- Repair: signals that work as "not understood, again".
- Iconic signals early (three flashes for three things) that later become
  arbitrary.
- A check for known codes: try to read the traces as Morse or as binary
  text. A hit means the anti-goal was met.

## 9. Open decisions (the owner's)

1. **The objects.** What the models talk about. Proposed default: abstract
   objects with 3 attributes of 3 values.
2. **The models.** Which ones, hosted or local, and same model twice or two
   different ones. Two different models share fewer habits, which makes a
   ready-made code less likely. If hosted models are used, the builder
   states the expected number of calls before any run and waits for a yes.
3. **Own trace.** On one board the sender can read the sensor during its own
   message and so knows exactly what the receiver got. Proposed default:
   allowed in the solo phase, withheld in the game, which keeps the
   uncertainty that makes repair signals worth inventing.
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
