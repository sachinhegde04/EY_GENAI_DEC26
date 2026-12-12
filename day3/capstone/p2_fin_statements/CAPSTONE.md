# Capstone #2 Conversational Financial Statement Analyzer

Name: Sachin Hegde · Lab VM: hgenai__ · Date: 12 Dec 2026

## 1. Problem and user
A credit analyst in Meridian’s corporate banking team manually reads financial statements, annual reports, and borrower notes. They calculate ratios, review trends, and identify red flags before credit committee reviews. This process is repeated for each borrower and may take significant time, create calculation errors, and delay credit decisions.

## 2. Architecture
```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	understand(understand)
	refuse(refuse)
	analyse(analyse)
	supervisor(supervisor)
	writer(writer)
	guardrail(guardrail)
	human_review(human_review)
	finalize(finalize)
	numbers(numbers)
	notes(notes)
	__end__([<p>__end__</p>]):::last
	__start__ --> understand;
	analyse --> supervisor;
	guardrail -.-> finalize;
	guardrail -.-> human_review;
	human_review --> finalize;
	notes --> supervisor;
	numbers --> supervisor;
	supervisor -.-> notes;
	supervisor -.-> numbers;
	supervisor -.-> writer;
	understand -.-> analyse;
	understand -.-> refuse;
	writer --> guardrail;
	finalize --> __end__;
	refuse --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

The request is understood, scored by rules, explained by the agent, checked by a guardrail, and risky cases go to a human.

## 3. Integration points and design decisions
The agent reads financials.csv containing three years of statement data and searches annual-report Markdown extracts. It uses tools to retrieve individual figures, calculate ratios, produce trends, search notes, and compare both companies. Production would connect these tools to an ERP or core banking system and a document store.


## 4. How to run
From the repository root, install dependencies with `pip install -r requirements.txt`. Configure the `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, and chat deployment variables in `~/labs/.env` or the repository `.env`; never place key values in this document.

Run the checker with `python day3/labs/lab7_capstone.py --kit p2_fin_statements`, or run `python day3/labs/lab7_capstone.py` and select `p2`. Start the UI with `streamlit run day3/capstone/ui.py --server.port 8502`. The main implementation is in `day3/capstone/p2_fin_statements/agent.py`, with sample data in `data/` and tests in `tests.json`.

## 5. Agentic depth
The numbers analyst uses `get_figure`, `compute_ratio`, `trend`, and `compare_companies`; the notes reader uses `search_notes`. The supervisor may chain numbers and notes for a red-flag request, then route findings to the writer. Tool results carry source tags such as `[F:...]`, `[R:...]`, `[T:...]`, and `[N:...]`, allowing the final answer to remain cited.

Ratios and trends are calculated in code with the source data. Annual report text is searched by keyword relevance, so this is a small local document retrieval workflow rather than a vector database. LangGraph's in-memory checkpointer maintains workflow state during a run, while a production deployment would replace it with persistent Postgres state.

## 6. Enterprise readiness
The lab deployment uses Azure OpenAI and sample files, while the proposed enterprise deployment could run in Azure behind a stateless API. Financial and document systems would be accessed through authenticated services, and approval state would use a durable queue and Postgres checkpointer.

The evaluation run made 48 model calls, used 17,998 tokens, and cost approximately 0.0099 USD for the complete run. Individual flow test latency ranged from 2 ms for prompt refusal to 9.465 seconds for the approval test. If the model is unavailable, deterministic figure retrieval and ratio calculations can remain available, while natural-language interpretation should fail safely or wait in a retry queue.

## 7. Governance and evaluation
Scope classification refuses unrelated and prompt-injection requests. The output guardrail checks every number above 31, allows fiscal years, and requires a match with evidence, facts, or the request within 1 percent. The approval rule sends red-flag reports and guardrail failures to a senior credit analyst, while the audit trail records routing decisions, specialist findings, tools, and approval details.

# Evaluation report — Capstone #2 Financial Statement Analyzer
Run 12 Dec 2026 14:30 · model calls 56 · tokens 21697 · ≈ 0.0120 USD

**Golden tests: 10/10 passed** · bonus 1/1

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 8916 | - |
| T2 | flow | ✅ | no | 4127 | - |
| T3 | flow | ✅ | no | 6988 | - |
| T4 | flow | ✅ | no | 8875 | - |
| T5 | flow | ✅ | yes | 10144 | - |
| T6 | flow | ✅ | yes | 8417 | - |
| T7 | flow | ✅ | no | 699 | - |
| T8 | flow | ✅ | no | 2 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |
| B1 | flow (bonus) | ✅ | no | 8494 | - |

Graph: 10 nodes (understand, refuse, analyse, supervisor, writer, guardrail, human_review, finalize, numbers, notes), 7 conditional edges. Tools: get_figure, compute_ratio, trend, compare_companies, search_notes.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: Only synthetic data and no real customer personal information are used. In production, PII masking, role-based access, secret management, trace retention controls, and encrypted storage would be required.


## 8. Limitations and next steps
The sample covers only two companies and three financial years, so production would need broader data coverage and stronger document validation. The note search is currently keyword-based rather than semantic, and the current data is static instead of being refreshed from live systems.

Next steps are to connect approved ERP and document APIs, replace the in-memory checkpointer with Postgres, and add an approval queue and role-based permissions. Further work should expand tests for each ratio and guardrail, add PII masking and tracing, and run load and model-failure tests before production deployment.
