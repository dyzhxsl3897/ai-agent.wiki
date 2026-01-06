## Project Overview: A LLM-Based Dialogue System Architecture

This project is fundamentally built on a large language model (LLM) architecture, where each interaction involves invoking a local LLM API to send text prompts to the model. The LLM processes the input through analytical reasoning and logical inference to generate structured responses. Below is a detailed breakdown of the system's core components and operational paradigms:

### Contextual Memory Management
To enable the model to retain memory of previous conversational rounds, the system requires manual storage of all prior dialogues. During subsequent interactions, these historical exchanges are re-fed into the LLM as contextual input. This approach ensures the model maintains awareness of the conversation flow, though it introduces overhead in managing and maintaining the dialogue history.

### System Prompt Engineering
A dedicated system prompt is created within the defined world to establish the rules governing the LLM's behavior. This prompt serves as a foundational instruction set, dictating the model's tone, constraints, and response guidelines. For example, it may enforce specific formatting rules, ethical boundaries, or domain-specific terminologies to align with the intended interaction framework.

### Role-Based Character Creation (Story Mode)
In the story mode paradigm, the system allows the creation of distinct characters with customized role definitions. Each character is assigned unique attributes such as personality traits, background narratives, and behavioral patterns. These role-based parameters enable the LLM to simulate dynamic interactions, fostering immersive storytelling or scenario-based dialogue generation.

### Agent-Driven Interaction (Agent Mode)
In the agent mode, the system modifies the system prompt to specify a structured output format (e.g., JSON). This JSON payload contains executable commands directed to a local backend API, which acts as the backend implementation (e.g., a Java or C# project). The LLM serves as a decision-making layer, analyzing user input to generate actionable instructions. The backend project then executes these commands, effectively decoupling the reasoning process from the operational execution. This architecture enables modular scalability, where the LLM handles cognitive tasks while the backend manages task-specific logic.
