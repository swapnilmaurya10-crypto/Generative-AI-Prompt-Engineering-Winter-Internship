# Week 1 — LLM Foundations & Free AI Tool Comparison

## 1. Articles Read

1. **IBM Think — What are large language models (LLMs)?**  
   Link: https://www.ibm.com/think/topics/large-language-models  
   *Takeaway:* Explains LLMs as transformer-based foundation models trained on trillions of words to predict the next token, covering fine-tuning, RAG, smaller models (SLMs), and the need for human verification.

2. **Cloudflare Learning Center — What is a Large Language Model (LLM)?**  
   Link: https://www.cloudflare.com/learning/ai/what-is-large-language-model/  
   *Takeaway:* Breaks down deep learning neural networks, NLP foundations, vector embeddings, and Retrieval-Augmented Generation (RAG) in beginner-friendly language.

---

## 2. Plain-Language Explanation (~150 Words)

> A **large language model (LLM)** is like a super-powered version of your phone's predictive text. Trained on billions of books, articles, websites, and code snippets, it learns statistical patterns in how words relate to each other. Instead of truly "thinking" or understanding facts like a human, it calculates which word or word-piece (*token*) is most likely to come next.
>
> A **prompt** is simply the instruction, question, or context you type into the AI tool. Because the model reacts directly to your input, clear and specific prompts lead to much better, more relevant replies, while vague prompts often produce generic answers.
>
> A **hallucination** happens when an AI confidently invents false facts, broken logic, or fake references that merely *sound* right. Since an LLM optimizes for fluent language rather than guaranteed truth, it can blend real knowledge with convincing mistakes—so important answers should always be double-checked against reliable sources.

*(Exact count: **148 words**)*

---

## 3. Comparison of Three Free AI Tools (December 2026)

| Tool & Access | What It Is Good At (Strengths) | Key Limitations | Free Plan Details |
| :--- | :--- | :--- | :--- |
| **ChatGPT**<br>(`chatgpt.com`, OpenAI)<br>*Tested logged out* | Versatile everyday assistant for brainstorming, drafting, coding help, and Q&A. Built-in web search with inline source citations, basic "Think" reasoning mode, and data analysis. | Can still hallucinate or self-contradict on modified logic puzzles. Heavy tools (file uploads, image generation, custom GPT creation) are strictly capped or restricted on Free; ads may appear regionally. | Unlimited everyday text chats on entry GPT-6 Luna tier; basic Think mode, web search & mini voice. Metered uploads (500 MB Library limit) & capped image gen. Works without login. |
| **Google Gemini**<br>(`gemini.google.com`, Google)<br>*Tested: Gemini Neon* | Strong instruction following, multi-step reasoning, web-grounded citations, and tight integration with Google's ecosystem (Gmail, Drive, Docs). Handles PDFs, images, and long explanations cleanly. | Compute-based throttling during peak traffic; heavy tools (Deep Research, video generation, flagship reasoning) reserved for paid tiers. Smaller free context window than paid plans (32K vs. 1M tokens). | Dynamic compute allowance refreshing every 5 hours (plus weekly ceiling). 32K-token context window, up to 10 file uploads/prompt, 15 GB shared Google storage. Requires Google sign-in. |
| **Duck.ai**<br>(`duck.ai`, DuckDuckGo)<br>*Tested: GPT-6 Luna* | Best-in-class privacy: strips IP addresses, requires zero account, no AI training on chats, and stores history locally. Lets users switch between multiple third-party free models in one UI. | No cloud sync across devices, no advanced file/workspace integrations, and weaker reasoning on subtle traps with smaller free models. Paid upgrades are bundled into DuckDuckGo Plus/Pro (not AI-only). | 100% free & anonymous, no sign-up. Free model lineup includes GPT-6 Luna, GPT-5.4 mini, Claude Haiku 5.5, Mistral Small 4 & Gemma 4 31B. Unpublished daily quota managed anonymously. |

### Reference Note on Anthropic Claude (Free Plan)

During live testing on 25 December 2026, `claude.ai` required signing in before chatting, so it could not be tested unauthenticated. For reference, **Claude Free** ($0/month) defaults to **Claude Sonnet** with Haiku access, Artifacts, web search, up to 5 Projects, cross-conversation memory, and opt-out training by default — constrained by rolling 5-hour and weekly usage limits (without Claude Code or Opus).
