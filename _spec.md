# Shared Spec — Daily Study HTML Documents
Claude Certified Architect – Foundations · 10-Day Study Plan

Every day file (`day-01.html` … `day-10.html`) MUST follow this spec so the set feels like one product.

## Hard requirements
- Single, fully self-contained HTML5 file. No external fonts, CSS, JS, or images. Inline CSS + vanilla JS only.
- All content in English, neutral professional tone.
- Opens standalone in a browser (file://). No console errors.
- RESTRUCTURE the source material for learning. Never paste long passages verbatim. Use: concept → why it matters → how it appears on the exam → trap to avoid.

## Page structure (in order)
1. **Header bar**: "Claude Certified Architect – Foundations", "Day N of 10 — {Title}", estimated study time badge, exam-domain tags (e.g. "Domain 1 · 27%").
2. **Progress strip**: 10 small segments, days 1..N filled.
3. **Learning objectives**: 4–7 bullets, action verbs ("Decide when…", "Diagnose…").
4. **Content sections** (the core): each with heading, explanation, and at least one visual aid (table, CSS/SVG diagram, decision matrix, or annotated code block) when it aids understanding. Use:
   - `.callout.tip` boxes labeled **EXAM TIP** for high-yield facts.
   - `.callout.trap` boxes labeled **COMMON TRAP** for distractor patterns.
   - Comparison tables for any "X vs Y" concept.
   - Inline SVG or CSS box-and-arrow diagrams for flows/architectures (agent loop, hub-and-spoke, hierarchies). Keep SVGs simple, legible, with text labels.
5. **Key facts box**: a compact "memorize these" list (numbers, flags, file paths, defaults).
6. **Flashcards**: 10–16 Q→A using `<details><summary>Question</summary><div>Answer</div></details>` styled as cards.
7. **Self-quiz**: multiple-choice questions in exam style (1 correct of 4), radio inputs, a "Check answers" button that scores and reveals a per-question explanation (why correct AND why each distractor fails when relevant). Use the JS pattern below.
8. **Footer nav**: links to `day-0{N-1}.html` and `day-0{N+1}.html` (omit if out of range) + "Day N of 10".

## Visual identity (use these exact values)
```css
:root{
  --bg:#f7f5f2; --surface:#ffffff; --ink:#1f2430; --muted:#6b7280;
  --accent:#c15f3c; --accent-soft:#f6e3da; --ok:#2e7d52; --warn:#b45309;
  --danger:#b3403a; --code-bg:#23272e; --border:#e5e0d8;
}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  background:var(--bg);color:var(--ink);line-height:1.6;margin:0}
.wrap{max-width:880px;margin:0 auto;padding:24px 20px 64px}
.card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:20px 24px;margin:18px 0}
code,pre{font-family:ui-monospace,SFMono-Regular,Menlo,monospace}
pre{background:var(--code-bg);color:#e6e6e6;border-radius:10px;padding:14px 16px;overflow-x:auto;font-size:.88rem}
table{border-collapse:collapse;width:100%;margin:14px 0;font-size:.93rem}
th{background:var(--accent-soft);text-align:left}
th,td{border:1px solid var(--border);padding:8px 12px;vertical-align:top}
.callout{border-left:4px solid;border-radius:8px;padding:12px 16px;margin:14px 0}
.callout.tip{border-color:var(--ok);background:#edf6f0}
.callout.trap{border-color:var(--danger);background:#faeeed}
.badge{display:inline-block;background:var(--accent-soft);color:var(--accent);
  border-radius:999px;padding:2px 12px;font-size:.8rem;font-weight:600;margin-right:6px}
details.flash{background:var(--surface);border:1px solid var(--border);border-radius:10px;
  padding:12px 16px;margin:10px 0}
details.flash summary{cursor:pointer;font-weight:600}
```
Header bar: full-width dark band `background:#23272e;color:#fff` with the accent color used for the day number. Keep print-reasonable (no fixed positioning required).

## Self-quiz JS pattern (adapt freely, keep behavior)
- Each question: `<fieldset class="q" data-answer="b">` with radios named `q1..qN`, plus a hidden `<div class="expl">` explanation.
- One "Check answers" button: marks each question correct/incorrect (green/red border), reveals all explanations, shows "Score: X / N" and a short verdict (≥80% "exam-ready for this topic").
- No libraries; ~30 lines of JS is enough.

## Pedagogy rules
- Equal weight to WHY an answer is right and WHY distractors are wrong — this exam is distractor-driven.
- Prefer decision tables ("Situation → Correct mechanism") over prose.
- Recurring exam logic to reinforce wherever relevant: root cause > workaround; deterministic (hooks/code) > probabilistic (prompts) for critical rules; lowest-effort fix first (descriptions before classifiers); least privilege for tools; structured errors > generic; explicit context passing to subagents.
- Cite source anchors lightly (e.g. "Guide Ch. 3.5") — no URLs needed.
