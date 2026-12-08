# Meeting Scheduler

A Django web app where an organizer creates a meeting poll with proposed times, shares a link, and participants submit their availability. Deployed on Microsoft Azure.

**Team:** Omar Hussein, Patrick Wirries
**Stack:** Python 3.13, Django, hosted on Azure App Service

---

## Local Setup (Patrick)

**Prerequisites:** Python 3.13 and Git.

**Mac / Linux**

```bash
git clone https://github.com/[USERNAME]/meeting-scheduler.git
cd meeting-scheduler
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py runserver
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/[USERNAME]/meeting-scheduler.git
cd meeting-scheduler
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py runserver
```

Open http://127.0.0.1:8000. You should see the Django welcome page. Re-activate the virtual environment each time you open a new terminal. A warning about unapplied migrations is expected for now.

## Configuration

Settings come from environment variables, so no secrets live in the code. Local defaults work out of the box. On Azure they are set in the App Service's Environment variables. Never commit keys, passwords, or connection strings.

## Split

| People | Omar                                     | Patrick                                            |
| ------ | ---------------------------------------- | -------------------------------------------------- |
| App    | Models, create-poll page, shareable link | Availability form, results page, templates/styling |
| Cloud  | Hosting, App Service config, deployment  | Storage, environment variables, logs, update demo  |
| Docs   | Architecture diagram, README             | Deployment guide, troubleshooting record           |

## Team Workflow

- Never commit directly to `main`. Work on a branch: `git checkout -b feature/your-feature`
- Push your branch and open a pull request for your teammate to review.
- Before starting work: `git checkout main && git pull`
- After installing a package: `pip freeze > requirements.txt` and commit it.
- After changing a model: `python manage.py makemigrations` and commit the migration files.

## Plan

1. Build the app locally (poll creation, shareable link, availability, results)
2. Choose persistent storage
3. Deploy to Azure and set environment variables
4. Check logs, publish an update, confirm data persists
5. Diagram, deployment guide, and presentation (due **December 17**)
