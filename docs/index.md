# Google Engagement Suite Services PoC App (GES)

A modular Python application that integrates Google Cloud services for **audio transcription**, 
**data privacy masking**, and **analytics** — with a Streamlit UI for easy interaction.

!!! tip "Quick Start"
    New here? Head to [Installation](installation.md) to get up and running in minutes.

## What it does

The GES app processes audio files through an intelligent pipeline:

1. **Speech-to-Text** — Converts audio into transcripts via Google Cloud Speech-to-Text API
2. **Data Privacy** — Masks sensitive PII using Google Cloud DLP
3. **Cloud Storage** — Uploads and retrieves files from Google Cloud Storage
4. **Analytics** — Loads processed transcripts into BigQuery for reporting

## Key Features

| Feature | Description |
|---|---|
| Modular Architecture | Clean separation between UI and cloud service integrations |
| Retry-Enabled HTTP | Automatic retries for robust network handling |
| Speech Recognition | Audio-to-text with polling support |
| Data Masking | PII detection and masking via DLP |
| BigQuery Analytics | Auto table creation and data insertion |
| OAuth Authentication | Secure Google Cloud auth via OAuth 2.0 |

## Project Structure