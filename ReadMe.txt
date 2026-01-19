# AI Prompt Generator Pro

## Overview
AI Prompt Generator Pro is a lightweight, single-file HTML tool designed to help users structure, generate, and manage prompts for Large Language Models (LLMs). It runs entirely in the browser without any external dependencies or server requirements.

## Key Features

1. **Multi-Framework Support**
   - Built-in templates including Markdown, XML, JSON, Zero-shot, Few-shot.
   - specialized frameworks: RCT, RTF, CARE, RISEN, CO-STAR, PASTO.

2. **Dynamic Customization**
   - **Custom Fields:** Users can add or remove input fields dynamically.
   - **Auto-Parsing:** Import existing JSON, Markdown, or XML examples to automatically generate input fields.
   - **Custom Frameworks:** Save your own prompt structures as new frameworks for future use.

3. **Real-time Preview & Export**
   - Instant preview of the prompt in the selected format.
   - Copy to clipboard with one click.
   - Auto-save drafts to LocalStorage (preventing data loss on refresh).

4. **Integrated Logging System**
   - **Unified Log:** Append generated prompts to a persistent log editor below the preview.
   - **Auto-ID:** Automatically assigns IDs (e.g., PRPT_202X...) to saved prompts.
   - **File Export:** Save logs or prompts as .txt, .json, or .csv files.

## How to Use
1. Download `AI prompt template.html`.
2. Open the file in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Select a framework from the dropdown menu (default: Markdown Template).
4. Fill in the input fields or use the "Load Example" button to start.
5. Copy the generated prompt or add it to the Integrated Log for batch saving.

## Data Privacy
- This tool operates 100% client-side.
- All data (drafts, custom frameworks) is stored in your browser's LocalStorage.
- No data is sent to external servers.

## Credits & License
- **Creator:** Antigravity
- **License:** No copyright. Free to use.