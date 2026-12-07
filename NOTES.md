# Notes
- **What broke:** `normalize_city` was case-sensitive on `CITY_ALIASES`; `min_years` took `nums[-1]` (max) instead of `min`, dropping `"0-2 yrs"`/`"1-3 years"` fresher posts; `dedupe` was case-sensitive.
- **What changed:** Fixed those three functions in `jobfeed/feed.py`, added `search(...)` sorted newest first by `posted_on`, added FastAPI `GET /jobs` in `main.py`, and added `requirements.txt`.
- **What was thrown away:** Nothing; all existing functions, signatures, and tests were preserved.
