# Claude Skills Library Index, 2026-11-02, 134 SKILL.md files

Router rule: pick at most 11 per task, winner only on a clash.
Great, tested: karpathy-guidelines, test-driven-development,
frontend-design, design-loop, waza-check, context-budget,
coding-standards, rea, darren-labs-router, darren-labs-verify.
Good, installed but untested: all other files below, until a
real task test passes.

## Coding and testing
Superpowers sub-skills, ECC testing and patterns for python,
typescript, golang, rust, kotlin, cpp, csharp, fsharp, dart,
flutter, react, react-testing, vue, vite, rails, django, laravel,
springboot, quarkus, nestjs, nuxt4, dotnet, jpa, mybatis, prisma,
postgres, redis, mysql.

## Design and video
frontend-design, design-loop, frontend-a11y, accessibility,
frontend-design-direction, frontend-slides, design-system,
manim-video, motion-foundations, motion-advanced, motion-patterns,
blender-motion-state-inspection, remotion-video-creation,
video-editing, tasteforge-video.

## Review and security
waza-check, waza-health, waza-hunt, security-review, security-scan,
security-bounty-hunter, django-security, laravel-security,
springboot-security, quarkus-security, perl-security,
agent-security-hardening, mcp-dependency-review.

## Architecture, deploy, docs
context-budget, coding-standards, architecture-decision-records,
agent-architecture-audit, kubernetes-patterns, docker-patterns,
deployment-patterns, git-workflow, github-ops, docs-governance,
living-docs-governance, documentation-lookup, delivery-gate.

## Own, Darren Labs
darren-labs-router, darren-labs-verify, morluto-rea.
Upstream skills keep their original credit and license.

Upstream skills are indexed only — skill bodies are not copied here, per the repo's rule. Star counts from the GitHub API, 2026-12-07, unless noted. Status: Good (installed but untested) until a real task test passes.

## New additions, 2026-12-07 — from the Li reel + trending on GitHub

### Design — the anti-slop set
- Hallmark — https://github.com/Nutlope/hallmark — 67,680 stars — anti-AI-slop
  design skill for Claude Code / Cursor / Codex, 50+ premium themes. Only
  Nutlope's repo is the original; many 0-star copies exist.
- Impeccable — https://github.com/pbakaus/impeccable — 122,895 stars — design
  vocabulary for coding agents: steer with polish, review with critique/audit,
  catch AI slop before it ships. By Paul Bakaus (ex-Google), Apache-2.0.
- taste-skill — https://github.com/Leonxlnx/taste-skill — 126,324 stars —
  gives agents taste: art direction, reference images, browser check instead
  of generic AI pages.
- ui-ux-pro-max-skill — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
  — 159,818 stars — design intelligence for professional UI/UX across
  platforms. Install: `npx skills add nextlevelbuilder/ui-ux-pro-max-skill`.
  Overlaps existing frontend-design — complementary, not a replacement.
- Unslop — https://github.com/heydamir/unslop — 26,848 stars — turns
  vibecoded, AI-looking UI into a designed interface; audits a finished
  project and rebuilds each screen in nine steps. Mixed user reports — test
  on a copy first.
- Astryx — https://github.com/meta/astryx — ~14,000 stars (secondary source,
  not API-checked) — Meta's open-source design system, 150+ components,
  React-only, MIT. NOT a Claude skill — a component library. Install:
  `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`.
- Hairline — https://github.com/lucasmarkes/hairline — 33 isometric line
  figures + `hairline-create` skill following ten design rules. Install:
  `npx skills add lucasmarkes/hairline`, then `/hairline-create <idea>`.
  Stars not API-checked.
- Anatomy — https://github.com/wheresryan22/anatomy — 30,610 stars — turns a
  hard idea into a detailed, interactive isometric illustration of a real
  machine/system (SVG, optional WebGL). MIT. Install:
  `npx skills add wheresryan22/anatomy -g`.
- MotionSites claude-skill — https://github.com/Motionsites-AI/claude-skill
  — 2,903 stars — build award-level, cinematic landing pages. Official
  MotionSites repo (already studied from the Refero reel).
- 21st.dev MCP — https://github.com/21st-dev/magic-mcp — 6,862 stars —
  search 10,000+ premium React/Tailwind components. Setup at 21st.dev/mcp.
  "Free" claim disputed in reel comments — check pricing first.

### Engineering workflow / code quality
- Superpowers — https://github.com/obra/superpowers — 333,756 stars — full
  agentic dev methodology: brainstorm, plan, TDD, review, subagent-driven.
  MIT. Note: several of its individual skills (systematic-debugging,
  test-driven-development, executing-plans, subagent-driven-development)
  are already in the library — adding the repo completes the set.
- mattpocock/skills — https://github.com/mattpocock/skills — 341,072 stars —
  small composable engineering skills incl. grill-me (interviews you about
  a plan) and git-guardrails (blocks dangerous git commands). MIT.
- Ponytail — https://github.com/DietrichGebert/ponytail — 205,824 stars —
  makes the agent think like the laziest senior dev: the best code is the
  code never written (YAGNI).
- Anthropic official skills — https://github.com/anthropics/skills —
  205,050 stars — Anthropic's own reference set: skill-creator, doc skills
  (docx/xlsx/pptx/pdf), webapp-testing, mcp-builder, canvas-design,
  algorithmic-art. Note: frontend-design from this repo is already in the
  library — skip that one, take skill-creator, webapp-testing, mcp-builder.
- addyosmani/agent-skills — https://github.com/addyosmani/agent-skills —
  123,013 stars — production-grade engineering skills for AI coding agents.
  By Addy Osmani (Google Chrome). Verify install command against the README.

### Memory / context
- claude-mem — https://github.com/thedotmack/claude-mem — 121,978 stars —
  persistent memory across sessions: captures what the agent does, compresses
  it, injects relevant context back. Apache-2.0. Works with Claude Code,
  Codex, Gemini, Hermes, OpenCode.

### Code understanding / diagrams
- Graphify — https://github.com/Graphify-Labs/graphify — 157,719 stars —
  turns any codebase (+docs, SQL, PDFs) into a queryable knowledge graph;
  local deterministic AST parsing, no vector store.
- Archify — https://github.com/tt-a1i/archify — 104,360 stars — turns any
  idea/plan/codebase into an interactive diagram (10 types), architecture
  diagnosis, PR walkthroughs.

### Video / reels
- claude-animated-shorts — https://github.com/mromidev/claude-animated-shorts
  — 6,383 stars — viral animated story shorts (2D characters in a 3D world)
  with three.js + Remotion. Closest skill to the talking-cat / Cicada work.
- claude-animation-skills — https://github.com/artemnovitckii/claude-animation-skills
  — 2,093 stars — 11 skills for animations with no footage: low-poly, voxel,
  3D cartoon explainer, Kurzgesagt-style space, line art, 3D map route.
  Builds on HyperFrames like the existing video-edit skill.

### Deliberately NOT added
- ECC (affaan-m/ECC, ~317k stars) — biggest trending harness, but it is a
  whole agent harness with hooks that run code on the machine. Review its
  hooks/scripts before installing.
- Already in the library: karpathy-guidelines, security-audit, video-edit,
  frontend-design — not re-added.
- Copycat risk: Hallmark and Unslop both have many 0-star forks/copies —
  only the exact repos above are the originals.
