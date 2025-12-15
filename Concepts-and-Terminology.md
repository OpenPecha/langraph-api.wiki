# Concepts and Terminology

This document explains the key concepts, Buddhist terminology, and technical terms used throughout the LangGraph Translation API.

---

## 📚 Buddhist Text Terminology

### Source Text Types

| Term | Tibetan | Description |
|------|---------|-------------|
| **Kangyur** | བཀའ་འགྱུར | "Translated Words" - Buddha's direct teachings, including sutras and tantras |
| **Tengyur** | བསྟན་འགྱུར | "Translated Treatises" - Commentaries and treatises by Indian masters |
| **Pecha** | དཔེ་ཆ | Traditional Tibetan book format with loose, unbound rectangular pages |
| **Shad** | ། | Tibetan punctuation mark, similar to a period |
| **Tsheg** | ་ | Tibetan syllable separator (small dot) |

### Text Categories

| Category | Description |
|----------|-------------|
| **Sutra** | Discourses of the Buddha |
| **Tantra** | Esoteric teachings and practices |
| **Shastra** | Philosophical treatises and commentaries |
| **Vinaya** | Monastic discipline texts |
| **Abhidharma** | Systematic philosophy and psychology |

### Translation Concepts

| Term | Description |
|------|-------------|
| **Source Text** | Original Tibetan (or Sanskrit) text to be translated |
| **Target Language** | Language to translate into (English, Chinese, etc.) |
| **Commentary** | Explanatory texts that clarify the source |
| **Sanskrit Parallel** | Original Sanskrit version for cross-reference |
| **Glossary** | List of technical terms with standardized translations |

---

## 🧠 UCCA (Universal Conceptual Cognitive Annotation)

### What is UCCA?

UCCA is a semantic annotation framework that represents the meaning of text through graph structures. It captures:

- **Who** does **what** to **whom**
- Semantic roles and relationships
- Scene structure and participants

### Why UCCA for Buddhist Texts?

1. **Disambiguation**: Tibetan grammar can be ambiguous; UCCA clarifies semantic roles
2. **Consistency**: Ensures consistent interpretation across translations
3. **Context**: Provides structured context for LLM translation

### UCCA Graph Structure

```
                    ┌─────────────────┐
                    │     Scene       │
                    │    (Root)       │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
    ┌───────────┐     ┌───────────┐     ┌───────────┐
    │  Process  │     │Participant│     │Participant│
    │  (Verb)   │     │  (Agent)  │     │ (Patient) │
    └───────────┘     └───────────┘     └───────────┘
```

### UCCA Categories

| Category | Code | Description | Example |
|----------|------|-------------|---------|
| **Scene** | S | Top-level meaning unit | A complete event or state |
| **Process** | P | Dynamic event or action | "meditates", "teaches" |
| **State** | S | Static property | "is empty", "is compassionate" |
| **Participant** | A | Entity in the scene | "the Buddha", "sentient beings" |
| **Adverbial** | D | Modifier of process | "always", "completely" |
| **Elaborator** | E | Modifier of entity | "great", "ultimate" |
| **Center** | C | Semantic head | The main element |
| **Linker** | L | Connecting element | Conjunctions, prepositions |

### UCCA in the API

```json
{
  "input_text": "བྱང་ཆུབ་སེམས་དཔའ་སེམས་ཅན་ཐམས་ཅད་ལ་སྙིང་རྗེ་བསྐྱེད།",
  "commentary_1": "Commentary explaining the bodhisattva's compassion...",
  "ucca_graph": {
    "scenes": [...],
    "participants": [...],
    "processes": [...]
  }
}
```

---

## 📝 Gloss Analysis

### What is Gloss?

A **gloss** is a word-by-word or phrase-by-phrase analysis of a text, showing:

1. **Segmentation**: How the text breaks into meaningful units
2. **Word Meanings**: Dictionary definitions of each term
3. **Grammatical Analysis**: Parts of speech, case markers, etc.
4. **Standardized Terms**: Preferred translations for technical vocabulary

### Gloss Output Structure

```json
{
  "standardized_text": "བྱང་ཆུབ་ སེམས་དཔའ་ སེམས་ཅན་ ཐམས་ཅད་ ལ་ སྙིང་རྗེ་ བསྐྱེད།",
  "note": "Segmented with standard spacing",
  "analysis": [
    {
      "segment": "བྱང་ཆུབ་སེམས་དཔའ་",
      "meaning": "bodhisattva",
      "pos": "noun",
      "notes": "Sanskrit: bodhisattva"
    },
    {
      "segment": "སེམས་ཅན་ཐམས་ཅད་",
      "meaning": "all sentient beings",
      "pos": "noun phrase"
    }
  ],
  "glossary": {
    "བྱང་ཆུབ་སེམས་དཔའ": "bodhisattva",
    "སྙིང་རྗེ": "compassion"
  }
}
```

### Gloss vs. Translation

| Aspect | Gloss | Translation |
|--------|-------|-------------|
| **Purpose** | Analysis & breakdown | Readable target language |
| **Format** | Structured data | Prose text |
| **Audience** | Scholars, editors | General readers |
| **Use Case** | Understanding, standardization | Communication |

