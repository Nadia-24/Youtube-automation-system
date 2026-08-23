# YouTube Automation Workflow

An end-to-end **n8n YouTube automation workflow** designed to turn a
topic into a short-form video production pipeline.

The workflow can automate:

-   Topic/idea generation
-   YouTube Shorts script generation
-   Script splitting into short segments
-   AI image prompt generation
-   AI image generation
-   Text-to-speech voice generation
-   File uploads and Google Drive sharing
-   API-based publishing/integration steps

## Workflow Overview

``` text
Manual Trigger
     │
     ▼
   Ideator
     │
     ├──────────────► Script Generation
     │                    │
     │                    ▼
     │              Split into Segments
     │                    │
     │                    ▼
     │              Image Prompt Generator
     │                    │
     │                    ▼
     │              AI Image Generation
     │                    │
     │                    ▼
     │              Google Drive Upload
     │
     └──────────────► Voice Script
                          │
                          ▼
                   ElevenLabs TTS
                          │
                          ▼
                   Google Drive Upload
```

## What This Automation Does

The workflow is built for creating short-form YouTube content with
minimal manual work.

A typical execution follows this process:

1.  Enter or generate a video topic.
2.  Generate a short, engaging script.
3.  Split the script into short segments.
4.  Generate an image prompt for each segment.
5.  Generate visuals from those prompts.
6.  Convert the script into voice audio using a TTS API.
7.  Upload generated assets to Google Drive.
8.  Pass the resulting asset information to the next
    publishing/video-production step.

## Main Components

### 1. Ideator

Generates or processes the content idea that will be used as the
foundation for the video.

### 2. Script Generator

Creates a YouTube Shorts-style script with:

-   Hook/intro
-   Main body
-   Call-to-action
-   Natural voice-over language
-   Short-form content structure

### 3. Segment Splitter

Breaks the generated script into short segments so that each segment can
be matched with a visual.

Example output:

``` json
{
  "index": 0,
  "text": "Ever wondered how AI can create realistic faces?",
  "start": 0,
  "end": 6
}
```

### 4. Image Prompt Generator

Converts each segment into a simple, visually descriptive prompt
suitable for an AI image-generation model.

The goal is to create one clear visual concept per segment rather than
complicated scenes.

### 5. AI Image Generation

Generates visuals based on the prompts created by the previous node.

### 6. Text-to-Speech

Uses an external TTS API such as ElevenLabs to generate narration from
the script.

### 7. Google Drive

Generated audio/images can be uploaded to Google Drive and shared with
downstream workflow steps.

## Example Input

``` text
Topic: Generate realistic human faces with AI
```

## Example Script Structure

``` json
{
  "intro": "What if a face could exist without ever belonging to a real person?",
  "body": "AI can analyze facial features such as eyes, noses, skin texture, and proportions, then combine those patterns to generate completely new faces. These synthetic faces can look incredibly realistic even though the person never existed.",
  "cta": "Follow for more AI and automation projects."
}
```

## Recommended n8n Setup

Create the workflow using these node types:

-   Manual Trigger
-   OpenAI / compatible LLM node
-   Code node
-   HTTP Request
-   AI image generation provider
-   ElevenLabs or another TTS provider
-   Google Drive
-   Optional video rendering service
-   Optional YouTube API integration

## Environment / API Requirements

You may need API credentials for:

  Service                     Purpose
  --------------------------- ----------------------------
  LLM provider                Idea and script generation
  Image generation provider   Generate visuals
  ElevenLabs / TTS provider   Generate voice-over
  Google Drive                Store generated files
  YouTube API                 Optional publishing

Never commit API keys directly to this repository.

Use n8n Credentials or environment variables instead.

## Important Security Note

Do **not** place secrets such as:

``` text
OPENAI_API_KEY
ELEVENLABS_API_KEY
GOOGLE_ACCESS_TOKEN
YOUTUBE_CLIENT_SECRET
```

directly inside workflow JSON, source code, screenshots, or this README.

If a key has accidentally been exposed, revoke/rotate it immediately.

## Error Handling

Common issues when building this workflow include:

### Invalid JSON Body

If an HTTP Request node says:

``` text
The value in the "JSON Body" field is not valid JSON
```

make sure the expression returns valid JSON.

A safe n8n pattern is:

``` javascript
{{ JSON.stringify({
  text: $json.text,
  model_id: "eleven_multilingual_v2"
}) }}
```

Also make sure the HTTP Request node is configured for a JSON request
body.

### Missing Field

If an API returns:

``` text
Field required
```

check the API documentation and confirm that all required fields are
present.

For ElevenLabs TTS, for example, the request must use the correct
endpoint, voice ID, headers, and request body expected by the selected
API version.

### Rate Limit / Quota

If the workflow returns:

``` text
Too many requests
```

or:

``` text
You exceeded your current quota
```

check the provider's usage limits and billing/quota settings.

For production workflows, consider:

-   Wait/Delay nodes
-   Batch processing
-   Retry logic
-   Rate limiting
-   Queue-based execution
-   Lower-cost models where appropriate

## Customization

You can customize the workflow for different content niches, including:

-   AI news
-   Technology
-   Business
-   History
-   Facts
-   Education
-   Finance
-   Motivation
-   Science
-   Storytelling

You can also replace individual services without rebuilding the entire
workflow.

For example:

``` text
OpenAI → Other LLM
ElevenLabs → Other TTS provider
Image Provider A → Image Provider B
Google Drive → S3 / Cloud Storage
```

## Production Improvements

For a production-ready version, consider adding:

-   Automatic subtitle generation
-   Background music
-   Video rendering
-   Automatic thumbnail generation
-   YouTube title generation
-   Description and hashtag generation
-   Duplicate-content detection
-   API retry handling
-   Logging
-   Error notifications
-   Execution history
-   Content approval before publishing
-   Automatic YouTube upload

## Suggested Repository Structure

``` text
youtube-automation/
│
├── README.md
├── workflow/
│   └── youtube-automation.json
│
├── prompts/
│   ├── ideator.txt
│   ├── script-generator.txt
│   └── image-prompt-generator.txt
│
├── examples/
│   └── sample-output.json
│
└── docs/
    └── setup.md
```

## How to Use

### 1. Import the Workflow

Export the workflow from n8n and import the workflow JSON into your n8n
instance.

### 2. Configure Credentials

Connect your required API credentials through n8n's credential manager.

### 3. Configure API Endpoints

Check every HTTP Request node and replace placeholder endpoints, voice
IDs, model IDs, and other provider-specific values.

### 4. Test Individual Nodes

Run the workflow node-by-node before running the complete automation.

### 5. Test With a Small Number of Executions

Start with one topic and verify:

-   Script output
-   Segment output
-   Image prompts
-   Generated images
-   Audio output
-   Uploaded files

### 6. Enable Production Automation

Once the complete pipeline works, connect the publishing/video-rendering
stage.

## Disclaimer

This project is provided as an automation template. Third-party APIs,
pricing, models, endpoints, quotas, and authentication requirements can
change over time.

You are responsible for configuring your own API credentials and
complying with the terms and policies of the services you connect.

## License

Choose a license that matches how you plan to distribute or sell this
workflow.

For a commercial workflow/template, consider adding a clear license that
defines whether buyers may modify, resell, or redistribute the
automation.

------------------------------------------------------------------------

## Author

Built as an n8n-based AI content automation project.

If you use or extend this workflow, consider adding your own:

-   Demo video
-   Screenshots
-   Workflow architecture
-   Setup guide
-   Changelog
-   Contact information
