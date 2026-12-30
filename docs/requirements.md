# Requirements

## Requirements and Pass Tests

| ID | Requirement | Pass Test |
|---|---|---|
| R1 | A student can type a question on the web page. | Empty input shows a message. |
| R2 | The app answers using the approved FAQ and shows the FAQ heading. | Library timing question shows the correct answer and source. |
| R3 | Unknown questions get the exact reply: "I do not know. Please contact the college office." | An unsupported question gets this exact reply. |
| R4 | If AI is unavailable, the app shows the FAQ text. | Without an AI key, FAQ text is still displayed. |
| R5 | The API key must not appear in code or GitHub. | Check that the secret key is not committed. |
| R6 | A health page shows whether the app is running. | `/health` returns status OK. |

## User Stories

- As a student, I want quick college information so that I do not need to visit the office.
- As college staff, I want answers only from the approved FAQ so that information stays correct.
- As a student, I want to see the FAQ source so that I can trust the answer.

## Approval

Status: Pending – Teacher approval not available.