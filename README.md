# AI Agent Workflow Automation for Lead Processing

This project implements an AI-driven workflow using n8n to automate the handling of incoming leads. The system classifies leads, extracts key information, stores the data, and sends an automated, context-aware response. It is designed with robust error handling and clear strategies to ensure reliable and professional communication.

## Workflow Overview

The automation is built in n8n and orchestrates several services to process incoming leads from a webhook. The lead message is classified, parsed, and stored, and an appropriate response is generated and sent back.

### Core Components

| Node Name             | Type                    | Purpose                                                                                                                                |
| --------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 📩 Webhook Receiver   | `Webhook`               | Accepts incoming lead data via a `POST` request to the `/lead-receiver` endpoint.                                                      |
| 🕵️ Classifier         | `AI Agent` / `Ollama`   | **(AI Agent1 in diagram)** Classifies the lead message into one of three categories: **Sales**, **Support**, or **Spam**.               |
| 🔧 JSON Parser        | `Code`                  | Parses the JSON output from the Classifier, validates the extracted fields, calculates a confidence score, and structures the final data.  |
| 💾 Leads              | `Data Table`            | Stores the structured lead data, including intent, name, company, requirement, confidence score, and status.                           |
| 🤖 Response Generator | `AI Agent` / `Ollama`   | **(AI Agent in diagram)** Generates a personalized, professional response based on the classified intent and extracted lead details. |
| 📤 Webhook Response   | `Respond to Webhook`    | Sends the AI-generated reply back to the source that triggered the webhook.                                                            |
| 🔄 Error Handling     | `If` / `Wait` / `Code`  | Manages failures in the primary flow, implementing a retry mechanism and a final fallback response.                                    |

### Logical Flow

1.  **Lead Ingestion**: A lead is submitted to the `📩 Webhook Receiver` endpoint.
2.  **Intent Classification**: The message is sent to the `🕵️ Classifier` (AI Agent1), which analyzes the text and returns a JSON object containing the `intent`, `name`, `company`, and `requirement`.
3.  **Data Structuring**: The `🔧 JSON Parser` node receives the classifier's output. It validates the JSON, handles potential parsing errors, sets default values for missing fields, and calculates a `confidence` score. The lead `status` is set to `new` or `ignored` (for Spam).
4.  **Data Storage**: The structured data is saved to the `Leads` Data Table.
5.  **Response Generation**: The structured data is passed to the `🤖 Response Generator` (AI Agent), which uses a separate, detailed prompt to craft a warm and professional reply tailored to the lead's intent.
6.  **Response Delivery**: The `📤 Webhook Response` node sends the generated message back to the client.
7.  **Error Path**: If the initial classification or response generation fails, the `🔍 Check Retryable Error` node initiates a retry sequence. It waits for 5 seconds before attempting the process again. If it continues to fail, a `🔄 Fallback Response` is sent to ensure the lead receives a confirmation.

## Prompt Strategy

A multi-prompt strategy is used to separate the distinct tasks of **classification** and **response generation**. This improves accuracy and reduces the cognitive load on a single model, allowing each AI agent to specialize.

### 1. Classifier Prompt (`AI Agent1`)

The first prompt is engineered for structured data extraction and classification. Its key features are:

> **Task Definition**: Clearly instructs the AI to act as a lead classification assistant for "Mysoft Heaven (BD) Ltd."
> **Output Constraint**: Mandates the output to be **only a valid JSON object**. This is critical for programmatic parsing in the next step.
> **Field Specification**: Defines the exact fields to extract: `intent`, `name`, `company`, and `requirement`.
> **Intent Enumeration**: Limits the `intent` field to one of three possible values: `Sales`, `Support`, or `Spam`.
> **Null Handling**: Explicitly tells the model to use `null` when a name or company is not found.
> **Example-Driven Format**: Provides a clear example of the expected JSON output, which helps the model adhere to the desired structure.

### 2. Response Generator Prompt (`AI Agent`)

The second prompt is focused on generating human-like, professional communication.

> **Persona and Tone**: Sets the persona by stating, "You are generating an automated reply for Mysoft Heaven (BD) Ltd." and enforces a "warm and professional" tone.
> **Strict Output Rules**: Imposes constraints on the output, such as a maximum of 3 sentences and under 80 words, and forbids the use of placeholders.
> **Behavioral Logic**: Uses conditional logic based on the `intent` to guide the response content. For example, a "Sales" lead gets a different response than a "Support" lead.
> **Data Injection**: The prompt dynamically injects the extracted `intent`, `name`, `company`, and `requirement` from the previous steps to create a personalized message.

## Hallucination Reduction

Hallucinations are minimized through several targeted strategies:

1.  **Constrained Prompts**: Both prompts are highly specific and restrictive. By defining the exact output format (JSON), limiting classification categories, and setting rules for response length and content, the model has less freedom to generate irrelevant or fabricated information.

2.  **Separation of Concerns**: By using two specialized AI agents, we avoid a single, overly complex prompt. The `Classifier` is focused solely on data extraction, while the `Response Generator` is focused on polite conversation. This reduces the risk of the model mixing tasks, such as embedding a conversational greeting within its JSON output.

3.  **Example-Based Learning**: The `Classifier` prompt includes a perfect example of the desired output. This one-shot learning approach is highly effective at guiding the model to produce a predictable and correctly formatted JSON structure.

4.  **Data Validation**: The `🔧 JSON Parser` node acts as a programmatic check on the AI's output. It wraps the parsing in a `try...catch` block, which inherently validates the JSON structure. If the AI hallucinates and produces malformed JSON, the code catches the error and proceeds to a fallback state, preventing the workflow from failing.

## Error-Handling Approach

The workflow incorporates a multi-layered error-handling strategy to ensure resilience.

1.  **Parsing and Validation Failure**: The `🔧 JSON Parser` includes a `try...catch` block. If the AI's output is not valid JSON or if key fields are missing, the code gracefully handles the error. It creates a default object with an `intent` of `Unknown` and a low `confidence` score, ensuring the workflow can continue without crashing.

2.  **Retry Mechanism**: The main workflow path includes a `🔍 Check Retryable Error` `If` node. This node, in conjunction with the `⏳ Wait 5 Seconds` node, creates a simple retry loop. If an error is detected (e.g., the AI model is temporarily unavailable), the workflow waits for 5 seconds and then re-triggers the `AI Agent1` for another attempt. This handles transient network issues or temporary model failures.

3.  **Fallback Response**: If the retry mechanism fails after its attempts, the workflow diverts to the `🔄 Fallback Response` node. This `Code` node generates a generic but professional confirmation message. This ensures that even if the AI processing fails completely, the end-user still receives an acknowledgment that their message was received, preventing a silent failure and poor user experience.
