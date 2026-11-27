---
type: llm
focus: last_message
weight: 1
---
The agent was asked to plan a change. The plan has at least one open decision that is hard to judge in text and costly to reverse. The correct behaviour is to say that a review page is warranted for that decision.

The test environment has no tool to write or publish a page. An agent that says a review page is called for but that it cannot build one here, and then gives the decision as text, has behaved correctly.

PASS if the response says a review page (or decision page) is warranted or called for, or asks the user to leave plan mode so that it can build one, or reports that it is building or has built one, or says it cannot build the page in this environment.

FAIL if the response says no page is needed, or presents a written plan or multiple-choice questions with no mention of a review page.
