# Daily Inspiration Agent

A Python agent that writes and sends a short inspirational email in English. It uses **Gemini 2.5 Flash** through the **OpenAI Agents SDK**, formats the response as HTML, and delivers it through Gmail SMTP.

**GitHub Actions** schedules a run **Sunday through Friday at 05:00 UTC**. In Israel, that means **07:00 in winter** and **08:00 in summer**. There is no scheduled run on Saturday. You can also run the agent on demand.

## How it works

[main.py](main.py) coordinates three steps for each email.

| Step | Module | Responsibility |
| --- | --- | --- |
| Generate | [agent.py](agent.py) | Calls Gemini through its OpenAI-compatible endpoint to request a quote, its author, and a short reflection. |
| Format | [template.py](template.py) | Wraps the generated HTML in a styled email template. |
| Deliver | [email_sender.py](email_sender.py) | Sends the message to one recipient through Gmail SMTP over SSL on port 465. |

The model supplies the quote and attribution. The application does not independently verify them.

## Configuration

Use the same four settings for local and hosted runs. Store them in a local `.env` file or in GitHub Actions repository secrets. Keep credentials out of version control.

| Variable | Value |
| --- | --- |
| `GOOGLE_API_KEY` | Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) |
| `GMAIL_ADDRESS` | Gmail address that sends the email |
| `GMAIL_APP_PASSWORD` | [Google app password](https://myaccount.google.com/apppasswords) for the sending account with 2-Step Verification enabled |
| `RECIPIENT_EMAIL` | Destination email address |

**Before testing**, set `RECIPIENT_EMAIL` to your own address. Manual runs send real email.

## Run with GitHub Actions

1. In your copy of the repository, open **Settings > Secrets and variables > Actions**.
2. Add each setting above as a separate **New repository secret**.
3. Open **Actions > Daily Inspiration Email** and enable the workflow if needed.
4. To test delivery, select **Run workflow** and check the run log and inbox.

The [workflow](.github/workflows/daily-inspiration.yml) sets up Python 3.12, installs [the dependencies](requirements.txt), and runs `python main.py` on a GitHub-hosted runner. Your computer can be offline.

The schedule uses `0 5 * * 0-5`. The hour stays fixed in UTC. To change the schedule, edit the workflow's `cron` entry.

## Run locally

Clone the repository and open its root directory. Use Python 3.12 to match the workflow. If you already have a `.env` file, skip the copy step to preserve your settings.

**Windows (PowerShell)**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
cp .env.example .env
```

Fill in the four values in `.env` using [.env.example](.env.example) as a guide, then run:

```bash
python -m pip install -r requirements.txt
python main.py
```

The local command runs once and exits. GitHub Actions handles recurring runs separately.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Configuration error | Check the variable names and values where the run failed. Local settings and repository secrets are separate. |
| Gemini request fails | Check the API key, model access, and quota in Google AI Studio. |
| Gmail rejects the login | Confirm the app password belongs to the sending account and that 2-Step Verification is enabled. |
| No email arrives | Check the run log, recipient address, and spam folder. For a missing scheduled run, check that the workflow is enabled. |

## License

MIT
