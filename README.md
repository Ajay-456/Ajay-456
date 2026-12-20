## Python backend engineering and automation

I build APIs with FastAPI and PostgreSQL and automate browser and spreadsheet workflows with Python. My current focus is deciding when a software agent has enough evidence to act and when it should ask a person to review its work.

### Featured work

[**AI Support Lab**](https://github.com/Ajay-456/ai-support-lab) brings together seven Python projects that run locally with sample data.

- [**Queue Agent**](https://github.com/Ajay-456/ai-support-lab/tree/main/queue_agent) routes support tickets, retrieves help articles and saves drafts in SQLite for approval. It can resume an interrupted batch without repeating completed work.
- [**TraceCheck**](https://github.com/Ajay-456/ai-support-lab/tree/main/tracecheck) tests recorded agent actions for unexpected tools, missed steps and excess calls.
- [**Python Cybersecurity**](https://github.com/Ajay-456/ai-support-lab/tree/main/python_cybersecurity) flags suspicious email links, unusual sign-ins and bursts of file changes in saved logs.

### Try the ticket workflow

From the AI Support Lab repository root, run these commands with Python 3.11 or later.

```sh
python -m queue_agent run queue_agent/sample.csv
python -m queue_agent list
```

Look at tickets T02 and T03. The agent finds a tracking article after rephrasing T02. It leaves the refund request in T03 for a person because the available article only covers invoices.
