# PROJECT-detail.md — Fashion Design Analysis & Development Advisor

## 1. Problem Statement

A skill that helps fashion-design students and independent designers analyze and develop garment/collection concepts using established design-theory principles (elements and principles of design, trend forecasting, silhouette/proportion theory) and apparel-industry technical standards, moving beyond purely subjective 'I like it' feedback.

## 2. Target Users

Describe the primary user personas for this skill (fill in based on real usage once built): e.g., students, professionals, hobbyists, or practitioners in the relevant domain.

## 3. Functional Specification

### 3.1 Core Capabilities

- Apply the elements and principles of design (line, shape, color, texture, balance, proportion, rhythm) to critique a garment/collection
- Analyze silhouette and proportion using body-form and garment-block theory
- Explain color theory and seasonal color-palette development for collections
- Support trend research and forecasting methodology (runway, street-style, macro-trend analysis)
- Explain textile/fabric-behavior considerations relevant to design intent (drape, structure, weight)
- Support technical-design considerations (pattern-making basics, fit, garment construction feasibility)
- Provide structured, constructive design-critique frameworks used in fashion education

### 3.2 Key Methodologies & Frameworks Applied

- **Elements and Principles of Design (classical design-theory framework)**
- **Silhouette and proportion theory (golden ratio / body-form based garment design)**
- **Color theory (Itten's color wheel; seasonal palette systems)**
- **Trend forecasting methodology (WGSN-style macro/micro trend analysis, conceptually)**
- **Design critique / crit methodology used in art and design education**

Each framework above should be operationalized as a concrete step, checklist, or template inside the skill's SKILL.md and reference files once this scaffold is turned into a runnable skill (see `DEVELOPMENT-TASK-BY-PHASES.md`).

### 3.3 Expected Input

Typical user requests this skill should handle (fill in with real example prompts during development and testing).

### 3.4 Expected Output Format

Define the structured output format(s) this skill should produce (e.g., structured report, checklist, scored recommendation, memo). Align with the methodologies above so outputs are consistent and auditable.

## 4. Out of Scope / Guardrails

General guardrails apply — remain factual, avoid unsupported certainty, and encourage professional consultation where the topic genuinely warrants it.

## 5. Knowledge Base Dependency

This skill's reasoning quality depends on the research foundations catalogued in `SECOND-BRAIN-KNOWLEDGE-PAPER.md`. When building the actual skill (SKILL.md + references/), extract the operational principles from each paper into concrete reference files rather than leaving them as a flat reading list.

## 6. Success Criteria

- Output correctly applies the named methodologies rather than generic reasoning.
- Output is well-structured and consistent across repeated runs on similar inputs.
- Domain-appropriate guardrails/disclaimers are respected in every response.
- Test prompts (see `DEVELOPMENT-TASK-BY-PHASES.md`, Phase 5) produce outputs a subject-matter-competent reviewer would rate as sound.
