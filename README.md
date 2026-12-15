# Awlawiya Ticket Priority Service

## Quick Summary

Awlawiya is a workshop project for building and verifying an AI-backed ticket priority service. Learners edit `notebooks/Awlawiya.ipynb`, which is materialized into the Python project files for each workshop stage. The resulting FastAPI service validates ticket requests, loads a linear model, and returns `normal` or `high` priority with a score and model version.

The reference implementation uses a synthetic linear model for three features:

- `hours_open`
- `followups`
- `service_interrupted`

## Key Result

The reference behavior has a deterministic priority boundary:

- Scores below `0.5` return `normal`.
- Scores equal to or above `0.5` return `high`.

The service smoke check exercises one normal ticket and one high ticket, verifies the model version, and confirms that an empty prediction request returns HTTP `422`.

The reference model is `synthetic-lr-v1`. Its model file records synthetic teaching data generated with seed `204` from `400` rows.

## Confidence-Threshold Strategy

The domain layer converts the model's bounded, 0-to-1 score into a priority:

- `score < 0.5` -> `normal`
- `score >= 0.5` -> `high`

The score is rounded to six decimal places before it is returned.

The model adapter applies a linear logit, caps it between `-60` and `60`, and passes the result through a sigmoid. The model file supplies the intercept and three feature weights.

## Technical Pipeline

1. A request is validated by `TicketRequest`:
   - `hours_open`: number from `0` through `720`
   - `followups`: integer from `0` through `30`
   - `service_interrupted`: boolean
   - Unknown fields are rejected
2. FastAPI loads `model/priority.json` during application startup.
3. `LinearModel.score()` calculates a bounded sigmoid score from the ticket features.
4. `predict()` applies the `0.5` priority threshold and returns the model version.
5. The service exposes:
   - `GET /health`
   - `GET /ready`
   - `POST /v1/predict`

If the model cannot load, `/health` remains available while `/ready` and `/v1/predict` return HTTP `503` with `Model not ready`.

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── workshop.yml
├── docs/
│   ├── assets/
│   │   └── open-student-website.svg
│   ├── .nojekyll
│   ├── day1.html
│   ├── day2.html
│   ├── day3.html
│   ├── deck.js
│   ├── index.html
│   ├── slides.txt
│   └── style.css
├── notebooks/
│   └── Awlawiya.ipynb
├── reference/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── domain.py
│   │   ├── main.py
│   │   ├── model_adapter.py
│   │   └── settings.py
│   ├── model/
│   │   └── priority.json
│   ├── scripts/
│   │   ├── smoke.py
│   │   └── train_demo_model.py
│   ├── tests/
│   │   ├── test_api.py
│   │   ├── test_behavior.py
│   │   └── test_core.py
│   ├── .dockerignore
│   ├── .env.example
│   ├── Dockerfile
│   ├── README.md
│   ├── REVIEW.md
│   ├── compose.yaml
│   ├── pyproject.toml
│   ├── requirements-dev.txt
│   └── requirements.txt
├── sync/
│   └── Code.gs
├── templates/
│   ├── LEARNER_ARCHITECTURE.md
│   └── LEARNER_README.md
├── tools/
│   ├── make_notebook.py
│   ├── make_slides.py
│   ├── materialize.py
│   ├── qa_local.py
│   └── qa_sync.cjs
├── .gitignore
├── Awlawiya.ipynb
├── INSTRUCTOR.md
├── README.md
├── RUBRIC.md
├── RUN_RESULTS.md
├── SYNC.md
└── TROUBLESHOOTING.md
```

## Quick Start

Materialize the notebook stage into a fresh `build/` directory:

```bash
python tools/materialize.py notebooks/Awlawiya.ipynb build
```

From the repository root, install the development dependencies and run the materialized tests:

```bash
cd build
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

For the Docker stages, start the Compose service and run the HTTP smoke checks:

```bash
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
```

The Compose configuration maps host port `8000` to container port `8000` by default. `MODEL_PATH` defaults to `/service/model/priority.json`.

## Peer Review
- Pull request and changes reviewed by **[Sultan AL-Otaibi]**.

## Training-program attribution

This project was completed for the **Software Engineering Practices for AI Systems (Awlawiya)** workshop, delivered by **SDAIA Academy** via **Learning Space** as a three-day, on-site program. Session: **December 2026**.

Training-program reference: [Sdaia Academy](https://github.com/SDAIAAcademy)