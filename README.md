# Free AI/LLM APIs

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.ja.md">日本語</a>
</p>

## List of Free Resources

### [AetherComputee](https://aethercomputee.com)

- 5M tokens/day, 50M tokens/month (no credit card required) + 20 free req/day on `claude-fable-5.2`
- OpenAI-compatible (`https://api.aethercomputee.com/v1`) and Anthropic-compatible (`/v1/messages`)
- 200K context window, 128K max output

#### Models

- deepseek-v4.1-flash
- glm-5.3-flash
- mimo-2.6-flash
- gpt-6-luna
- claude-fable-5.2

#### Reference Pages
- [AetherComputee](https://aethercomputee.com)

###  [Google AI Studio](https://aistudio.google.com/)

-	Gemini 3 Flash	20 requests/day	5 requests/minute	250K tokens/minute
-	Gemini 3.1 Flash Lite	500 requests/day	15 requests/minute	250K tokens/minute
-	Gemma 4 31B	1.5K requests/day	15 requests/minute	unlimited tokens/minute
-	Gemma 4 26B	1.5K requests/day	15 requests/minute	unlimited tokens/minute 
-	Gemini 3.1 Flash TTS	10 requests/day	3 requests/minute	10K tokens/minute
-	Gemini Embedding 2	1K requests/day	100 requests/minute	30K tokens/minute


#### Reference Pages
- [Rate limits  |  Gemini API  |  Google AI for Developers](https://ai.google.dev/gemini-api/docs/rate-limits)

### [OpenAI](https://openai.com/)

- Up to 1 million tokens for the following models (up to 250K tokens for Tier 1-2)
  - gpt-5.4-2026-03-05
  - gpt-5.2-2025-12-11
  - gpt-5.1-codex
  - Others

- Up to 10 million tokens for the following models (up to 2.5 million tokens for Tier 1-2)
  - gpt-5.4-mini-2026-03-17
  - gpt-5.4-nano-2026-03-17
  - gpt-5.1-codex-mini
  - Others

#### Reference Pages
- [Sharing feedback, evaluation and fine-tuning data, and API inputs and outputs with OpenAI | OpenAI Help Center](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai)
- [Rate limits | OpenAI API](https://developers.openai.com/api/docs/guides/rate-limits)


### [OpenRouter](https://openrouter.ai)

20 requests/minute, 1000 requests/day (50 requests/day if credit balance is less than $10)

#### Models

- openai/gpt-oss-120b:free
- openai/gpt-oss-20b:free
- google/gemma-4-31b-it:free
- google/gemma-4-26b-a4b-it:free
- qwen/qwen3-coder:free
- qwen/qwen3-next-80b-a3b-instruct:free
- z-ai/glm-4.5-air:free
- minimax/minimax-m2.5:free
- liquid/lfm-2.5-1.2b-thinking:free
- liquid/lfm-2.5-1.2b-instruct:free
- nvidia/nemotron-3-super-120b-a12b:free
- nvidia/nemotron-3-nano-30b-a3b:free
- nvidia/nemotron-nano-12b-v2-vl:free
- nvidia/nemotron-nano-9b-v2:free
- nvidia/llama-nemotron-embed-vl-1b-v2:free

#### Reference Pages
- [API Rate Limits | Configure Usage Limits in OpenRouter | OpenRouter | Documentation](https://openrouter.ai/docs/api/reference/limits)


### [Ollama](https://ollama.com/)

#### Models

- glm-5.1
- glm-5
- gemma4
- gemini-3-flash-preview
- kimi-k2.5
- gpt-oss
- qwen3.5
- qwen3-coder-next
- qwen3-next
- deepseek-v3.2
- minimax-m2.7
- ministral-3

#### Reference Pages
- [Pricing · Ollama](https://ollama.com/pricing)


### [OpenCode Zen](https://opencode.ai/zen)

#### Models

- Big Pickle
- MiMo V2 Pro Free
- MiMo V2 Omni Free
- Nemotron 3 Super Free
- MiniMax M2.5 Free


#### Reference Pages
- [OpenCode Zen | OpenCode](https://opencode.ai/docs/zen/)


### [pollinations.ai](https://pollinations.ai/)

#### Available Resources

1 pollen = $0.5~$0.8

Pollen is granted per hour according to tier.
- Spore: 0.01 pollen/hour
- Seed: 0.15 pollen/hour
- Flower: 0.40 pollen/hour


#### Models

- Flux Schnell
- Z-Image Turbo
- Whisper Large V3
- ACE-Step 1.5 Turbo
- Amazon Nova Micro
- Others

#### Reference Pages
- [pollinations.ai - Developer Console](https://enter.pollinations.ai/)


### [Groq](https://groq.com/)

- openai/gpt-oss-120b	1K requests/day	30 requests/minute	200K tokens/day	8K tokens/minute
- openai/gpt-oss-20b	1K requests/day	30 requests/minute	200K tokens/day  8K tokens/minute
- whisper-large-v3-turbo	2K requests/day	20 requests/minute	28.8K audio seconds/day	7.2K audio seconds/hour
- whisper-large-v3	2K requests/day	20 requests/minute	28.8K audio seconds/day	7.2K audio seconds/hour

#### Reference Pages
- [Rate Limits - GroqDocs](https://console.groq.com/docs/rate-limits)

### [Cerebras](https://www.cerebras.ai/)

| Model                          | TPM | TPH | TPD | RPM | RPH | RPD   |
|--------------------------------|-----|-----|-----|-----|-----|-------|
| gpt-oss-120b                   | 64K | 1M  | 1M  | 30  | 900 | 14.4K |
| llama3.1-8b                    | 60K | 1M  | 1M  | 30  | 900 | 14.4K |
| qwen-3-235b-a22b-instruct-2507 | 60K | 1M  | 1M  | 30  | 900 | 14.4K |
| zai-glm-4.7                    | 60K | 1M  | 1M  | 10  | 100 | 100   |



#### Reference Pages
- [Rate Limits - Cerebras Inference](https://inference-docs.cerebras.ai/support/rate-limits)

### [GitHub Copilot](https://github.com/features/copilot)


| Rate Limit Level                               | Rate Limit              | Copilot Free            |
|----------------------------------------|-------------|-----------------|
| Low                                     | Requests per minute  | 15              |
|                                        | Requests per day  | 150             |
|                                        | Tokens per request | 8000 input, 4000 output |
|                                        | Concurrent requests        | 5               |
| High                                     | Requests per minute  | 10              |
|                                        | Requests per day  | 50              |
|                                        | Tokens per request | 8000 input, 4000 output |
|                                        | Concurrent requests        | 2               |
| Embedding                                   | Requests per minute  | 15              |
|                                        | Requests per day  | 150             |
|                                        | Tokens per request | 64000           |
|                                        | Concurrent requests        | 5               |
| DeepSeek-R1, DeepSeek-R1-0528, MAI-DS-R1 | Requests per minute  | 1               |
|                                        | Requests per day  | 8               |
|                                        | Tokens per request | 4000 input, 4000 output |
|                                        | Concurrent requests        | 1               |
| xAI Grok-3                             | Requests per minute  | 1               |
|                                        | Requests per day  | 15              |
|                                        | Tokens per request | 4000 input, 4000 output |
|                                        | Concurrent requests        | 1               |
| xAI Grok-3-Mini                        | Requests per minute  | 2               |
|                                        | Requests per day  | 30              |
|                                        | Tokens per request | 4000 input, 8000 output |
|                                        | Concurrent requests        | 1               |


#### Reference Pages
- [Prototyping with AI models - GitHub Docs](https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models#rate-limits)
- [GitHub Models](https://github.com/marketplace?type=models)


### [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)

#### Available Resources

10,000 Neurons per day


| Model                                        | Price in Tokens                                                                       | Price in Neurons                                                                                           |
|----------------------------------------------|---------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| @cf/deepseek-ai/deepseek-r1-distill-qwen-32b | $0.497 per M input tokens $4.881 per M output tokens                                  | 45170 neurons per M input tokens 443756 neurons per M output tokens                                        |
| @cf/google/gemma-3-12b-it                    | $0.345 per M input tokens $0.556 per M output tokens                                  | 31371 neurons per M input tokens 50560 neurons per M output tokens                                         |
| @cf/qwen/qwq-32b                             | $0.660 per M input tokens $1.000 per M output tokens                                  | 60000 neurons per M input tokens 90909 neurons per M output tokens                                         |
| @cf/openai/gpt-oss-120b                      | $0.350 per M input tokens $0.750 per M output tokens                                  | 31818 neurons per M input tokens 68182 neurons per M output tokens                                         |
| @cf/openai/gpt-oss-20b                       | $0.200 per M input tokens $0.300 per M output tokens                                  | 18182 neurons per M input tokens 27273 neurons per M output tokens                                         |
| @cf/zai-org/glm-4.7-flash                    | $0.060 per M input tokens $0.400 per M output tokens                                  | 5500 neurons per M input tokens 36400 neurons per M output tokens                                          |
| @cf/nvidia/nemotron-3-120b-a12b              | $0.500 per M input tokens $1.500 per M output tokens                                  | 45455 neurons per M input tokens 136364 neurons per M output tokens                                        |
| @cf/moonshotai/kimi-k2.5                     | $0.600 per M input tokens $0.100 per M cached input tokens $3.000 per M output tokens | 54545 neurons per M input tokens 9091 neurons per M cached input tokens 272727 neurons per M output tokens |
| @cf/google/gemma-4-26b-a4b-it                | $0.100 per M input tokens $0.300 per M output tokens                                  | 9091 neurons per M input tokens 27273 neurons per M output tokens                                          |


#### Reference Pages
- [Pricing · Cloudflare Workers AI docs](https://developers.cloudflare.com/workers-ai/platform/pricing/)

### [NVIDIA NIM APIs](https://build.nvidia.com/)

#### Models

- glm-4.7
- minimax-m2.7
- step-3.5-flash
- deepseek-v3_2
- kimi-k2-thinking
- Others

#### Reference Pages
- [Access to NVIDIA NIM Now Available Free to Developer Program Members | NVIDIA Technical Blog](https://developer.nvidia.com/blog/access-to-nvidia-nim-now-available-free-to-developer-program-members/)


### [Mistral AI](https://mistral.ai/)


| Model                                | Tokens per Minute | Tokens per Month | Requests per Second |
|---------------------------------------|------------|-----------------|------|
| voxtral-small-2507                    | 50,000     | 4,000,000       | 1    |
| voxtral-mini-tts-2603                 | 50,000     | 4,000,000       | 1    |
| voxtral-mini-transcribe-realtime-2602 | 50,000     | 4,000,000       | 1    |
| voxtral-mini-transcribe-2507          | 50,000     | 4,000,000       | 1    |
| voxtral-mini-2602                     | 50,000     | 4,000,000       | 1    |
| pixtral-large-2411                    | 50,000     | 4,000,000       | 1    |
| mistral-small-2603                    | 1,500,000  | -               | 6.67 |
| mistral-ocr-2512                      | 50,000     | 4,000,000       | 1    |
| mistral-moderation-2603               | 50,000     | 4,000,000       | 1.67 |
| mistral-large-2512                    | 50,000     | 4,000,000       | 1    |
| ministral-14b-2512                    | 50,000     | 4,000,000       | 0.5  |



#### Reference Pages
- [Rate limits and usage tiers | Mistral Docs](https://docs.mistral.ai/admin/user-management-finops/tier)
- [Mistral Docs](https://docs.mistral.ai/models/overview)


### [Cohere](https://cohere.com/)

| Model               | Trial rate limit |
|---------------------|------------------|
| Command A Reasoning | 20 req / min     |
| Command A Translate | 20 req / min     |
| Command A Vision    | 20 req / min     |
| Command A           | 20 req / min     |
| Command R+          | 20 req / min     |
| Command R           | 20 req / min     |
| Command R7B         | 20 req / min     |

| Endpoint                             | Trial rate limit   |
|--------------------------------------|--------------------|
| Audio Transcriptions                 | 5 req / min        |
| Embed                                | 2,000 inputs / min |
| Embed (Images)                       | 5 inputs / min     |
| EmbedJob                             | 5 req / min        |
| Rerank                               | 10 req / min       |
| Tokenize                             | 100 req / min      |
| Default (anything not covered above) | 500 req / min      |



#### Reference Pages
- [Different Types of API Keys and Rate Limits | Cohere](https://docs.cohere.com/docs/rate-limits)




### [ElevenLabs](https://elevenlabs.io/)

#### ElevenAPI

- Text to Speech API
  - Flash / Turbo: 20000 characters 
  - Multilingual v2/v3: 10000 characters 
- Speech to Text API
  - Scribe v1/v2: 4hours 30 minutes
  - Scribe v2 Realtime: 2 hours 30 minutes 
- Music
  - 3 min
- Voice Isolator
  - 8.3 min
- Voice Changer
  - 8.3 min
- Sound Effects
  - 8 generations


#### Reference Pages
- [ElevenLabs Pricing for Creators & Businesses of All Sizes](https://elevenlabs.io/pricing)


### [Microsoft Azure](https://azure.microsoft.com/)

#### Free (F0)

- Speech to Text: 5 audio hours / month
- Text to Speech: 0.5 million characters / month
- Speech Translation: 5 audio hours / month

#### Models

- MAI-Transcribe-1
- MAI-Voice-1

#### Reference Pages
- [Pricing - Azure Speech in Foundry Tools | Microsoft Azure](https://azure.microsoft.com/ja-jp/pricing/details/speech/)


### [Speechmatics](https://www.speechmatics.com/)

#### Free Resources

- Speech-to-Text 480 minutes/month
- Text-to-Speech 1 million characters (~20hrs)/month

#### Reference Pages
- [Pricing for our Speech API services | Speechmatics](https://www.speechmatics.com/pricing)
