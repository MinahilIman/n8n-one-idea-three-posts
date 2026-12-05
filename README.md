# One idea, three posts

An n8n workflow that takes one idea and a tone and turns them into
three ready-to-post drafts: LinkedIn, X and Instagram.

I made this for Assignment 3 of the Agentic AI Developer course.

## What it does
You type an idea and a tone (like "friendly" or "professional").
The workflow sends them to Gemini and gets back JSON with three
fields: `linkedin`, `x` and `instagram`. Each draft is written to fit
its platform.

- LinkedIn: professional, a few short paragraphs
- X: under 280 characters
- Instagram: a caption with hashtags

A Code node checks the X draft. If it is 280 characters or more, the
workflow fails with an error, so a too-long post never goes through.

## How it is built
Manual Trigger -> Edit Fields -> Basic LLM Chain (Gemini Chat Model
+ Structured Output Parser) -> Code node

## How to run it
1. Install and start n8n.
2. Import the workflow `.json` file from this repo.
3. Add your own Google Gemini API credential in n8n. No API key is
   saved in this repo.
4. Open the Edit Fields node and change `idea` and `tone`.
5. Click Execute workflow and open the Code node to see the drafts.

More details are in [AGENTS.md](AGENTS.md).

## Screenshots
The images in this repo (run1, run2, run3 and workflows-canvas) show
three runs with different ideas and tones, plus the full workflow.

## Difficulties I faced

- **Installing n8n.** The installer from the course link kept failing.
  First it gave an "error writing to file" message, then it kept
  saying the app "cannot be closed" even after I ended the tasks and
  restarted my PC. After a few tries it finally installed and ran
  locally in my browser.
- **Gemini credential.** My first API key gave an "Unauthorized"
  error when I tested the connection. I made a new key in Google AI
  Studio and it worked. I also made sure the key is only saved as an
  n8n credential and never pasted into a node.
- **Finding things in the new n8n.** This version of n8n looks a bit
  different, so I could not find Credentials in the menu at first. I
  ended up creating the credential from inside the Gemini node.
- **Edit Fields node.** I was confused about how to add two fields
  (idea and tone) until I understood that each field has its own
  name, type and value box, and "Add Field" makes the second one.
- **Length of the X post.** Some X drafts came close to the 280
  limit, which is why I added the Code node check.

## What I learned
Getting structured JSON out of an LLM is much more reliable with the
output parser than with just asking nicely in the prompt. I also
learned why a length check is needed: the model sometimes gets close
to the X limit.
