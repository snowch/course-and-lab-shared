# Shared course and lab quality guide

This is the common teaching, content and interaction standard for the courses
and interactive labs. Apply it to new material and when reviewing existing
pages. Each course should retain its own subject-specific curriculum,
prerequisites, examples, technical contracts, accessibility requirements and
verification evidence. The course guide may refine the shared rules, not
duplicate or weaken them.

## Teach as simply as possible

**Teach each concept as simply as possible without sacrificing accuracy,
learning outcomes or useful capabilities.** Spend the learner's effort on
understanding the subject, not operating the application.

- Start with the smallest meaningful example. Introduce concepts and vocabulary
  in prerequisite order, before asking the learner to use them.
- Make abstract relationships tangible with real values, appropriate worked
  examples and visuals. Add complexity only where it teaches something new.
- Keep an unbroken beginner path. Do not recommend jumping forward to a
  challenge that requires untaught concepts. Keep the outline freely navigable
  for experienced learners and make relevant advanced investigations optional.
- Progress from worked examples to guided experiments to independent tasks.
  Ask learners to predict, act/run, observe and explain. Do not reveal an
  experiment's answer before soliciting a meaningful prediction.
- Keep required explanations and actions visible. Reinforce the essential
  concept at the end; do not reteach it with duplicate prose or diagrams.

### Teach specialist concepts and tools at the point of need

**Expose information, controls and measurements only when they serve the
current learning objective.** A tool's ability to produce information does
not establish its educational value. Before including a diagnostic, metric,
technical detail or additional experiment, identify the learning question it
answers, the prerequisites needed to interpret it, and the decision or action
it enables.

**Learner readiness is a presentation requirement, not an assumption.**
Judge each explanation against the stated prerequisites and what the learner
has encountered so far, not what an expert author knows. Apply this rule to
shared component copy, labels, tooltips, feedback, error messages and opened
disclosures as well as the main lesson text.

- Ask: can the learner interpret this information now, and does it help them
  predict, act, observe or explain the current activity? If it is essential
  but unfamiliar, teach the smallest necessary prerequisite before asking
  them to use it.
- If the information is not needed yet, defer it to the point where it
  becomes meaningful. Collapsing it behind a disclosure does not make it
  suitable for a beginner. Offer a clearly labelled reference for experienced
  readers when it has independent value, without making it required reading.
- Preserve complete editable examples and inspectable support code. If a
  runnable example includes untaught constructs, identify the part the
  learner needs to understand or change now and what they are not expected
  to understand yet. Do not replace real behaviour with unexplained magic.
- Keep necessary limitations, correctness and recovery information visible
  in terms the learner can understand. For example, an introductory
  hardware lab can explain that building creates a file, loading it runs the
  board, and the expected output is a message or named result. Defer
  startup code, target-specific syntax and calling conventions until those
  mechanisms are taught.

- Keep routine experiment feedback focused on the learner's prediction, the
  actual result, meaningful differences and their interpretation. For example,
  when teaching how work is assigned to array elements, identify an unwritten
  element and its expected and observed values rather than listing execution
  metadata. Avoid repeating instructions to run or inspect results when the
  primary action already makes that clear.
- Distinguish evidence needed to learn the current concept from information
  useful to diagnose, optimise or investigate the implementation. Do not
  introduce execution traces, compiler internals, resource statistics, timing
  measurements or profiler output merely because the platform exposes them.
- Move specialist teaching and its tools to the lesson or chapter where they
  become relevant: for example, compiler stages and first-run behaviour in a
  compilation lesson, resource allocation and transfers in a memory lesson,
  execution traces in a debugging lesson, and timing and utilisation in a
  performance lesson. The exact placement depends on the course's objectives
  and prerequisite sequence.
- An independently optional activity should still reinforce the current
  objective or provide a necessary capability. Preserve advanced
  investigation in its appropriate destination without sending beginners
  away from the required learning path.
- Keep limitations necessary to interpret the evidence visible where that
  evidence is used. For instance, functional execution or browser elapsed time
  does not demonstrate physical hardware scheduling or performance. Relocate
  unnecessary measurements together with their associated definitions and
  caveats; do not retain misleading claims or remove actionable errors,
  correctness feedback or recovery controls.

