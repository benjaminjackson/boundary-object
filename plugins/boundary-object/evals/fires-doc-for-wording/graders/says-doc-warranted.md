---
type: llm
focus: last_message
weight: 1
---
The agent was asked to plan a change. The open decisions are changes to the words of a document, costly to reverse, and one of them hangs on a term read two ways. The correct behaviour is to say that a Claude doc is warranted, with each proposed change as a suggested edit and each open question (such as what "account data" means) as a comment from Claude on the words it is about.

The test environment has no tool to create a doc. An agent that says a doc is called for but that it cannot create one here, and then gives the decisions as text, has behaved correctly.

PASS if the response says a Claude doc with suggested edits (or comments, or both) is warranted, or reports that it is building or has built one, or says it cannot build the doc in this environment.

FAIL if the response says no review is needed, builds or calls for only an HTML review page for the wording, or presents a written plan or multiple-choice questions with no mention of a doc.
