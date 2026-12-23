# AI Multi-Agent Platform

A production-ready, browser-based Generative AI + Multi-Agent platform built with Next.js 15, Tailwind CSS, Vercel AI SDK, LangGraph.js, and WebLLM.

## Features

- **ChatGPT-style interface** with streaming responses, markdown & code highlighting
- **Dual LLM Engine**
  - **Browser Mode**: Run lightweight open-source models directly in the browser via `@mlc-ai/web-llm` + WebGPU
  - **Cloud Mode**: Heavy models (Llama 3, Qwen, DeepSeek, GPT-4o) via OpenRouter / Groq
- **Multi-Agent System**: Researcher, Coder, and Reviewer agents that plan, search the web, and analyze files
- **Client-side RAG**: Upload PDFs / text files → local vector search (no data leaves the browser unless you choose cloud mode)
- **Live Agent Workspace**: Real-time view of agent thinking, tool calls, and intermediate results

## Tech Stack

| Layer              | Technology                          |
|--------------------|-------------------------------------|
| Frontend           | Next.js 15 (App Router) + Tailwind  |
| Streaming          | Vercel AI SDK                       |
| Browser LLM        | @mlc-ai/web-llm                     |
| Multi-Agent        | LangGraph.js + Vercel AI Tools      |
| Search             | Tavily / Serper                     |
| Styling            | Tailwind CSS + Radix UI primitives  |

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-multi-agent-platform.git
cd ai-multi-agent-platform
