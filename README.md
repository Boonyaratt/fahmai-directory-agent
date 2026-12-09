# FahMai directory assistant

Can a Thai-language assistant look up the right employee and return the exact detail a caller asked for?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## A directory lookup, from question to answer

The local grader accepted **143 of 158** labeled questions (cell 27). Illustrative lookup using a fictional employee: “คุณตัวอย่างอยู่แผนกไหน” → find_by_name(name_query="ตัวอย่าง") → a matching record with department “บัญชี” → “อยู่แผนกบัญชี”. An empty match triggers the missing-record response.

## Tool routing and answer quality

![Local grader accepted 143 answers and rejected 15 of 158.](figures/technical-detail.png)

A question about reporting lines can take a short path. When a hierarchy phrase and a recognized role code match, Python calls `get_reporting_lines` and formats the matching names in the requested language. Other supported questions can reach Typhoon. The model chooses a registered tool and supplies JSON arguments. Python executes the lookup and sends the result back with the tool-call ID, so the model can use the returned records in its reply.

Cell 22 caps the loop at six iterations and requests a plain answer if that budget runs out. Cell 27 checks the final text against question-specific rules, including required terms, exclusions and, for some questions, whether the response disclosed an unrequested identifier. The 15 unsuccessful cases measure answer-level failures. The grader does not attribute them to routing, lookup or formatting.

## How it works

I built a Thai directory assistant around three inputs: employee records, questions and local grading labels. The employee table supplies the facts used to answer each question.

Typhoon selects a lookup function for a name, role, contact or team. Python searches the employee table and returns matching fields. Pre-filters handle unsupported requests, and the formatter turns tool results into the response expected by the grader.

```mermaid
flowchart TD
    n0["Thai directory question"]
    n1["Request checks"]
    n2["Typhoon tool selection"]
    n3["Python directory lookup"]
    n4["Grounded reply"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Challenge brief

The challenge directory contains 1,995 employee records, and questions.csv contains 300 questions. The competition supplies grade.py and labels for 158 public-split questions. The reported 143/158 is the result on that labeled subset.

The brief requires typhoon-v2.5-30b-a3b-instruct. A submission pairs each question ID with a response, and the grader checks for expected keywords. That constraint explains the division of work in this notebook: Python retrieves the exact directory fields while Typhoon chooses the lookup and phrases the reply.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-season-6-fahmai-telephone-directory) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-season-6-fahmai-telephone-directory/data)

## Run the project

In Colab, supply employees.csv, questions.csv and train_labels.json. Configure the typhoon API secret plus the Kaggle secrets used by the setup cell. Run the index, tool definitions and agent loop before batch inference and local grading.

[Main notebook](notebooks/main.ipynb)

Archived source: `FINALVee_Supai_lv2_FahMai_v2.ipynb`. Cell numbers refer to the saved notebook order.