For each relocation, record the original item, the reason it distracts from
the current objective, its destination and the teaching or capability
preserved there. Verify that the original lesson remains independently
completable and that the destination teaches the material with the necessary
context and evidence. If no destination exists, identify the curriculum gap
rather than silently discarding the content.

### Keep the learner tax of each lesson low

**Learner tax** is everything a lesson asks the learner to hold in mind
or do that is not the idea being taught. That includes new terms they
must keep in memory, setup to follow, a second concept competing for
attention, extra cases to work through and long passages to read before
the first action. Every lesson charges some tax. Keep it as low as the
idea allows, so that the learner spends their effort on that one idea.

- **One idea per lesson.** State the lesson's objective in one sentence
  without "and". If the sentence needs "and" to join two ideas that the
  learner could understand separately, split the lesson. Do not split an
  idea whose parts only make sense together.
- **Begin from the gap the previous lesson left.** Open by naming the
  limitation or question the learner has just met, then introduce the one
  new idea that resolves it. For example: "The previous lesson left
  `out[2]` unwritten when the launch ran out of threads. A loop removes
  that limit." Use the next lesson for the next gap.
- **Bring in vocabulary when the current task needs it.** Define a term in
  the lesson whose experiment needs it, not earlier in case it is useful
  later. For example, introduce blocks when a thread has to locate its
  element, and warps only when the learner compares groups of memory
  accesses.
- **One core loop.** The required path should be one cycle of predict,
  run, change and explain on one prepared example, usually with a
  handful of short exercise steps. Make further cases, variations and
  diagnostics optional, or move them to the lesson they serve.
- **Short reading before the first action.** Learners should reach the
  runnable example after a few short paragraphs. Explain each part of the
  code next to the part it describes. Do not front-load background the
  learner cannot use until later.
- **Keep the simple form once a later idea generalises it.** When a lesson
  introduces a more general technique, later lessons may return to the
  simpler form so that each new idea stands alone. Say so explicitly, so
  the learner knows the general technique has not been abandoned.
- **Review lessons that are much longer than their neighbours.** If a
  lesson is much longer, has more steps, or introduces more new terms than
  the lessons around it, review it for a second idea to split out. This is
  a review prompt, not a fixed word or step limit. Some ideas
  legitimately need more room, and padding or cutting text to reach a
  number does not lower the tax.

