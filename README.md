Review-2 Prototype v2

Run:
py -m pip install -r requirements.txt
py -m streamlit run app.py

Default paths:
C:\Users\nihar\Milu\MILU_Telugu_Cultural_Review.csv
C:\Users\nihar\Downloads\BLEnD-main\BLEnD-main

No API key is required for demo mode.
If an API key is later available:
set OPENAI_API_KEY=YOUR_KEY
set OPENAI_MODEL=gpt-5.6-luna
py -m streamlit run app.py

Demo mode is deterministic and must not be described as real LLM generation.
The prototype displays BLEnD accepted answers/counts, MILU reference answers, retrieval,
benchmark-grounded RAG evidence, remediation, and before/after re-evaluation.
