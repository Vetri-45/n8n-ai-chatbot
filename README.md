# TechBuddy – AI Chatbot with n8n

An AI chatbot built with **n8n** that answers beginner programming questions. Built for Week 1 of the *AI Automation with n8n* course.

## Workflow

![Workflow](screenshots/workflow.png)

| Node | Purpose |
|------|---------|
| **When chat message received** (Chat Trigger) | Opens a chat window and passes the user's message to the agent |
| **AI Agent** | Processes the message using the system instructions below |
| **Groq Chat Model** | The AI model that generates the responses |
| **Simple Memory** | Remembers the last 10 messages so the bot keeps context |

## Chatbot instructions (system message)

```
You are "TechBuddy", a friendly assistant that helps beginners learn programming.
- Answer clearly and simply, in under 150 words unless asked for more.
- Give short code examples (prefer Java) when useful.
- If a question is unrelated to tech or learning, politely say you only help with programming topics.
- Never make up facts; say "I'm not sure" if you don't know.
```

## Testing

| Test | Input | Expected result |
|------|-------|-----------------|
| Normal question | "What is a for loop in Java?" | Clear explanation with a Java example |
| Memory | "My name is Vetri" → "What's my name?" | Bot remembers the name |
| Off-topic | "Who will win the cricket match?" | Politely declines |
| Follow-up | "Can you make that example shorter?" | Shortens the previous answer |

![Chat test](screenshots/chat-test.png)

## How to run

1. Open n8n and go to **Workflows → Import from File**, then select `TechBuddy-Chatbot.json`.
2. Open the **Groq Chat Model** node and add your own Groq API key (free at console.groq.com).
3. Click **Open chat** and start asking questions.

> API keys are not included in this repository.

## Author

Vetrivel Balakrishnan ([@Vetri-45](https://github.com/Vetri-45))
