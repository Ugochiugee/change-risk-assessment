# Change Risk Assessment: Digital Dispute Intake with AI Triage

> *Greenfield Bank is a fictional organization. All data, processes and scenarios in this project are simulated.*

## Scenario

Greenfield Bank is moving credit card dispute intake from phone calls to an in-app form. An AI model reads each client's description, classifies the dispute type (fraud, merchant issue, billing error) and routes it to a team. Phone stays open for complex cases. Launch is planned in 3 months.

This project assesses the operational risks of that change and gives a readiness opinion before launch, the way an Operations Risk & Controls team would.

## What's inside

| File | What it is |
|---|---|
| `Greenfield_Change_Risk_Register.xlsx` | Risk register (6 risks, likelihood x impact, inherent and residual ratings, controls, owners), rating matrix, and control impact assessment |
| `Greenfield_Process_Map.png` | Current state (phone) vs future state (app + AI), with controls, launch conditions and the gap marked |
| `Greenfield_Readiness_Memo.pdf` | One-page risk opinion for a change governance forum |

## Approach

1. Mapped the current phone process and identified the controls hidden inside agent activities
2. Identified what could fail when those activities move to an app and AI
3. Rated each risk (likelihood x impact) before and after controls, using a defined matrix
4. Assessed each existing control as retired, modified, new or a gap, based on its control objective
5. Gave a readiness opinion with testable launch conditions

## Key findings

- **Opinion: Go with conditions**
- **Top risk:** automatic provisional credit issued with no human checkpoint, enabling first-party fraud
- **Gap:** the agent's informal fraud review at intake has no designed replacement
- **Key design choice:** ask "Do you recognize this transaction?" before AI triage, so fraud cases are routed by a fixed rule rather than a model prediction
- **Risk that decreases:** client communication becomes more consistent in the app

## Launch conditions

1. Fraud monitoring confirmed, with test evidence, to cover all digital disputes
2. Risk-based human review of automatic provisional credit live and tested

## Concepts applied

Inherent vs residual risk, likelihood x impact rating, preventive / detective / directive / corrective controls, control objectives, control impact assessment, change readiness opinions, AI triage risks (misclassification, confidence thresholds, human-in-the-loop), and consumer protection expectations (FCAC Financial Consumer Protection Framework).

## About me

Ugochi Igwegbe, CISA. Five years handling cases at CIBC, now focused on operational risk, controls and AI governance. This project draws on what I saw first-hand about the checks agents perform during a dispute call that are easy to lose in a digital redesign.
