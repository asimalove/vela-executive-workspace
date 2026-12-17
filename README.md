# Vela — Executive Workspace

[▶ Watch the 26-second video](https://asimalove.github.io/vela-executive-workspace/Vela-Orbit.mp4) · Local version with Ollama  
[Open the interactive demo](https://asimalove.github.io/vela-executive-workspace/)

Vela combines task management, a daily briefing and optional on-device AI for professional writing, technical help and planning.

## Try it
1. Add a task and mark a different one complete.
2. Open Daily briefing to see the updated agenda.
3. In Assistant, choose Enable AI and wait for the model download. Select Planning and send your prompt. Review the response before adding a task.

## How it works
The GitHub Pages edition uses HTML, CSS and JavaScript with browser-local task storage. Chat is temporary. Optional WebLLM inference requires WebGPU, sufficient memory and an initial model download from external hosts. The model depends on compatibility. No API key is required. Use sample data only.

The separate development version uses FastAPI, SQLite and Ollama. Its accounts and data are not connected to this demo.
