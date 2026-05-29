---
name: corpus
description: Text corpus and data operations - import texts, manage lesson topics DB, upload topic mappings, generate titles via LLM
invoke: /corpus
argument-hint: "action (import|topics|mapping|titles)"
---

# Corpus & Data Skill

> Operations for managing text corpora, lesson topics, and educational content databases.

## Quick Reference

```bash
/corpus topics     # Get list of topics (READ-ONLY)
/corpus texts      # Get list of texts (READ-ONLY)
/corpus import     # Import texts to corpus
/corpus mapping    # Upload topic mappings
/corpus titles     # Generate titles via LLM
```

---

## /corpus import — Import Texts

### Corpus DB Structure

Texts stored in server database with metadata:
- `id` — unique ID
- `text` — content
- `cefr_level` — A1, A2, B1, B2, C1, C2
- `topic_id` — reference to topic
- `source` — text source
- `created_at` — creation date

### Import File Format

```json
{
  "texts": [
    {
      "text": "The quick brown fox...",
      "cefr_level": "A2",
      "topic_id": 15,
      "source": "custom"
    }
  ]
}
```

### API Endpoint

```bash
curl -X POST https://api.yourapp.com/api/v1/corpus/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @texts.json
```

### Bulk Import Script

```bash
python scripts/corpus_import.py --file texts.json --dry-run
python scripts/corpus_import.py --file texts.json --execute
```

---

## /corpus topics — Lesson Topics DB

### Topics Structure

```sql
CREATE TABLE lesson_topics (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    name_localized TEXT,     -- Localized name
    category TEXT,           -- Grammar, Vocabulary, etc.
    cefr_levels TEXT[],      -- Applicable CEFR levels
    year_of_study INTEGER[]  -- School years
);
```

### Get Topics List

```bash
curl https://api.yourapp.com/api/v1/topics \
  -H "Authorization: Bearer $TOKEN"
```

### Add Topic

```bash
curl -X POST https://api.yourapp.com/api/v1/topics \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Present Perfect",
    "name_localized": "Present Perfect (localized)",
    "category": "Grammar",
    "cefr_levels": ["A2", "B1"],
    "year_of_study": [8, 9, 10]
  }'
```

### Update Topic

```bash
curl -X PUT https://api.yourapp.com/api/v1/topics/15 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name_localized": "Updated Name"}'
```

---

## /corpus mapping — Topic Mapping Upload

### CSV Format

```csv
text_id,topic_id,confidence
1001,15,0.95
1002,15,0.87
1003,22,0.91
```

### Upload Mapping

```bash
curl -X POST https://api.yourapp.com/api/v1/corpus/mapping \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @mapping.csv
```

### Batch Upload Script

```bash
python scripts/upload_mapping.py --file mapping.csv --dry-run
python scripts/upload_mapping.py --file mapping.csv --execute
```

### Verification

```bash
# Check mappings loaded
curl "https://api.yourapp.com/api/v1/corpus/stats" \
  -H "Authorization: Bearer $TOKEN"
```

---

## /corpus titles — LLM Title Generation

### Batch Title Generation

For texts without title/description, use LLM:

```bash
python scripts/gen_titles.py --topic-id 15 --dry-run
python scripts/gen_titles.py --topic-id 15 --execute
```

### LLM Prompt Format

```markdown
Generate a short title (5-10 words) and description (1-2 sentences) for this English learning text:

Text: "${text}"
CEFR Level: ${cefr_level}
Topic: ${topic_name}

Output JSON:
{
  "title": "...",
  "description": "..."
}
```

### API for Title Update

```bash
curl -X PATCH https://api.yourapp.com/api/v1/corpus/1001 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "A Day at the Beach",
    "description": "A simple story about family vacation at the seaside."
  }'
```

### Batch Update Script

```bash
# Generate titles for all texts without title in topic
python scripts/gen_titles.py \
  --topic-id 15 \
  --batch-size 10 \
  --delay 2 \
  --execute
```

---

## CEFR Levels

| Level | Description | Typical Year |
|-------|-------------|--------------|
| A1 | Beginner | 7 |
| A2 | Elementary | 7-8 |
| B1 | Intermediate | 8-9 |
| B2 | Upper-Intermediate | 10-11 |
| C1 | Advanced | 11-12 |
| C2 | Proficient | 12 |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Unauthorized" | Check TOKEN, expiration |
| "Topic not found" | Create topic first via `/topics` |
| LLM rate limit | Increase delay between requests |
| CSV parse error | Check encoding (UTF-8), delimiters |

---

## Security

**Token handling:**
- DON'T paste token directly in commands (leaks to shell history)
- Use: `export API_TOKEN=$(cat ~/.api-token)`
- Or: `-H "Authorization: Bearer $(cat ~/.api-token)"`

**Rate limiting:**
- Add delay between requests for bulk operations
- API may return 429 Too Many Requests
