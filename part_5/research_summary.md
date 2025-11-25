# Developer Archetypes & LLM Steering Techniques - Research Summary

This document compiles research on developer personality types, coding styles, and how they map to the five LLM steering techniques from this series.

## The Five Steering Techniques (Recap)

1. **Blueprints** - Spec-driven, upfront planning before coding
2. **Model Home** - Providing examples to mimic/copy
3. **Inspector** - External validation (tests, checks) that must pass
4. **Site Manager** - Real-time oversight and course correction
5. **Apprentice** - AI asks questions when uncertain

---

## Developer Archetypes & Their Natural Techniques

### The Architect (INTJ/ISTJ Tendencies)
**Characteristics:**
- Strategic, methodical, long-term thinkers
- Prefer structured approaches with clear roadmaps
- Focus on scalable, maintainable systems
- "Take 10 steps back before solving a problem"
- High conscientiousness, detail-oriented

**Natural Steering Techniques:**
- **PRIMARY: Blueprints** - They naturally write specs and plan architecture upfront
- **PRIMARY: Model Home** - They establish patterns and expect consistency
- **SECONDARY: Inspector** - They value automated validation for quality assurance

**Why it works:** Architects want to make all major decisions in English first, then have the AI translate. They're uncomfortable with the AI making architectural choices.

**Methodology Preference:** Waterfall, structured Agile with detailed planning phases

---

### The Cowboy (ENTP/ESTP Tendencies)
**Characteristics:**
- Fast-paced, action-oriented, "dive in and fix" mentality
- Thrive on rapid iteration and experimentation
- Prioritize speed to market over perfection
- Comfortable with "spaghetti code" if it ships fast
- High openness to experience, adaptable

**Natural Steering Techniques:**
- **PRIMARY: Site Manager** - They want to watch code generate and steer in real-time
- **SECONDARY: Apprentice** - They're comfortable with back-and-forth dialogue

**Why it works:** Cowboys don't want to write specs—they want to see results immediately and course-correct on the fly. Tools like Cursor Composer are perfect for this style.

**Methodology Preference:** Agile, exploratory programming, rapid prototyping

---

### The Scientist (INTP Tendencies)
**Characteristics:**
- Logical, analytical, data-driven
- Trust objective validation over intuition
- Focus on elegant, efficient solutions
- "If the test passes, it's good"
- Outcome-driven, not process-driven

**Natural Steering Techniques:**
- **PRIMARY: Inspector** - They set up automated tests and let the AI iterate until green
- **SECONDARY: Blueprints** - They may spec the test cases and success criteria upfront

**Why it works:** Scientists care about outcomes, not how the AI gets there. They define success criteria objectively and let the AI figure out the implementation.

**Methodology Preference:** Test-Driven Development (TDD), Agile with strong testing culture

---

### The Collaborator (ENFJ/ENFP Tendencies)
**Characteristics:**
- See AI as a team member, not a tool
- Value communication and clarity
- Prefer dialogue over monologue
- Focus on user experience and readability
- High empathy, relationship-oriented

**Natural Steering Techniques:**
- **PRIMARY: Apprentice** - They explicitly want the AI to ask clarifying questions
- **SECONDARY: Model Home** - They provide examples to ensure shared understanding
- **SECONDARY: Site Manager** - They may engage in real-time collaboration

**Why it works:** Collaborators would rather answer five questions than fix ten silent mistakes. They want a conversational partnership with the AI.

**Methodology Preference:** Agile with strong pair programming culture, collaborative workflows

---

## MBTI & Big Five Correlations

### Key Personality Traits That Influence Technique Preference:

**Judging (J) vs. Perceiving (P):**
- **J types** → Blueprints, Inspector (structured, planned)
- **P types** → Site Manager, Apprentice (flexible, adaptive)

**Sensing (S) vs. Intuition (N):**
- **S types** → Model Home, Inspector (practical, concrete examples)
- **N types** → Blueprints, Apprentice (abstract concepts, dialogue)

**Thinking (T) vs. Feeling (F):**
- **T types** → Inspector (objective validation)
- **F types** → Apprentice, Site Manager (collaborative, communicative)

**Introversion (I) vs. Extraversion (E):**
- **I types** → Blueprints, Inspector (independent, upfront planning)
- **E types** → Site Manager, Apprentice (interactive, real-time)

**Big Five - Conscientiousness:**
- **High** → Blueprints, Inspector (quality, maintainability)
- **Low** → Site Manager, Cowboy approach (speed over perfection)

**Big Five - Openness to Experience:**
- **High** → Apprentice, Site Manager (experimentation, exploration)
- **Low** → Blueprints, Model Home (established patterns)

---

## Usage Pattern Insights from Research

### What the Data Shows:

1. **Younger/Less Experienced Developers:**
   - More likely to use AI assistants consistently
   - Tend toward Site Manager and Apprentice techniques
   - Prefer real-time interaction and learning

2. **Senior Developers:**
   - More selective about AI usage
   - Gravitate toward Blueprints and Inspector
   - Want control over architecture and validation

3. **Productivity Patterns:**
   - Developers using AI complete 26% more tasks on average
   - 38.4% increase in code compilation frequency (faster iteration)
   - Shift from writing code to reviewing/steering code

4. **Language Preferences:**
   - Typed languages (TypeScript, Java) → Better AI results → More Inspector usage
   - Dynamic languages (Python, Ruby) → More Site Manager oversight needed

---

## Anti-Patterns: Mismatched Techniques

### When Techniques Don't Match Your Style:

**Architect using Site Manager:**
- Feels chaotic and stressful
- Forced to make architectural decisions in real-time
- Results in technical debt

**Cowboy forced to write Blueprints:**
- Slows down their natural flow
- Specs become outdated as they iterate
- Frustrating and counterproductive

**Scientist without Inspector:**
- No objective validation
- Forced to trust subjective judgment
- Anxiety about code quality

**Collaborator with pure Inspector:**
- Feels impersonal and mechanical
- Misses the dialogue and shared understanding
- Less satisfying development experience

---

## Hybrid Approaches

Most developers aren't pure archetypes. Common combinations:

**Architect + Scientist:**
- Blueprints upfront + Inspector for validation
- Spec-driven with automated quality gates

**Cowboy + Collaborator:**
- Site Manager for rapid iteration + Apprentice for clarification
- Fast but communicative

**Scientist + Collaborator:**
- Inspector for validation + Apprentice for edge cases
- Test-driven with dialogue

---

## Recommendations for Teams

1. **Recognize diversity:** Different developers on your team will naturally gravitate to different techniques
2. **Don't force uniformity:** Let Architects write specs, let Cowboys use Composer
3. **Establish guardrails:** Use Inspector techniques as team-wide quality gates regardless of individual style
4. **Document patterns:** Use Model Home technique to establish team conventions
5. **Encourage self-awareness:** Help developers identify their natural style and optimize for it

---

## Sources & Further Reading

- Developer personality types and coding preferences (MBTI correlations)
- Software engineer archetypes (Architect, Cowboy, Craftsman, etc.)
- AI coding assistant usage patterns and adoption demographics
- Test-Driven Development and personality correlations
- Agile vs. Waterfall methodology preferences by personality type

---

## Key Takeaway

**The best AI-assisted developers don't just know the techniques—they know themselves.**

Understanding your natural coding style allows you to:
1. Choose techniques that feel effortless rather than forced
2. Recognize when you're fighting against your instincts
3. Communicate your preferences to teammates
4. Build workflows that amplify your strengths

The goal isn't to use all five techniques equally—it's to use the right techniques for *your* brain.
