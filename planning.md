## Architectural narrative

When a user submits text, the Flask API first checks the request against the rate limiter before sending the text to both the LLM and the stylometric analyzer. The two detection signals are combined into a confidence score, which determines one of three transparency labels (High-confidence AI, High-confidence Human, or Uncertain), and the decision, confidence score, and supporting signals are recorded in the audit log before the result is returned to the user. If the creator disputes the classification, they can submit an appeal with a reason, which updates the content status to Under Review and records the appeal alongside the original decision in the audit log.

## Architecture

### Submission Flow

```mermaid
flowchart TD
    A[User] -->|Raw text| B[POST /classify]

    B -->|Raw text| C[Groq LLM]
    B -->|Raw text| D[Stylometric Analysis]

    C -->|LLM score| E[Confidence Scorer]
    D -->|Stylometric features| E

    E -->|Combined score| F[Transparency Label]

    E -->|Scores + signals| G[Audit Logger]
    F -->|Label text| G

    G -->|Structured audit record| H[(SQLite)]

    H -->|Classification result| I[API Response]

    I -->|Label + confidence| J[User]
```

### Appeal Flow

```mermaid
flowchart TD
    A[Creator]
        -->|Content ID + Appeal Reason| B[POST /appeal]

    B
        -->|Update Status| C[Content Status<br/>Under Review]

    C
        -->|Original decision + Appeal reason + Timestamp| D[Audit Logger]

    D
        -->|Appeal logged| E[API Response]

    E
        -->|Status: Under Review| F[Creator]
```

### Appeal Review Queue

A reviewer will see:

- Content ID
- Original transparency label
- Confidence score
- Detection signals
- Appeal reason
- Current status (Under Review)
- Timestamp

## Detection Signals

Our system combines two independent signals to estimate whether a piece of text is AI-generated.

### Signal 1: LLM-based AI Attribution

The Groq LLM evaluates the overall writing patterns of the submitted text.

**Output**

A floating-point attribution score between **0.0 and 1.0**.

- **0.0** → Strong evidence of human-written text
- **1.0** → Strong evidence of AI-generated text

**Blind spots**

- Less reliable for short text.
- Human-edited AI content may appear human-written.
- Human writers can intentionally imitate AI writing styles.

---

### Signal 2: Stylometric Analysis

The stylometric analyzer evaluates writing characteristics, including:

- Type-Token Ratio
- Average sentence length
- Sentence length variation
- Punctuation density

These features are normalized into a single stylometric score.

**Output**

A floating-point score between **0.0 and 1.0**.

- **0.0** → Writing style resembles typical human variation.
- **1.0** → Writing style resembles patterns more commonly associated with AI-generated text.

**Blind spots**

- Writing style naturally varies across genres and authors.
- Stylometric features alone cannot determine authorship.

## Confidence Scoring

The final confidence score combines the LLM attribution score and the stylometric score.

Both detection signals produce a normalized score between 0 and 1.

The confidence scorer evaluates both the magnitude of the scores and their agreement.

- When both signals strongly support the same conclusion, the confidence score increases.
- When the signals disagree, the confidence score is reduced to reflect uncertainty.
- This conservative strategy makes an **Uncertain** label more likely whenever the evidence is conflicting.

### Transparency Label Thresholds

| Confidence Score | Label                 |
| ---------------- | --------------------- |
| 0.80 – 1.00      | High-confidence AI    |
| 0.30 – 0.79      | Uncertain             |
| 0.00 – 0.29      | High-confidence Human |

## Anticipated Edge Cases

### Technical or Academic Writing

Technical and academic documents often contain repeated terminology, long sentences, and highly structured formatting. These characteristics may resemble patterns identified by the stylometric analyzer, increasing the likelihood of an AI classification even when the content is entirely human-written.

---

### Heavily Edited AI-generated Content

AI-generated text that has been substantially revised by a human may exhibit more natural writing patterns while still retaining some characteristics recognized by the LLM. When the two detection signals disagree, the system lowers the confidence score and is more likely to return an Uncertain label.

---

### Very Short Text

Very short submissions provide limited context for both the LLM and the stylometric analyzer. With insufficient evidence, the system cannot make a confident attribution and will typically return an Uncertain label rather than a high-confidence classification.

## API Endpoints

### POST /submit

**Purpose**

Analyze submitted text and return an attribution result.

**Request**

```json
{
  "text": "..."
}
```

**Response**

```json
{
  "content_id": "12345",
  "label": "Uncertain",
  "confidence": 0.64
}
```

---

### POST /appeal

**Purpose**

Submit an appeal for a classification.

**Request**

```json
{
  "contentId": "12345",
  "reason": "I wrote this article myself."
}
```

**Response**

```json
{
  "status": "Under Review"
}
```

---

### GET /log

**Purpose**

Retrieve structured audit logs.

**Response**

```json
[
  {
    "content_id": "3f7a2b1e-...",
    "creator_id": "test-user-1",
    "timestamp": "2025-04-01T14:32:10.123Z",
    "label": "Uncertain",
    "confidence": 0.58,
    "llm_score": 0.61,
    "status": "classified"
  }
]
```

---

### GET /content/<id>

**Purpose**

Retrieve the current classification status.

**Response**

```json
{
  "contentId": "12345",
  "label": "Uncertain",
  "status": "Under Review"
}
```

## AI Tool Plan

### M3: Submission Endpoint + First Signal

**Specs provided**

- Detection Signals
- Architecture Diagram

**Ask AI to generate**

- Flask application skeleton
- `POST /classify` endpoint
- LLM attribution function

**Verification**

- Test the LLM function with several sample texts before connecting it to the endpoint.

---

### M4: Second Signal + Confidence Scoring

**Specs provided**

- Detection Signals
- Confidence Scoring
- Architecture Diagram

**Ask AI to generate**

- Stylometric analysis function
- Confidence scoring logic

**Verification**

- Verify that confidence scores differ meaningfully for clearly human-written, AI-generated, and ambiguous text.

---

### M5: Production Layer

**Specs provided**

- Transparency Labels
- Appeals Workflow
- Architecture Diagram

**Ask AI to generate**

- Transparency label generation logic
- `POST /appeal` endpoint
- Audit logging integration

**Verification**

- Verify that all three transparency labels can be produced.
- Verify that submitting an appeal updates the content status to **Under Review** and records the appeal in the audit log.
