# MedFlow AI — MVP brief

## Purpose

Build a clinician-supervised assistant that reduces documentation effort by
turning a consultation into reviewable clinical documentation and proposed
follow-up actions. This is a prototype, not an autonomous clinical decision
system.

## First demonstrable workflow

1. Create a consultation session and make its recording/authorisation state
   explicit.
2. Capture or upload approved test audio, then produce an inspectable
   transcript. Keep transcription separate from clinical interpretation.
3. Extract structured clinical information and candidate actions from the
   transcript. Preserve uncertainty and source references; distinguish
   proposed actions from confirmed decisions.
4. Generate a draft note and show it alongside the transcript and actions.
5. Let the clinician edit the note, accept or reject proposed actions, and
   explicitly approve the result.
6. Export only the reviewed version, initially as a simple text or JSON output.

The initial demonstration should use simulated consultations until the team has
approved the governance and safeguards for any real health data. English and
French are target languages to evaluate, not a claim of validated performance.
Start with one repeatable consultation scenario and one agreed note template.

## Scope boundary

**In the MVP:** session state, audio-to-transcript processing, structured
clinical extraction, draft note generation, follow-up/referral suggestions,
an explicit workflow state machine, bounded agentic orchestration, clinician
review and approval, simple export, and basic operational status and error
reporting.

**Not in the MVP:** autonomous diagnosis or treatment, prescribing, sending
referrals or messages, writing to a real EHR, full patient-history retrieval,
multi-hospital deployment, or a live continuously updated report. Diarisation
and live transcription are optional only if they can be added without
jeopardising the core workflow.

## Architecture direction

Use a **modular monolith**: one backend and one frontend, with clear contracts
between components. The MVP includes both an explicit state machine and
bounded agentic behavior. The state machine is the source of truth for session
states, allowed transitions, retries, and failures. Agents may reason over
available context and request approved tools or workflow steps, but only
within those state-defined boundaries. Start with a small number of focused
agents; do not build an open-ended agent swarm.

- **API and services** own session operations and application-level actions.
- **Orchestrator/state machine** controls workflow order, allowed agent/tool
  calls, state transitions, retries, and visible failures.
- **Tools** perform concrete operations such as transcription, extraction,
  validation, and export.
- **AI components/agents** handle bounded reasoning and propose structured
  results; they cannot approve notes or directly perform external actions.
- **Integrations** adapt replaceable speech and language-model providers.
- **Schemas** define versioned, provider-neutral contracts for transcripts,
  clinical facts, draft notes, candidate actions, and review state.
- **Frontend** presents recording status, transcript, draft, uncertainty, and
  review controls.

Keep the ASR and language-model choices open until they are compared on the
same test set for quality, clinically significant errors, latency, cost, and
privacy constraints. SQLite and FastAPI/React are reasonable prototype
candidates, not final deployment decisions.

## Safety and evaluation

- Generated content stays a draft until a clinician explicitly approves it.
- Do not invent missing information; leave unknowns blank or mark uncertainty.
- Keep proposed actions separate from confirmed decisions and require human
  acceptance.
- Use simulated data until real-data use has appropriate institutional review,
  access controls, retention/deletion rules, and privacy safeguards.
- Avoid placing clinical content in general application logs.
- Evaluate transcription quality and clinically significant errors, note
  factuality, end-to-end time, and clinician usability/trust. State the tested
  languages, scenarios, and limitations; do not imply clinical validation.

## Current state and decisions to make

The repository currently contains directory placeholders, not an implemented
end-to-end application. The first implementation milestone is the simulated
consultation workflow above, including the state machine and bounded agentic
orchestration, with typed contracts and tests before optional integrations.

The team still needs to choose the demonstration scenario, note template,
audio capture mode, ASR/LLM providers, storage and retention policy, and
evaluation protocol. Treat these as open decisions and record them when
validated.
