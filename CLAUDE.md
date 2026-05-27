# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a comprehensive educational course on **Design Patterns in Python**, covering GoF (Gang of Four) patterns and their Pythonic implementations.

### Purpose
- Teach design patterns from theory to practice
- Provide clear explanations in French
- Include practical exercises and examples
- Focus on idiomatic Python implementations

## Repository Structure

The course is organized sequentially through markdown files:

| File | Purpose |
|------|---------|
| **A-introduction.md** | Foundation: definition, history, importance, SOLID principles |
| **B-Classification.md** | Categorize patterns (Creational, Structural, Behavioral) |
| **C-tableau.md** | Summary table of all main patterns |
| **D-detail.md** | Detailed explanation of each pattern with theory & UML |
| **E-focus.md** | Deep dives on major patterns with Python examples |
| **F-pythonic.md** | Pythonic idioms: decorators, context managers, generators |
| **G-conclusion.md** | Integration strategies and real-world considerations |
| **H-quiz.md** | Self-assessment questions |
| **I-Exercices.md** | Practical exercises with specifications |
| **@-plan.md** | Course outline and structure |

## Key Content Principles

### Writing Style & Standards
- Write in **French** (consistent with existing content)
- Follow **PEP 8** for all Python code examples
- Use **type hints** in code examples (PEP 484)
- Include **docstrings** for clarity
- Provide **concrete examples** for each pattern
- Compare patterns to clarify distinctions

### Code Quality in Examples
- All Python examples should be **runnable** without external dependencies (stdlib only)
- Use clear variable names and simple logic
- Include both basic and advanced implementations where relevant
- Avoid over-engineering; show idiomatic Python solutions
- Include context managers, decorators, and generators where appropriate

### Exercise Structure (I-Exercices.md)
Each exercise should include:
1. **Objectif** – clear learning goal
2. **Tâches** – specific implementation requirements
3. **Contraintes** – constraints and considerations
4. **Critères de réussite** – measurable success criteria
5. **Bonus** – optional extensions

Exercises focus on a **library management system** (consistent theme across exercises).

## Common Development Tasks

### Adding a New Pattern Section
1. Write the pattern explanation in **D-detail.md** (if not already present)
2. Add a focus section in **E-focus.md** with Python examples
3. Include an exercise in **I-Exercices.md** with library system context
4. Ensure the pattern is referenced in **C-tableau.md**

### Improving Existing Content
- Update theory sections while maintaining the progression
- Enhance Python examples with better idioms
- Clarify relationships between patterns
- Test all code examples mentally (no external tools available)

### Verifying Content Completeness
- Check that all patterns in C-tableau.md are explained in D-detail.md
- Ensure E-focus.md covers the most important patterns (Singleton, Factory, Strategy, Observer, Decorator, etc.)
- Verify exercises reference appropriate patterns
- Maintain cross-references between sections

## Python-Specific Guidance

### Pythonic Patterns (F-pythonic.md)
This section should emphasize:
- **Decorators** (functions, classes, property)
- **Context managers** (`__enter__`/`__exit__`, `contextlib`)
- **Generators** and iterators
- **Metaclasses** for advanced patterns
- **Protocols** and duck typing vs inheritance
- **Dataclasses** for reducing boilerplate
- **Type hints** with generics

### Avoiding Anti-Patterns
- Don't use Java/C++ pattern implementations directly in Python
- Avoid unnecessary abstraction (Python's duck typing reduces need for interfaces)
- Recognize when Python's built-ins replace patterns (e.g., iteration, context managers)
- Prefer composition and functional approaches when applicable

## Consistency & Cross-References

- Use consistent terminology (French) throughout
- Pattern names: singular form (e.g., "Singleton" not "Singletons")
- Reference other patterns when showing relationships
- Maintain alphabetical or logical ordering in lists
- Keep the library system theme consistent across exercises

## Notes for Contributors

- The course is designed to be **self-contained** – readers should progress A→I
- Section E and F can be studied partially independently after A–D
- Exercises (I) are positioned at the end but can be assigned throughout learning
- The quiz (H) serves as a checkpoint before exercises
