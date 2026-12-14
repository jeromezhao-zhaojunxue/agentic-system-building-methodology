# Agentic System Building Methodology

How do you turn a business requirement into a reliable agentic system?

This 11-minute video introduces two foundational concepts for building agentic systems—the **Agent Loop** and **Harness Engineering**. It then walks you through **six implementation steps** using customer service examples, from looking up an order to deciding when a refund needs human approval.

`Agent Loop` `Harness Engineering` `Multi-Agent Orchestration` `Guardrails` `Evaluation`

https://github.com/user-attachments/assets/91fc4947-938a-4ca4-9fed-257aac4f7e9e

**[▶ Watch in HD](https://jeromezhao-zhaojunxue.github.io/agentic-system-building-methodology/)** · [Download slides](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/Agentic-System-Building-Methodology.pptx) · [Captions (SRT)](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/English.srt) · [Captions (VTT)](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/English.vtt) · [Word transcript](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/Agentic-System-Building-Methodology.docx)

## Course outline

| Start | Topic | What you’ll learn |
| --- | --- | --- |
| 00:00 | Business goals | Define the outcome you want the agent to deliver. |
| 00:48 | Agent loop | Use the result of an order lookup to decide when to stop or ask for clarification. |
| 03:00 | Harness engineering | Coordinate tools, permissions, context, tracing and recovery. |
| 05:25 | Six implementation steps | Clarify goals, build agents, orchestrate them, define tools, set boundaries, and evaluate and improve the system. |

## Example · Handling a missing delivery

A customer asks for a refund on an order that never arrived. The customer service agent asks the order agent to verify ownership and the logistics agent to check delivery status. The refund agent checks eligibility and requests human approval above a set amount.

**What happens if a tool times out?** The agent can retry a delivery lookup. Before retrying a refund, it must check whether the payment already went through. That distinction prevents a network failure from turning into a duplicate payment.

[Jerome Zhao](https://github.com/jeromezhao-zhaojunxue) · [Explore FormToPart Studio](https://github.com/jeromezhao-zhaojunxue/formtopart-studio)
