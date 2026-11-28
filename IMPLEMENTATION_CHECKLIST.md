# Implementation Checklist

Build the application yourself using `PROJECT_BRIEF.md`.

## Initial setup

- [ ] Read the project specification.
- [ ] Review the architecture and data model.
- [ ] Create a Python virtual environment.
- [ ] Install and pin the required dependencies.
- [ ] Configure credentials through environment variables.
- [ ] Review the data privacy and security requirements.

## Project acceptance criteria

- [ ] POST /upload returns 200 with unique job_id
- [ ] Images are saved in a temporary folder and cleared after 24 h
- [ ] Depth map dimensions match input image
- [ ] Segmentation mask JSON contains at least one object with confidence>0.6
- [ ] GET /result/{job_id} returns a composite PNG and a markdown instruction list
- [ ] Human evaluators rate plausibility ≥4/5 in a quick test
- [ ] Initialize Git repo, set up Docker‑Compose, create FastAPI skeleton
- [ ] Download MiDaS & SAM weights, verify inference on sample images
- [ ] Implement simple upload endpoint and temporary storage
- [ ] Wrap MiDaS & SAM into async Python functions
- [ ] Integrate BLIP‑2 to generate image captions
- [ ] Build LangChain prompt that combines depth, masks, and object caption
- [ ] Generate composite image using OpenCV blending
- [ ] Add Postgres models via SQLModel, store job metadata
- [ ] Expose /status and /result endpoints
- [ ] Create minimal React UI for upload and result display
- [ ] Write unit & integration tests (pytest), set up GitHub Actions for lint & test
- [ ] Add OpenTelemetry tracing
- [ ] Write README & deployment guide
- [ ] Unit tests for each model wrapper (MiDaS, SAM, BLIP‑2)
- [ ] Integration test that a full job produces a non‑empty composite image and non‑empty instruction text
- [ ] API contract tests using HTTPX (status codes, JSON schema)
- [ ] Load test with Locust for 10 concurrent uploads
- [ ] Security test: ensure uploaded files are scanned for malicious payloads and deleted after 24 h
- [ ] Docker‑Compose for local dev (fastapi, postgres, redis for queue)
- [ ] Production container pushed to Docker Hub
- [ ] Deploy to Fly.io (single‑region, 1‑CPU instance) with HTTPS via Fly.io certs
- [ ] Environment variables for model paths, OpenAI API key, and data retention policy

## Before completion

- [ ] Implement the planned MVP features.
- [ ] Add unit and integration tests.
- [ ] Run the test suite.
- [ ] Measure the evaluation metrics in the brief.
- [ ] Record actual results and known limitations.
- [ ] Document setup and deployment.
- [ ] Update the README to reflect the implemented features.
- [ ] Add only verified outcomes to your resume.
