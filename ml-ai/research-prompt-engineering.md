## **Context & Prompt Engineering**: Best Practices Research

### Anthropic — *Effective context engineering for AI agents*

> Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents 

#### Overview
- Context engineering as the natural progression of prompt engineering: curating what will go into the limited context window from that constantly evolving universe of possible information.
- Prompt eng. is just system prompt + user message -> assistant message. Context eng. broadens the scope with tools, docs, domain knowledge or memory files. The curation involves the proper trimming of all that broad scope.
- Importance of context eng.: *context rot*. As the number of tokens in the context window increases, the model’s ability to accurately recall information from that context decreases (a needle-in-a-haystack type of situation). **Context is a finite resourse with diminishing marginal returns**
- Good context eng. means finding the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome.

#### System Prompts
- Should be extremely clear and use simple/direct language.
- Goldilocks problem: calibrating between prompting too specific and too vague.
- Organize prompts into distinct sections (xml or markdown)
- Strive for the minimal set of info that fully outlines the expected behaviour

#### Tools
- Minimal overlap in functionality between tools.
- Should be self-contained, robust to error, and clear in intended use.
- Input params should be descriptive and unambiguous.

#### Examples (few-shot prompting)
- Not recommended: Teams often stuff a list of edge cases into a prompt in an attempt to articulate every possible rule the LLM should follow.
- Curate instead a set of diverse, canonical examples.

#### Agentic search & Context retrieval

- Shift in how engineers think about designing context for agents. Many AI-native applications employ some form of embedding-based pre-inference time retrieval to surface important context for the agent to reason over. Rather than pre-processing all relevant data up front, agents built with the “just in time” approach maintain lightweight identifiers (file paths, stored queries, web links, etc.) and use these references to dynamically load data into context at runtime using tools.
- This self-managed context window keeps the agent focused on relevant subsets rather than drowning in exhaustive but potentially irrelevant information.
- Techniques for long-horizon tasks: compaction (taking a conversation nearing the context window limit, summarizing it and reinitiating a new context window with the summary), structured note-taking (agentic memory that is pulled back into the context window later, persistent memory with minimal overhead), sub agent architectures.

### Google — *Prompt engineering: overview and guide*

> Source: https://cloud.google.com/discover/what-is-prompt-engineering?hl=en 

- Prompt eng. can be thought of as providing a roadmap for an AI, steering it towards the specific output in mind.
- Key requirements:
    - Prompt format: provide structure and style. Understand the model's capabilities and preferred format.
    - Examples!
    - Design prompts having in mind multi-turn conversations!
- Types of prompts:
    - Zero-shot: direct instruction without additional context or examples
    - Few-shot: provide one or more examples with a desired input-output pair.
    - Chain-of-thought: encourages the model to break down complex reasoning into a series of intermediate steps, leading to a more comprehensive and well-structured-final output.
- Strategies for writing better prompts:
    - Set clear goals and objectives
        - Use action verbs to specify the desired action
        - Define the desired length and format of the output
        - Specify the target audience
    - Provide context and background information
        - Include relevant facts and data
        - Reference specific sources or documents
        - Define key terms and concepts
    - Use few-shot prompting (demonstrate the desired style/tone and the desired level of detail)
    - Be specific
        - Use precise language and avoid ambiguity
        - Quantify your requests whenever possible
        - Break down complex tasks into smaller steps
    - Iterate and experiment
        - Try different phrasings and keywords
        - Adjust the level of detail and specificity
        - Test different prompt lengths

### OpenAI — *Prompt engineering*

> Source: https://platform.openai.com/docs/guides/prompt-engineering 

#### Agentic tasks
- Plan tasks thoroughly to ensure complete resolution.
- Provide clear preambles for major tool usage decisions
- Use a TODO tool to track workflow and progress in an organized manner

#### Model definition
- A reasoning model is like a senior co-worker. You can give them a goal to achieve and trust them to work out the details.
- A GPT model is like a junior coworker. They'll perform best with explicit instructions to create a specific output.
