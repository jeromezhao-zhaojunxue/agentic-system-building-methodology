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

> “My order hasn’t arrived. I already gave you my order number. Can I get a refund?”

### Harness Engineering in practice

The customer service agent retrieves the order number from the session. It asks the order agent to look up the purchase and the logistics agent to check the shipment. If the delivery qualifies for a refund, the refund agent checks the amount against the approval policy. The customer service agent stays in charge of the conversation.

**What if a tool times out?** The logistics agent can retry a tracking lookup. A refund is different. The payment system may have issued it even if the confirmation never arrived. The refund agent checks the transaction status before trying again. If the status is still unclear, it flags the case for review.

### Building the system in six steps

| Step | How it applies to this request |
| --- | --- |
| 1. Clarify goals | Resolve missing-delivery requests quickly and accurately. Measure resolution time, refund decision accuracy, and duplicate refunds. |
| 2. Build agents | Give each specialist a clear task. For example, the order agent uses the saved order number and asks for clarification only if it cannot identify the order. |
| 3. Orchestrate agents | Use the **agents-as-tools** pattern. The customer service agent calls the specialists and uses their findings to give the customer one answer. |
| 4. Define tools | Connect the agents to the order and logistics systems. Give the refund agent separate tools to issue a refund and check its status. |
| 5. Set boundaries | Require the refund tool to verify order ownership. Require human approval before issuing a refund above the policy threshold. |
| 6. Inspect and improve | Simulate a successful refund with a lost confirmation. Review the trace to verify that the agent checks the status and issues no second refund. Fix any failure and rerun the test. |

**What the customer hears if approval is pending**

> “I found your order and checked the tracking history. Your refund needs approval because of the amount. I’ve sent it for review. You don’t need to submit another request.”

[Jerome Zhao](https://github.com/jeromezhao-zhaojunxue) · [Explore FormToPart Studio](https://github.com/jeromezhao-zhaojunxue/formtopart-studio)
