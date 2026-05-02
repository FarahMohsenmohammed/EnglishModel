# Fashion Marketing AI – FastAPI

## Folder structure expected

```
project/
├── main.py
├── requirements.txt
├── model/
│   ├── config.json
│   ├── generation_config.json
│   └── model.safetensors      ← the trained weights
└── tokenizer/
    ├── added_tokens.json
    ├── special_tokens_map.json
    ├── spiece.model
    └── tokenizer_config.json
```

## Run

```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```

## Environment variables (optional)

| Variable         | Default       | Description                     |
|------------------|---------------|---------------------------------|
| `MODEL_PATH`     | `./model`     | Path to the saved model folder  |
| `TOKENIZER_PATH` | `./tokenizer` | Path to the tokenizer folder    |

## API

### POST /generate

**Request body (JSON):**

```json
{
  "category":        "Apparel",
  "sub_category":    "Dresses",
  "product_name":    "Flowy Midi Dress",
  "description":     "Lightweight chiffon dress with floral print",
  "material":        "Chiffon",
  "season":          "Summer",
  "style":           "Casual",
  "occasion":        "Daily",
  "gender":          "Women",
  "target_audience": "Modern women",
  "campaign_goal":   "Sales",
  "platform":        "Instagram",
  "tone":            "Friendly",
  "emotion":         "Comfort",
  "cta":             "Shop Now",
  "usp":             "Breathable fabric"
}
```

**Response:**

```json
{
  "product": {
    "caption":  "...",
    "hashtags": "#fashion #style ..."
  },
  "lifestyle": {
    "caption":  "...",
    "hashtags": "#lifestyle ..."
  },
  "campaign": {
    "caption":  "...",
    "hashtags": "#sale ..."
  }
}
```

### GET /health

Returns model status and device info.

## Platform hashtag limits

| Platform  | Max hashtags |
|-----------|-------------|
| Instagram | 20          |
| TikTok    | 5 (+#fyp #viral auto-added) |
| Facebook  | 5           |
| Website   | 6           |
| Ads       | 6           |
"# EnglishModel" 
