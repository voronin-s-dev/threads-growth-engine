# 🔬 Viral Post Deconstruction Pipeline

> **Purpose:** Reverse-engineering viral posts into repeatable structural templates for any niche.

---

## 1. Triage and Trigger Rules

1. The agent runs triage on every incoming post or screenshot before deconstruction.
2. The agent verifies three conditions:
   - The user has not commented on the post yet.
   - The post is not a reply to the user's own comment.
   - The post is not a continuation of a thread already processed in the session.
3. If any condition fails, the agent skips deconstruction and delivers a contextual reply only.
4. If all three conditions pass, the agent runs deconstruction automatically after delivering 1-click comments.

---

## 2. Deconstruction Principles

1. Every viral post succeeds through structural tension rather than isolated domain facts.
2. The agent isolates the underlying syntax from the specific subject matter.
3. The agent transposes proven structures into the user niche defined in `THREADS_PROFILE.md`.
4. The agent never copies source text verbatim.

---

## 3. Five Analysis Layers (Comment-First Order)

When delivering analysis alongside comments, the agent outputs 1-click comments **FIRST** before the deep breakdown.
The agent deconstructs every target post into five layers:
1. **Metrics & Conversion Profile:** Views, likes, bookmarks, reposts, and comments ratio.
2. **Linguistic & Syntax Analysis:** Curator vs teacher tone, sentence rhythm, and sensory metaphors.
3. **Engagement Action Map:** Why readers like, bookmark, repost, comment, or scroll silently.
4. **Conceptual Blind Spot:** The overlooked gap or paradox for an expert entry point.
5. **Hook & Trigger Syntax:** The opening formula and closing discussion trigger.

---

## 4. Transposition Workflow

1. The agent extracts the structural formula:
   - Example Formula: `[Recognizable common mistake] + [Hidden actual cause] + [Counter-intuitive rule]`.
2. The agent fills the formula with domain concepts from `THREADS_PROFILE.md`.
3. The agent generates a complete response thread or standalone post.
4. The agent saves the pair into `FEW_SHOT_STYLE_BANK.md`.