---

## 🔀 Combo-Key System

### What is a Combo-Key?

A **combo-key** is a string that specifies which inputs are available for a translation workflow. It determines which prompt template to use.

### Combo-Key Tokens

| Token | Description | Required |
|-------|-------------|----------|
| `source` | Source Tibetan text | **Always required** |
| `ucca` | UCCA graph JSON | Optional |
| `gloss` | Gloss analysis JSON | Optional |
| `sanskrit` | Sanskrit parallel text | Optional |
| `commentaries0` | No commentaries | Optional |
| `commentaries1` | One commentary | Optional |
| `commentaries2` | Two commentaries | Optional |
| `commentaries3` | Three commentaries | Optional |

### Combo-Key Examples

```
source                          → Basic translation
source+ucca                     → Translation with UCCA context
source+ucca+gloss               → Full linguistic analysis
source+ucca+gloss+commentaries2 → With two commentaries
source+sanskrit                 → Cross-reference with Sanskrit
```

### Combo-Key Canonicalization

Combo-keys are **order-independent**. These are equivalent:

```
source+ucca+gloss   =   gloss+source+ucca   =   ucca+source+gloss
```

The system automatically sorts and normalizes the key.

---

## 📊 Glossary Extraction

### Purpose

Extract a **terminology glossary** from source-translation pairs to:

1. Build translation memory
2. Identify key terms
3. Enable consistency checking
4. Support standardization

### Glossary Term Structure

```python
class GlossaryTerm(BaseModel):
    source_term: str      # Original term (e.g., "བྱང་ཆུབ་སེམས")
    translated_term: str  # Translation (e.g., "bodhicitta")
```

### Glossary Extraction Flow

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Source Text   │    │   Translation   │    │    Glossary     │
│                 │    │                 │    │                 │
│  བྱང་ཆུབ་སེམས་   │ + │  "bodhicitta    │ → │ བྱང་ཆུབ་སེམས =   │
│  བསྐྱེད་པར་བྱ།  │    │  should be      │    │  bodhicitta     │
│                 │    │  generated"     │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## ⚖️ Standardization

### What is Standardization?

**Standardization** ensures consistent terminology across a corpus by:

1. **Analyzing** all glossaries to find inconsistencies
2. **Applying** rules to enforce preferred translations

### Inconsistency Detection

```
Source Term: བྱང་ཆུབ་སེམས

Found Translations:
  - "bodhicitta" (3 occurrences)
  - "mind of enlightenment" (2 occurrences)
  - "awakening mind" (1 occurrence)

Result: INCONSISTENT (3 different translations)
```

### Standardization Rules

```json
{
  "standardization_pairs": [
    {
      "source_word": "བྱང་ཆུབ་སེམས",
      "standardized_translation": "bodhicitta"
    },
    {
      "source_word": "སྟོང་པ་ཉིད",
      "standardized_translation": "emptiness"
    }
  ]
}
```

### Minimal-Change Re-translation

When applying standardization:
- Only affected segments are re-translated
- Rest of the translation is preserved
- Minimizes disruption to reviewed content

---

## 🔄 Workflow Concepts

### Batch Processing

Texts are processed in configurable batches:

```
Input: 25 texts
Batch Size: 5

Batch 1: texts 1-5    → Process → Results 1-5
Batch 2: texts 6-10   → Process → Results 6-10
Batch 3: texts 11-15  → Process → Results 11-15
Batch 4: texts 16-20  → Process → Results 16-20
Batch 5: texts 21-25  → Process → Results 21-25
```

### Streaming Events

Real-time progress via Server-Sent Events:

| Event | When | Data |
|-------|------|------|
| `batch_completed` | After each batch | Results for that batch |
| `glossary_batch_completed` | Glossary batch done | Extracted terms |
| `completion` | Workflow finished | Final results |
| `error` | On failure | Error details |

---

## 🤖 Model Concepts

### Thinking Models

Some models support "thinking" - internal reasoning before responding:

| Model | Thinking | Description |
|-------|----------|-------------|
| `gemini-2.5-flash` | ❌ Disabled | Fast, no reasoning |
| `gemini-2.5-flash-thinking` | ✅ Enabled | With reasoning |
| `gemini-2.5-pro` | ✅ Enabled | Full reasoning |

### Structured Output

Models can return structured JSON matching a Pydantic schema:

```python
class Glossary(BaseModel):
    terms: List[GlossaryTerm]

# Model returns validated JSON
model.with_structured_output(Glossary)
```

---

## 📖 Technical Terms

| Term | Description |
|------|-------------|
| **SSE** | Server-Sent Events - one-way streaming from server to client |
| **LangGraph** | LangChain framework for building stateful AI workflows |
| **Pydantic** | Python library for data validation using type hints |
| **FastAPI** | Modern Python web framework for building APIs |
| **Model Router** | Component that selects and configures LLM providers |
| **Cache** | In-memory storage to avoid redundant LLM calls |

---

## 🔗 See Also

- [Architecture](./Architecture) - System design overview
- [API Reference](./API-Reference) - Endpoint documentation
- [Workflow System](./Workflow-System) - Combo-key details
- [Usage Guide](./Usage-Guide) - Practical examples

