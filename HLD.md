# Background

Consider you have subscription of many Large Language Model (LLM) providers (e.g. OpenAI, Gemini, or Claude) and there you have different models as well for performing high/low reasoning tasks. Now some of your application uses some LLM provider lets say, there are three application you have, code reviewer using Claude Opus 4.8, Retrieval-Augmented Generation (RAG) application using Gemini 3.6 Flash, and research application using Gemini 3.1 Pro.

Now for each application you need to write LLM integration using the SDKs, also if some application need some fallback integration you need to write that as well. Also you need to track the LLM usage, need rate limits, for high reasoning tasks use best models and for low reasoning tasks use cheaper and faster model.

> _Incident:_ There was an outage for 2hrs on 8th Nov 2023, OpenAI API Key went down because of DDoS attack.

## Problem Statement
- **Fragmented Integration and Maintenance**, for every new LLM integration need to write the integration using the SDKs.
- **Single Point of Failure (Vendor Lock-in)**, in case of any outage from the LLM provider our application will suffers, need to implement cross LLM provider fallback mechanism.
- **Inefficient Model Routing**, there is no mechanism to intelligently route low reasoning tasks to cheaper and faster models, and high reasoning tasks to more capable and expensive models.
- **Disjointed Observability and Governance**, Tracking token usage, calculating total costs, and enforcing global rate limits is highly complex when data is scattered across multiple independent provider dashboards.
