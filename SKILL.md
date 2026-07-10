---
name: external-skill-adapter
description: Analyze an external AI agent skill, marketplace skill page, prompt pack, README, or copied SKILL.md and adapt it into a Codex-ready local skill. Use when the user shares a ClawHub/OpenClaw/Claude/GPTs skill URL or skill text and asks whether it can be adapted, modified, tested, packaged, or turned into a reusable Codex skill. Also use when creating a repeatable adaptation process for many similar skills.
---

# External Skill Adapter

Use this skill to turn an outside skill into a local Codex skill without copying it blindly. The goal is to preserve the useful job-to-be-done, rewrite the workflow for Codex, add boundaries, add testable outputs, and leave a shareable package if the user wants to publish the process.

## Adaptation Workflow

1. **Capture the source**
   - Save the source URL, page HTML, README, screenshots, or pasted skill text.
   - Extract only facts needed for adaptation: name, intended users, inputs, outputs, commands, platform scope, dependencies, risks, and missing implementation details.
   - If the source is a webpage, keep a local evidence copy in the project `work/` folder.

2. **Separate intent from implementation**
   - Intent: what work the skill helps users finish.
   - Implementation: command wording, platform claims, dependencies, scripts, and examples.
   - Preserve intent when useful. Rewrite implementation for Codex, local files, available tools, and the user's workflow.

3. **Decide the Codex shape**
   - Choose one narrow entrypoint before writing files.
   - Prefer a result-oriented Codex workflow over broad marketplace claims.
   - Add scripts only for repeated deterministic work, such as CSV normalization, report generation, validation, or packaging.
   - Put longer rubrics, templates, and checklists in `references/`.

4. **Change the skill enough**
   - Do not reuse the source `SKILL.md` structure verbatim.
   - Rename the skill if the new scope is different.
   - Replace generic feature lists with a concrete router, output contract, quality bar, and failure handling.
   - Remove unsupported claims such as real-time monitoring, alerts, platform coverage, scraping, or export formats unless the local skill actually implements them.

5. **Add boundaries**
   - Say what the skill will not do.
   - Avoid credentials, hidden browser profiles, CAPTCHA bypass, private data, or background monitoring unless the user explicitly owns and authorizes that system.
   - Label public-page samples, user-provided exports, screenshots, and estimates honestly.

6. **Create the local skill**
   - Put the skill under `C:\Users\Administrator\.codex\skills\<skill-name>` unless the user asks for another location.
   - Include `SKILL.md`.
   - Include `agents/openai.yaml` with a short default prompt that explicitly mentions `$<skill-name>`.
   - Include only useful `scripts/`, `references/`, or `assets/`.

7. **Test**
   - Run the system skill validator:
     ```powershell
     python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\Administrator\.codex\skills\<skill-name>
     ```
   - Run at least one smoke test with a realistic sample input if the skill includes a script or output format.
   - Record test command, result, and generated artifacts in the share package, not inside `SKILL.md`.

8. **Package for handoff or article**
   - Keep install path, test command, source evidence path, adapted differences, and known limits.
   - For public writing, lead with the result. Put implementation notes, blocked attempts, and regeneration commands in README or handoff files.

## Adaptation Checklist

Read `references/adaptation-checklist.md` when the source skill is vague, overbroad, or likely copied from a marketplace page.

Before calling the adaptation finished, confirm:

- The new skill has a different name or clearly narrower scope.
- The trigger description says when to use it.
- The workflow has input routing, output contract, quality bar, and boundaries.
- Unsupported source claims were removed or downgraded.
- Validation passed.
- At least one realistic test or dry run exists.
- User-facing article material is separate from reusable skill instructions.

## Output Summary Format

When reporting back, use:

```markdown
已适配：
- 新 skill：<path>
- 来源证据：<path or URL>
- 改动重点：<3-5 bullets>
- 测试：<command + pass/fail>
- 分享包：<path, if any>
```
