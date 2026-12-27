# Forward Deployed Engineer for AI agents and ML models

I’m Miyuru Sanjana. I work with the people who have the problem, then build the agent or model that fixes it, inside the systems they already use. At XGen Group I’m a Senior Software Engineer, where I designed an AI workflow engine for loan collections and built an MCP server for the loan system.

**[Case studies](https://www.msanjana.com/case-studies)** &nbsp;·&nbsp; **[Open model](https://huggingface.co/sinhala-mmlu/gemma-4-e4b-sinhala-mmlu)** &nbsp;·&nbsp; **[Open code](https://github.com/MS-Rex/nexora-app)** &nbsp;·&nbsp; **[msanjana.com](https://www.msanjana.com)**

## How I put a voice agent together

<p>
<a href="https://www.msanjana.com/case-studies#enterprise-voice">
<picture>
  <source media="(max-width: 1011px)" srcset="assets/voice-agent-phone.svg">
  <img src="assets/voice-agent.svg" width="100%" alt="Diagram of a voice agent. A call passes through five steps: the phone line (SIP or WhatsApp), turn detection (Silero VAD), speech to text (Deepgram), a language model picked for the job, and text to speech (Cartesia). One realtime model, OpenAI Realtime or Gemini Live, can replace the last three. LiveKit or Pipecat runs the call. The tools use FastAPI, Qdrant and Postgres, behind an identity check in code. Terraform sets it up on GCP, AWS or Azure.">
</picture>
</a>
</p>

The identity check runs in code, not in the prompt, so a caller can’t talk their way past it. I also time every turn. In one audit, about 60% of the caller’s wait was [turn detection, not the model](https://www.msanjana.com/case-studies#voice-latency), so I tuned that first.

## Stack

<table>
<tr><td width="846">
<b>Voice agents</b><br>
<picture><img src="assets/logos/livekit.svg" height="36" align="top" alt="LiveKit"></picture>
<picture><img src="assets/logos/pipecat.svg" height="36" align="top" alt="Pipecat"></picture>
<picture><img src="assets/logos/openai.svg" height="36" align="top" alt="OpenAI Realtime"></picture>
<picture><img src="assets/logos/gemini.svg" height="36" align="top" alt="Gemini Live"></picture>
<picture><img src="assets/logos/deepgram.svg" height="36" align="top" alt="Deepgram"></picture>
<picture><img src="assets/logos/cartesia.svg" height="36" align="top" alt="Cartesia"></picture>
<picture><img src="assets/logos/silero.svg" height="36" align="top" alt="Silero VAD"></picture>
</td></tr>
<tr><td width="846">
<b>Models and agents</b><br>
<picture><img src="assets/logos/pytorch.svg" height="36" align="top" alt="PyTorch"></picture>
<picture><img src="assets/logos/hugging-face.svg" height="36" align="top" alt="Hugging Face"></picture>
<picture><img src="assets/logos/gemma.svg" height="36" align="top" alt="Gemma"></picture>
<picture><img src="assets/logos/vllm.svg" height="36" align="top" alt="vLLM"></picture>
<picture><img src="assets/logos/litellm.webp" height="36" align="top" alt="LiteLLM"></picture>
<picture><img src="assets/logos/adk.svg" height="36" align="top" alt="Google ADK"></picture>
<picture><img src="assets/logos/firecrawl.svg" height="36" align="top" alt="Firecrawl"></picture>
</td></tr>
<tr><td width="846">
<b>Vision</b><br>
<picture><img src="assets/logos/ultralytics.webp" height="36" align="top" alt="Ultralytics YOLO"></picture>
<picture><img src="assets/logos/paddleocr.svg" height="36" align="top" alt="PaddleOCR"></picture>
<picture><img src="assets/logos/opencv.svg" height="36" align="top" alt="OpenCV"></picture>
</td></tr>
<tr><td width="846">
<b>Backend and data</b><br>
<picture><img src="assets/logos/python.svg" height="36" align="top" alt="Python"></picture>
<picture><img src="assets/logos/fastapi.svg" height="36" align="top" alt="FastAPI"></picture>
<picture><img src="assets/logos/postgres.svg" height="36" align="top" alt="Postgres"></picture>
<picture><img src="assets/logos/qdrant.svg" height="36" align="top" alt="Qdrant"></picture>
<picture><img src="assets/logos/mongodb.svg" height="36" align="top" alt="MongoDB"></picture>
<picture><img src="assets/logos/websocket.svg" height="36" align="top" alt="WebSockets"></picture>
</td></tr>
<tr><td width="846">
<b>Web and cloud</b><br>
<picture><img src="assets/logos/nextjs.svg" height="36" align="top" alt="Next.js"></picture>
<picture><img src="assets/logos/react.svg" height="36" align="top" alt="React"></picture>
<picture><img src="assets/logos/terraform.svg" height="36" align="top" alt="Terraform"></picture>
<picture><img src="assets/logos/gcp.svg" height="36" align="top" alt="GCP"></picture>
<picture><img src="assets/logos/aws.svg" height="36" align="top" alt="AWS"></picture>
<picture><img src="assets/logos/azure.svg" height="36" align="top" alt="Azure"></picture>
</td></tr>
<tr><td width="846">
<b>Mobile</b><br>
<picture><img src="assets/logos/flutter.svg" height="36" align="top" alt="Flutter"></picture>
<picture><img src="assets/logos/dart.svg" height="36" align="top" alt="Dart"></picture>
<picture><img src="assets/logos/bloc.svg" height="36" align="top" alt="BLoC"></picture>
<picture><img src="assets/logos/kotlin.svg" height="36" align="top" alt="Kotlin"></picture>
<picture><img src="assets/logos/jetpack-compose.svg" height="36" align="top" alt="Jetpack Compose"></picture>
<picture><img src="assets/logos/swift.svg" height="36" align="top" alt="Swift"></picture>
<picture><img src="assets/logos/swiftui.webp" height="36" align="top" alt="SwiftUI"></picture>
</td></tr>
</table>

## An open model you can run

[Gemma 4 E4B SinhalaMMLU](https://huggingface.co/sinhala-mmlu/gemma-4-e4b-sinhala-mmlu) answers Sinhala school exam questions. My team, Team Rexx, came first in the SinhalaMMLU shared task at ICTer 2026, and we published the weights under Apache 2.0.

```bash
hf download sinhala-mmlu/gemma-4-e4b-sinhala-mmlu --revision v2.0.0 --local-dir gemma-sinhala-mmlu
```

| Same model, 1,600 validation questions | Average score |
| :-- | --: |
| Raw completion | 35.80% |
| Direct answer | 48.63% |
| **Thinking first** | **72.40%** |

- **Data:** 20,870 worked answers to 14,231 questions, each checked against the right answer.
- **Training:** LoRA on two A100 GPUs, then a 50/50 blend with the base model (WiSE-FT).
- **Competition run:** vLLM, 16 answers per question with the options shuffled, then a vote.
- **Check it yourself:** [this Colab notebook](https://huggingface.co/sinhala-mmlu/gemma-4-e4b-sinhala-mmlu/blob/main/notebooks/sinhala_mmlu_colab.ipynb) reruns the scores. [Here’s how we built it](https://www.msanjana.com/case-studies/sinhalammlu).

## Systems I’ve built for clients

<table>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies#enterprise-voice">Phone agents</a></b>: they take and make calls over phone lines, office phone systems and WhatsApp. They read a change back to the caller before they save it.<br>
<picture><img src="assets/logos/livekit.svg" height="36" align="top" alt="LiveKit"></picture>
<picture><img src="assets/logos/pipecat.svg" height="36" align="top" alt="Pipecat"></picture>
<picture><img src="assets/logos/fastapi.svg" height="36" align="top" alt="FastAPI"></picture>
<picture><img src="assets/logos/terraform.svg" height="36" align="top" alt="Terraform"></picture>
<picture><img src="assets/logos/gcp.svg" height="36" align="top" alt="GCP"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies#multilingual-speech">Multilingual speech</a></b>: callers can switch language mid-call. I test each language on its own with scripted calls, and Tamil errors fell by roughly three quarters.<br>
<picture><img src="assets/logos/gemini.svg" height="36" align="top" alt="Gemini Live"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies#industrial-assistant">Maintenance assistant</a></b>: document search with a keyword fallback. The sums run in code, it knows when to refuse, and I score it on 50 questions.<br>
<picture><img src="assets/logos/litellm.webp" height="36" align="top" alt="LiteLLM"></picture>
<picture><img src="assets/logos/qdrant.svg" height="36" align="top" alt="Qdrant"></picture>
<picture><img src="assets/logos/postgres.svg" height="36" align="top" alt="Postgres"></picture>
<picture><img src="assets/logos/azure.svg" height="36" align="top" alt="Azure"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies#edge-vision-ocr">Date code reader</a></b> (prototype): one model finds the print on a moving pack and another reads it, on a Raspberry Pi. I tested it at line speed.<br>
<picture><img src="assets/logos/ultralytics.webp" height="36" align="top" alt="Ultralytics YOLO"></picture>
<picture><img src="assets/logos/paddleocr.svg" height="36" align="top" alt="PaddleOCR"></picture>
<picture><img src="assets/logos/opencv.svg" height="36" align="top" alt="OpenCV"></picture>
</td></tr>
</table>

## Products and open code

<table>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies/nexora">Nexora</a></b> (<a href="https://github.com/MS-Rex/nexora-app">app code</a>, <a href="https://github.com/MS-Rex/nexora-landing">site code</a>): a campus assistant you can talk to. One assistant holds all the tools, and the voice connection stays open between questions. Built with Team RexFlow in 2025.<br>
<picture><img src="assets/logos/flutter.svg" height="36" align="top" alt="Flutter"></picture>
<picture><img src="assets/logos/bloc.svg" height="36" align="top" alt="BLoC"></picture>
<picture><img src="assets/logos/websocket.svg" height="36" align="top" alt="WebSockets"></picture>
<picture><img src="assets/logos/python.svg" height="36" align="top" alt="Python"></picture>
<picture><img src="assets/logos/fastapi.svg" height="36" align="top" alt="FastAPI"></picture>
<picture><img src="assets/logos/nextjs.svg" height="36" align="top" alt="Next.js"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://airy.msanjana.com">AIRY</a></b>: scores your CV against current job posts. Code adds up the total, and a failed check returns an error, never a made-up score.<br>
<picture><img src="assets/logos/nextjs.svg" height="36" align="top" alt="Next.js"></picture>
<picture><img src="assets/logos/fastapi.svg" height="36" align="top" alt="FastAPI"></picture>
<picture><img src="assets/logos/adk.svg" height="36" align="top" alt="Google ADK"></picture>
<picture><img src="assets/logos/firecrawl.svg" height="36" align="top" alt="Firecrawl"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://tacet.msanjana.com">Tacet</a></b>: voice agents you host yourself, with keypad input, handoff to staff and no outbound telemetry.<br>
<picture><img src="assets/logos/python.svg" height="36" align="top" alt="Python"></picture>
<picture><img src="assets/logos/fastapi.svg" height="36" align="top" alt="FastAPI"></picture>
<picture><img src="assets/logos/pipecat.svg" height="36" align="top" alt="Pipecat"></picture>
<picture><img src="assets/logos/nextjs.svg" height="36" align="top" alt="Next.js"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://mime.msanjana.com">Mime</a></b>: a 3D paper puppet for iPhone, iPad and Mac that can follow your face. The audio and video stay on the device.<br>
<picture><img src="assets/logos/swift.svg" height="36" align="top" alt="Swift"></picture>
<picture><img src="assets/logos/swiftui.webp" height="36" align="top" alt="SwiftUI"></picture>
<picture><img src="assets/logos/metal.webp" height="36" align="top" alt="Metal"></picture>
<picture><img src="assets/logos/vision.svg" height="36" align="top" alt="Vision"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://mdglass.msanjana.com">MDGlass</a></b> (no AI in it): Markdown previews in Finder. On my M5 Mac the first one took about 0.16 seconds, for a 1 MB file and a 100 MB file alike.<br>
<picture><img src="assets/logos/swift.svg" height="36" align="top" alt="Swift"></picture>
<picture><img src="assets/logos/swiftui.webp" height="36" align="top" alt="SwiftUI"></picture>
<picture><img src="assets/logos/quick-look.svg" height="36" align="top" alt="Quick Look"></picture>
<picture><img src="assets/logos/webkit.svg" height="36" align="top" alt="WebKit"></picture>
</td></tr>
</table>

## Mobile

<table>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies/fintech-mobile">Fintech apps</a></b>: OAuth2 with PKCE, pinned certificates and keys held in hardware. Every payment has its own key, so a retry is never counted twice.<br>
<picture><img src="assets/logos/flutter.svg" height="36" align="top" alt="Flutter"></picture>
<picture><img src="assets/logos/kotlin.svg" height="36" align="top" alt="Kotlin"></picture>
<picture><img src="assets/logos/swift.svg" height="36" align="top" alt="Swift"></picture>
</td></tr>
<tr><td width="846">
<b><a href="https://www.msanjana.com/case-studies/cango">CanGo</a></b>: a taxi app that ties GPS updates to speed and trip stage, to go easy on the battery. The server has the last word on every trip.<br>
<picture><img src="assets/logos/flutter.svg" height="36" align="top" alt="Flutter"></picture>
<picture><img src="assets/logos/websocket.svg" height="36" align="top" alt="WebSockets"></picture>
<picture><img src="assets/logos/nextjs.svg" height="36" align="top" alt="Next.js"></picture>
</td></tr>
</table>

## Fixes merged into other projects

- [flutter_callkit_incoming](https://github.com/hiennguyen92/flutter_callkit_incoming/pull/805): on iPhone, each new call now gets its own settings, so an audio call no longer shows a video button.
- [SystemAlertWindow](https://github.com/pvsvamsi/SystemAlertWindow/pull/138): each call to the Android plugin now sends its result back exactly once.
- [flutter/website](https://github.com/flutter/website/pull/11729): corrected a command in the Android Gradle migration guide.
- [pattern-craft](https://github.com/megh-bari/pattern-craft/pull/31): added new background patterns.

---

[Website](https://www.msanjana.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/mrrex) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/sinhala-mmlu) &nbsp;·&nbsp; [Medium](https://msanjana.medium.com/) &nbsp;·&nbsp; [Write to me](https://www.msanjana.com/#contact)
