# Customer Care FAQ Chatbot Prototype

A small browser-based customer-care FAQ chatbot built with HTML, CSS, and JavaScript.

## How it works

- An admin panel lets a user add question-and-answer pairs.
- The browser stores the knowledge base in local storage.
- Replies are selected by matching phrases and overlapping keywords.
- If no saved answer matches, the prototype asks the user to contact human support.

## Run locally

Open `index.html` in a modern browser. No server, package manager, or build step is required.

## Important limitation

This is a rule-based prototype, not an LLM-powered chatbot. It does not connect to an external AI service. Its knowledge base stays in the current browser, so it is not shared between devices and should not contain private or sensitive information.
