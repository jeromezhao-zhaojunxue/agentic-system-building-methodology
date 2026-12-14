# Agentic System Building Methodology

How do you turn a business requirement into a reliable agentic system?

**Agentic System Building Methodology** introduces two foundational concepts—the **Agent Loop** and **Harness Engineering**—along with **six implementation steps** to help enterprises build AI agents that operate reliably, effectively, and safely while delivering tangible business value.

`Agent Loop` `Harness Engineering` `Multi-Agent Orchestration` `Guardrails` `Evaluation`

https://github.com/user-attachments/assets/91fc4947-938a-4ca4-9fed-257aac4f7e9e

**[▶ Watch in HD](https://jeromezhao-zhaojunxue.github.io/agentic-system-building-methodology/)** · [Download slides](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/Agentic-System-Building-Methodology.pptx) · [Word transcript](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/Agentic-System-Building-Methodology.docx) · [Captions (SRT)](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/English.srt) · [Captions (VTT)](https://github.com/jeromezhao-zhaojunxue/agentic-system-building-methodology/raw/refs/heads/main/docs/English.vtt)

## Course outline

| Start | Topic | What you’ll learn |
| --- | --- | --- |
| 00:00 | Introduction | Get an overview of the methodology and how its two core concepts guide the six implementation steps. |
| 00:48 | Agent Loop | Learn how an agent acts toward a goal, observes the result, and decides whether to stop or continue. |
| 03:00 | Harness Engineering | Learn how to design the tools, permissions, and feedback mechanisms that help agents work together safely. |
| 05:25 | Six Implementation Steps | Follow six steps to build a reliable, effective, and safe agentic system, from defining business goals to evaluating and improving the system. |

## Example · Handling a missing delivery

A customer asks for a refund on an order that never arrived. The customer service agent asks the order agent to verify ownership and the logistics agent to check delivery status. The refund agent checks eligibility and requests human approval above a set amount.

**What happens if a tool times out?** The agent can retry a delivery lookup. Before retrying a refund, it must check whether the payment already went through. That distinction prevents a network failure from turning into a duplicate payment.

[Jerome Zhao](https://github.com/jeromezhao-zhaojunxue) · [Explore FormToPart Studio](https://github.com/jeromezhao-zhaojunxue/formtopart-studio)
