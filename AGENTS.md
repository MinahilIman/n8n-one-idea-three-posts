# AGENTS.md

## What this workflow does
It takes one idea and a tone and turns them into three ready-to-post
drafts: one for LinkedIn, one for X and one for Instagram. The output
is structured JSON with three fields: linkedin, x and instagram.

## Model it uses
Google Gemini (gemini-3-flash-preview), through the Google Gemini Chat
Model node in n8n.

## How the workflow is built
Manual Trigger -> Edit Fields (idea, tone) -> Basic LLM Chain
(Gemini + Structured Output Parser) -> Code node.

The Code node checks the X draft. If it is 280 characters or more,
it throws an error, so the workflow fails loudly.

## How to run it
1. Start n8n and import the workflow .json file.
2. Add your own Google Gemini API credential in n8n. No API key is
   saved inside the workflow file.
3. Open the Edit Fields node and change idea and tone.
4. Click Execute workflow.
5. Open the Code node to see the three drafts.

## Prompt
You are a social media writer.
Task: turn the idea below into three posts in the given tone.
Idea: {{ $json.idea }}
Tone: {{ $json.tone }}

Rules:
- linkedin: professional, 2-4 short paragraphs.
- x: UNDER 280 characters, strictly.
- instagram: a caption with 3-5 relevant hashtags.
Return only the structured output.