

"""
# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields

| Field | Type | Action | Justification |
|------|------|--------|--------------|
| full_name | Direct PII | Drop | Directly identifies an individual and is not required for analysis. |
| email | Direct PII | Drop | Unique identifier; high risk of misuse and re-identification. |
| date_of_birth | Indirect PII | Mask (keep only year) | Full DOB increases re-identification risk. |
| zip_code | Indirect PII | Mask (keep first 2–3 digits) | Full ZIP code narrows identity. |
| job_title | Indirect PII | Generalize | Useful for analysis but should be less specific. |
| diagnosis_notes | Sensitive PII | Pseudonymize | Contains confidential health data; must remove identifiers. |

### Summary
- Dropped: full_name, email
- Masked: date_of_birth, zip_code
- Generalized: job_title
- Pseudonymized: diagnosis_notes

---

## Task 2 — Ethical Issues in API Script

### Violation 1: Hardcoded API Key

**Problem:**
The API key is stored directly in the script, which is insecure and violates best practices.

**Fix:**
"""
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []
MAX_PAGES = 10

for page in range(1, MAX_PAGES + 1):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break
    
    data = response.json()
    
    for r in data["results"]:
        cleaned_record = {
            "patient_id": hash(r["email"]),
            "birth_year": r["date_of_birth"][:4],
            "zip_prefix": r["zip_code"][:3],
            "job_title": r["job_title"],
            "diagnosis_notes": r["diagnosis_notes"]
        }
        records.append(cleaned_record)

save_to_database(records)