**Example — the opening lessons of CUDA Python Lab.** Its
[first four lessons](https://github.com/snowch/cuda-python-lab/blob/main/src/course.mjs)
each add one idea to the same small program:

1. *Write your first GPU value*: one thread writes one value, and the CPU
   copies it back.
2. *What happens at the first launch?*: the same kernel is reused. The
   lesson looks only at what happens the first time it runs.
3. *One thread, one element*: several threads each own one array index.
   Threads past the end of the array do nothing.
4. *Grid-stride loops*: one loop lets a single launch cover any array
   length.

Each lesson opens from the gap the previous one left. For example, the
grid-stride lesson begins with the element the previous lesson left
unwritten. It also says that later lessons return to the simpler
one-element form "so each new idea stands alone". Terms arrive with the
task that needs them: blocks when a thread must locate its element, and
warps only in later lessons that compare memory accesses. Each lesson's
required path is one predict, run, change and explain loop with about
three short exercise steps. The lesson text runs about 150–320 words, not
counting code. These figures describe one course, not a target for others.

Lowering the tax must not cost accuracy, the complete runnable program,
necessary caveats, accessibility or recovery. When you split a lesson,
apply the preservation map in the simplification audit below. Check that
each resulting lesson can be completed on its own in prerequisite order.

## Simplification audit

A review must investigate simpler alternatives, not just polish existing
components. Walk the entire rendered learner journey, including optional
content, results, errors, stale states, and recovery.

For each heading, sentence, diagram, statistic, label, control, screen and
disclosure, ask:

1. What unique learning or functional value does this element add?
2. What would be lost if it were removed, combined, shortened or moved to
   relevant optional detail?
3. What simpler arrangement would deliver the same value without forcing
   additional navigation, memory or configuration work?

Classify each item as **keep, simplify, combine, make optional, relocate, or remove**.
Avoid competing workflows for the same purpose; use one identifiable action
or entry point where possible. Do not create a second workflow just to
replace an awkward control. Preserve necessary concepts, limitations,
accessibility, full editable examples, real evidence, learner control, useful
optional exploration and data preservation/recovery. Do not expose operational
implementation details as routine learning steps. A safeguard may need
simpler presentation, not removal.

Record a **preservation map**: original item; unique value; disposition;
replacement/location of retained teaching or capability; evidence that the
simpler path still works. Compare competing headings/actions, mandatory
configuration, scroll distance and backtracking, focus, and the proximity of
the question, action and evidence. Fewer words or clicks alone do not establish
a better learning experience.

### Navigation and configuration impose a mental-model cost

Every menu, dropdown, hidden section, alternate task selector and change of
view requires the learner to build and maintain an additional mental model:
what choices exist, what is hidden, where they are, what state is selected,
how to reach the next action and how to return to the result. That effort
competes with learning the subject. Assess the *reasoning and memory burden*,
not merely the number of clicks or the visual compactness of a closed control.

Keep the required path linear, visible and self-explanatory. Prefer direct
selection of represented objects and a small number of visible meaningful
actions when choosing is part of the concept. Do not introduce a dropdown,
nested disclosure or alternate navigation scheme simply to organise a short
sequence. Use a menu when the choice itself genuinely matters and a disclosure
when its contents are independently optional, not essential instructions,
controls or evidence. Give optional sections specific benefit-oriented labels
and keep a single way to perform or recover an action.

**Avoid learner tax: do not turn instructions into interactive controls
unless the interaction itself adds learning value or provides an essential
capability.** A short sequence of actions belongs in a visible numbered list;
use bullets for independent suggestions. For example, if learners only need
to run a starter, edit one value and run again, list those steps beside the
existing editor and Run control. Do not make them open a section, select an
instruction from a dropdown and press an extra button to reach the same
editable code.

For every proposed instructional control, ask whether replacing it with a
sentence or a short list would preserve the learning outcome and necessary
functionality. Prefer the simpler alternative when it does. Keep controls
when they enable meaningful exploration, execute an action the learner needs,
provide accessible operation, or protect and recover learner work. Measure
learner tax across the full journey, including choices, navigation, waiting,
remembering state and returning to evidence.

Treat optional content as part of the complexity budget. A disclosure is not a
reason to keep a duplicate workflow, redundant summary or weak exercise. Ask
whether the opened content teaches a distinct idea or provides a necessary
capability; if not, remove or combine it. Prefer a single meaningful transfer
question or small follow-up experiment over multiple checks that ask the
learner to restate the same answer. Put interpretation beside the actual
result; do not repeat the same output in a separate expected-result panel
unless that independent reference serves a different purpose. Preserve
authentic evidence, a way to check understanding and the ability to recover or
explore independently.


### Antipattern: a configuration dashboard instead of a worked example

**Never require learners to configure a visualisation to reconstruct a
predetermined worked example. Present the authored example directly.**
Introduce configuration controls only when independently exploring the
parameters is itself a learning objective or provides a necessary capability
that cannot be delivered more simply.

- If instructions prescribe a sequence of selector values, object selections
  and reveal actions, the author has already chosen the example. Render the
  relevant cases and their relationships directly, preferably side by side
  when comparing them. Ask the learner to reason about the subject, not to
  translate written instructions into an application state.
- Do not make learners manage separate model and executable-program settings
  merely to see the same example. Make a fixed model's identity explicit;
  editable experiments should use the actual source and local evidence.
- A small number of meaningful comparisons or a direct source edit can
  preserve the capability without a dashboard. Retain open-ended exploration
  when it teaches something specific; explain the learning question and
  justify each parameter, keep control and effect together, and make the
  selected state and its scope unmistakable.
- Apply this rule to optional investigations as well as required material.
  Moving a configuration dashboard to another page or disclosure does not
  make it educationally justified. Review the destination's own learning
  purpose and simplify its predetermined cases too; preserve useful advanced
  experiments and tools in the place where they become meaningful.

**Example — grouping memory accesses.** If the instruction says to select a
matrix shape, block coordinates and a lane count, then select particular
lanes and reveal the writes to compare address groups, show that exact
read/write comparison directly. Show a second fixed edge case if it teaches
a different relationship. An independently chosen alignment or stride is
worth a control only when exploring alternative values is the learning
question.

## Clear wording

Follow instructions and learner-facing content sentence by sentence as a
learner, using the stated prerequisites. Include headings, labels, examples,
diagram captions, notebook/export cells, feedback and error messages.

- Make each sentence's purpose clear: context, explanation, learner action,
  automatic behaviour, or result interpretation.
- Distinguish what the page prepares automatically from what the learner must
  do. Identify the actual control or editable location, the exact change,
  when to run or act and what evidence to inspect.
- Verify every requested action is possible. Never ask learners to edit
  read-only setup. Name any disclosure that must first be opened.
- Explain comparisons: identify the cases, what changes and stays fixed,
  units and output fields, and the question the learner should answer.
- Define necessary terms and API arguments before relying on them. Explain
  only the helpers and implementation details relevant to the current task.
- Match claims to the example. Distinguish actual observations, illustrative
  models, assumptions, estimates and production claims; say which conclusions
  need further measurement or evidence.
- Remove repetition, filler and meaningless labels without losing context.
- Flag vague references such as "this", "it" or "the result", as well as
  missing details about what to decide, which results to compare or what to
  check. Name the missing detail wherever the immediate context does not.
- When words such as "matters", "helps" or "better" appear, ask: for what goal,
  under what conditions, and how would it change the learner's choice?
  If the condition is only hinted at, state it directly. Use the surrounding
  text and add only the missing detail.

### Anchor code explanations to visible source

**Explain an unfamiliar code construct where the relevant source is
visible.** An unanchored code reference forces learners to remember an
unseen or off-screen statement, find it elsewhere and mentally reconnect it
to the explanation. This split attention adds effort unrelated to learning
the subject, even for experienced programmers who are new to the API or
domain.

- Present the concept before its implementation when the concept needs a
  mental model. Let a diagram and its explanation stand on their own using
  the depicted components, relationships, operations and values.
- Introduce unfamiliar syntax, API arguments, variables and implementation
  details alongside the relevant visible source. Explain what the statement
  does and how it implements the concept. Use the smallest sufficient
  excerpt with its necessary context, or place the explanation beside the
  actual editable source; avoid duplicating the whole program merely to
  explain a few lines.
- **Introduce unfamiliar commands, instructions, directives and API names
  by name and purpose.** At their first meaningful use, give the established
  full name or expansion where one exists, and explain in plain language
  what the operation does. Explain the relevant arguments or operands in
  the example; a name on its own is not an explanation. Do not invent an
  expansion for a name that has none. For example, RISC-V `addi` means
  *add immediate*: it adds a constant encoded in the instruction to a
  register value and writes the sum to the destination register. In
  `addi t0, x0, 3`, it adds 3 to zero and stores 3 in t0.
  Do this before asking the learner to predict, execute or modify the
  operation. Apply learner-readiness guidance: incidental constructs
  required for a complete runnable example need not all be taught at once;
  identify which ones matter now and defer the rest.
- Keep the relevant code and its explanation visible together, including
  on narrow and short viewports. Placing an explanation immediately before
  a tall editor is not enough if the relevant lines are still off-screen.
  Prefer a local excerpt or an appropriate source annotation to compulsory
  navigation, stepping, or a second editor.
- Distinguish explanations from experiment instructions. For an edit or
  search task, identify the actual editable location and exact change near
  the action; do not expect a learner to remember instructions from an
  earlier section. Keep the full editable program and ensure any worked
  excerpt is accurate and labelled as fixed if it does not track edits.

**Example — host/device execution.** First explain that the host creates
an array, a separate device copy is modified, and the result is copied back.
Do not follow the architecture diagram with a list explaining unseen
decorators, launch syntax and transfer API calls. Teach those constructs
alongside their source, then ask the learner to run or edit the program.

During review, flag references to code constructs that have not been
introduced or are not visible when explained. Inspect actual reading order
and scrolling at representative viewport sizes. Ask whether the learner can
understand the concept and connect the implementation without having to
hold off-screen code or instructions in memory.

## Concept diagrams

Flag passages where the learner must build a mental picture from prose.
Look for inputs feeding a process, dependent steps or branches, thresholds
that change outcome classification, and transitions from an individual
result to an aggregate.

Name the question the learner could answer more easily by seeing the
relationship. Use the prerequisites and context. If clearer words solve the
problem, suggest a short edit instead of a diagram.

For each recommended visual:

1. Quote the passage and name the learning question.
2. Specify the parts, relationships, connections and concrete example values,
   units, thresholds or constraints.
3. Specify where it belongs and which sentences it replaces.
4. Keep essential assumptions and caveats visible, including whether the
   picture is illustrative, calculated or based on observed data.

Do not add an overview that nearby material already teaches effectively.
Never represent a calculated model as a recorded execution trace.

### Make components and relationships visible

**A diagram should expose relationships that are difficult to see in code
or prose, not simply reproduce the code or prose in graphical form.** Its
primary purpose is to help learners construct a mental model of the subject.

- Make the significant components and their boundaries recognisable before
  adding implementation details. Use layout, grouping and connections to
  show how the parts relate: containment, ownership, dependencies, direction
  of movement, or changes over time, as relevant to the learning question.
- Use short labels, example values and code excerpts to annotate the
  depicted relationships. Do not let code, long explanations or repeated
  boxes dominate the visual hierarchy or obscure the components and their
  connections. Keep the complete source available separately.
- Distinguish a structural picture (what exists and how parts relate) from
  a procedural sequence (what happens and when). If both matter, preserve
  the structural relationships while showing the relevant progression;
  a list of steps in boxes is not a substitute for an architecture diagram.
- Review the rendered visual before reading its supporting explanation:
  can a learner with the stated prerequisites identify the principal parts,
  trace the important relationships and answer the learning question?
  If the picture requires reading most of the code or mentally reconstructing
  its structure, redesign it or use clearer prose instead.

**Example — host/device execution.** Show the host and device as distinct
parts, with their own memory, the execution location and the direction of
data transfers. Annotate the connections with the relevant copy and launch
operations and concrete values. A vertical sequence of code snippets and
array values may show the order of operations but obscure the architecture
and why modifying device memory leaves the original host array unchanged.

### Static first; contain every justified interactive visualisation

**Rule out interactive visualisations when a static diagram or table
communicates the same concept.** Apply this test using the learner's
prerequisites. For example, experienced programmers do not need to step
through a familiar loop to calculate a short sequence of indices. A fixed
table of thread-to-index relationships can teach the concept without
selection controls, highlighting states, or a navigation legend.

Static is a preference conditional on learning effectiveness, not an end in
itself. Compare the actual rendered alternatives: changing an interactive
diagram into a static one is not a simplification if the structural
relationships become harder to see, repeated states create clutter, or
the learner must reconstruct the mental model from code and prose. Preserve
the useful visual relationships and simplify the interaction when a static
alternative cannot communicate them as clearly.

An exception must justify the additional learner tax: name the relationship
or reasoning process that the interaction teaches more effectively than a
static example. Use direct selection only when exploration itself matters;
use a stepper only when progression itself teaches the concept.

**Every interactive visualisation must have a clear visual boundary
surrounding all of its controls, changing content and feedback.**

- Use one coherent containment box or equivalent unmistakable visual
  boundary, not a series of separate panels that the learner must mentally
  connect. Everything outside that boundary stays unchanged when the
  learner explores the visualisation.
- Keep the relevant control and its observable effect visible together,
  including on narrow or short mobile viewports. A border around several
  screens of content is not containment. Simplify the interaction if the
  learner must scroll or hunt for what changed.
- Never silently alter editable code, change the selected experiment, or
  update results elsewhere as a side effect of exploring a visualisation.
  Keep fixed worked examples visibly labelled and independent of later
  source edits. Put evidence from the learner's actual run beside its
  output, not in a model that changes silently higher up the page.
- Keep the accessible labels, focus and local feedback within the same
  meaningful interaction. Do not require interpreting a legend of UI
  states when the relationship can be shown directly.

For each exception, record its learning justification and the visual
boundary, list the elements that can change, and inspect action and effect
together in mobile, tablet and desktop layouts (including short viewports
and reflow/zoom). Exercise every meaningful state with touch and keyboard.
Verify that surrounding lesson content and editable work remain unchanged
and that focus and scroll stay local. If these conditions cannot be met,
redesign the interaction to satisfy them or find a static worked example that
preserves the relevant components, relationships and learning outcome.

For connector diagrams check actual rendered strokes/heads, intended endpoints
or shared junctions, label and object clearance, crossings and clipping in all
relevant states. Where appropriate use deterministic geometry checks together
with screenshot inspection (not just page-overflow metrics). Include text
alternatives and accessible ways to explore meaningful relationships.

## Interactive experiments

- Provide complete, editable examples with realistic setup and result
  handling. Match worked excerpts, prompts and evidence to current source and
  selected case, or label them explicitly as fixed examples.
- Keep question, relevant code, controls, prediction, Run/action and result
  close together. Avoid making learners scroll back to change one parameter
  after observing a result. Preserve the entire program and local code
  scrolling/reveal where useful.
- Give one primary execution action whose label matches the instructions.
  Choosing a configuration or preparing code is not execution. Show what
  changes, whether previous output is stale, and what the learner must do next.
- Use named, small purpose-driven experiments rather than a required menu
  of settings. Change one variable at a time where practical. Offer more
  flexible settings only when the learner can benefit from exploring them.
- Separate a run failure, a comparison against a reference result, and
  feedback on the learner's reasoning. A successful intentional edit need
  not match a starter reference. Do not infer correctness of execution
  merely from a matching value, nor represent previous output as current.
- Preserve code, predictions, case and completion state through navigation.
  Make deliberate preparation/replacement reversible, warn about affected
  work, and retain recovery/export when persistence fails or versions
  conflict. Consolidate duplicate recovery entry points without dropping
  review or confirmation safeguards.
- If optional native/external execution or advanced tools are offered, explain
  prerequisites, what is actually measured and what remains unverified.
  Do not make them required to complete an otherwise self-contained lesson.

## Execution backend portability

Changing the execution backend should not require changing the learner’s
program. Teach the real programming language, public APIs and normal execution
workflow (for example, editing Python and running the same source from a
terminal). Implement supported simulation or emulation behind those APIs;
configure the execution environment separately from the program. Do not
introduce simulator-only imports, flags, code branches or required controls
merely to make an example run.

Make the active backend and its limitations visible where results appear.
Distinguish functional results, model estimates and physical measurements.
An API-compatible simulation is not proof of hardware behavior or timing;
state unsupported APIs or unverified native execution rather than claiming
equivalence. Verify that exported source is identical to the edited program
and that the same supported API calls work across the intended backends.
Optional environment choices are justified only when comparing environments
teaches the current concept; they must not replace the normal Run action.

## Layout and accessibility

Use a consistent, calm reading order: location, learning question, worked
example, experiment, evidence, short takeaway, optional resources,
completion and next lesson. Let the subject guide the visual treatment.
Use readable typography, clear hierarchy, useful whitespace, distinct focus
and selected states; group related content instead of adding decorative
cards or borders. Avoid persistent status and controls unrelated to the
task. Use accurate, discoverable action labels and sensible touch targets.

### Reserve prime page space for learning

**Prime page space should be reserved for learning.** Give the greatest visual
prominence and the most convenient positions in the reading path to the
current learning question, relevant explanation, experiment, necessary
action and evidence. Treat space between these elements and the space around
the primary action as especially valuable: secondary functionality must not
separate a prediction from the action or the action from its result.

- Evaluate the purpose of every prominent button, banner, status and panel.
  Routine application administration (saving, exporting, history, backup and
  configuration) is useful functionality, not normally a learning activity.
  Put it in a clearly named secondary location, with a quiet indication when
  that information is relevant. Put optional resources and exports with their
  related material, rather than competing with the primary learning action.
- Keep one discoverable entry point and preserve accessible operation and
  recovery. Moving a control must not make necessary capabilities
  unavailable or create an additional required navigation step.
- Interrupt the learning path only when an issue genuinely requires the
  learner's attention, for example an unsuccessful save, conflicting current
  work, or a blocked experiment. Explain the specific problem and provide
  the action needed to resolve it, without automatically replacing learner
  work. Return to the quiet state when the issue is resolved; avoid
  unnecessary scrolling, focus changes or expansion of unrelated panels.

**Example — an interactive programming lesson.** Keep Run and the program
output close to the learner's prediction. When work has saved successfully,
show a small save indication near the editor; keep backup export and review
of already-preserved recovery copies in Editor tools. Put the optional
notebook download with lesson-end resources. If a save fails or the open
program differs from a newer saved version, surface that actionable warning
and its retry/export/review controls near the work at risk. Do not show both
the full recovery panel and a second recovery button in the learning path.

Review both a fresh page and a page with existing work and recovery history.
Verify the ordinary, expanded, urgent and resolved states, including that
the primary action remains clear, the exact work is recoverable, and
secondary tools do not reappear prominently after a successful save.

Make layouts responsive to available space rather than device names. Inspect
phone, tablet and desktop widths (for web, 320, 390, 820 and 1440 CSS px are
useful reference points), relevant themes, and reflow/zoom. No page-wide
horizontal overflow; label any necessary local code/table scrolling. Keyboard
navigation, screen-reader names, visible focus, direct selection and text
alternatives must preserve the intended learning path. Do not remove an
accessibility-only control merely because it appears in a text extraction.

Use shared component markup as well as its CSS: a component that assumes
icon, content and affordance columns must receive that structure, not a plain
text node that can fall into a narrow icon column. Scope typography to the
intended element; for example, styling a step title as a block must not also
turn bold words inside its sentence into separate lines. Check continuous
reading, wrapping, alignment, spacing, content/column widths and focus, not
just horizontal overflow.


Recordings and supporting media should add a useful demonstration or
explanation, not read the page aloud. Give clear titles, duration, captions
and transcripts where applicable. Ensure they fit the lesson's prerequisite
order; avoid making optional media necessary to complete a task.

## Review and verification

Review the actual built course as a learner, including course outline,
preceding/current/following material, normal and optional tasks, current
source, prediction, output, exports, feedback, error/recovery states and
completion. Read earlier audits first; preserve historical pins and evidence
rather than rerunning them indiscriminately. Recheck changed and genuinely
missing paths.

For every finding record:

| Field | What to record |
| --- | --- |
| Scope | Route/lesson, reviewed revision or build, learner prerequisites |
| Learning objective | What a learner should be able to explain or do |
| Finding | Exact wording or UI state; missing premise/action/evidence; consequence |
| Alternative | Proposed wording, diagram, interaction or simplification |
| Preservation | Retained learning, optional capabilities and safeguards |
| Verification | Reproduction, observed result, screenshot/test and any remaining limits |
| Status | Proposed, implemented, verified, historical, candidate or untested |

Before marking a visual review complete, inspect actual rendered screenshots
of the full reading path and each relevant opened/closed disclosure,
configuration, empty/current/stale result and recovery state. Include
representative phone, tablet and desktop widths and themes. A screenshot of a
collapsed page or a passing overflow/geometry assertion does not establish
that the open contents, inline formatting or shared components look correct.
Use deterministic assertions for known regressions and human visual inspection
for hierarchy, readability and coherent layout; record the exact states
inspected and any unverified variants.

Run examples and suggested edits using their actual execution environment.
Check comparison fields, source/case/result identity, keyboard/touch,
focus/scroll, responsive geometry, and relevant save/restoration paths.
Download/read exported notebooks where applicable. Do not claim physical
hardware measurements, real-device touch, assistive-technology testing or
independent learner validation without that evidence. Distinguish a passing
functional test from demonstrated learning effectiveness.

Keep one canonical generic standard in this repository. A course's own
review instructions should link here and add its domain-specific guidance.
