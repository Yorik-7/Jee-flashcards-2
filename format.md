# JEE Cards — Flashcard JSON Schema (`format.md`)

Use this JSON specification to generate or import flashcards into **JEE Cards**.

## 1. Deck Wrapper Structure
You can paste either a plain JSON array of cards `[ ... ]` or a full deck wrapper object:

```json
{
  "title": "Deck Name (e.g., Indefinite Integration)",
  "group": "Subject Group (e.g., Mathematics)",
  "subgroup": "Chapter Subgroup (e.g., Calculus)",
  "cards": [
    {
      "front": "Question or formula prompt (supports $LaTeX$)",
      "back": "Core formula or answer (supports $$LaTeX$$)",
      "explanation": "Simple intuitive explanation of why it works",
      "hint": "Optional clue shown on the front before flipping",
      "condition": "Domain limits, sign conventions, or JEE edge-case traps",
      "subgroup": "Optional card-level subtopic for sorting",
      "tags": ["JEE Main", "Formula"]
    }
  ]
}
```

## 2. Field Reference
- **`front`** *(string, required)*: Prompt shown on the front of the card.
- **`back`** *(string, required)*: Answer/formula shown on the back of the card.
- **`explanation`** *(string, optional)*: Simple step-by-step intuition or derivation tip.
- **`hint`** *(string, optional)*: Clues revealed when pressing the Hint key.
- **`condition`** *(string, optional)*: Boundary conditions, domain restrictions, or common JEE traps.
- **`subgroup`** *(string, optional)*: Subtopic tag used when sorting cards by subgroup.
- **`tags`** *(string[], optional)*: Array of short tags.

## 3. LaTeX Escaping Rule in JSON
Inside JSON strings, every LaTeX backslash `\` must be double-escaped as `\\`:
- Inline math: `"$\\sin^{-1}(x) + \\cos^{-1}(x) = \\frac{\\pi}{2}$"`
- Display math: `"$$\\int \\frac{dx}{x^2 + a^2} = \\frac{1}{a}\\tan^{-1}\\left(\\frac{x}{a}\\right) + C$$"`
