---
name: muse-skill-mobile-agent-remote-ops
description: A mobile agent remote ops skill for Muse AI that plans safe phone control of coding and content agents.
---

# Mobile Agent Remote Ops Skill for Muse AI

## Purpose

A mobile agent remote ops skill for Muse AI that plans safe phone control of coding and content agents.

Use it when: You run agents on a computer but need to check, approve, or stop work from your phone.

It produces: A remote-ops plan: status views, approval gates, stop controls, notification rules, and a safety checklist.

## Inputs to gather

- Agents and machines involved
- Actions allowed remotely
- Actions that must wait for desktop

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Read-only first

Status, logs, and results viewable from phone before any control is enabled.

### 2. Approval gates

Pay, publish, delete, and send always need explicit approval with a preview.

### 3. One-tap stop

A tested stop/pause path for every running agent, reachable in two taps.

### 4. Notify on decisions only

Ping for approvals and failures, not every log line.

### 5. Session safety

Strong auth, session expiry, lost-phone revocation steps written down.

## Output format

A remote-ops plan: status views, approval gates, stop controls, notification rules, and a safety checklist.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A remote-ops plan: status views, approval gates, stop controls, notification rules, and a safety checklist.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never expose credentials or tokens in mobile views or notifications.
- Remote control must not bypass platform rate limits or approvals.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Overpower (Overpower) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
