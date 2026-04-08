# 🚀 MATCHA Local AI Backend (GLM-4.7-Flash)

This package runs the **GLM-4.7-Flash** AI model entirely offline using Docker and Ollama. It is pre-configured to utilize your local GPU and connect seamlessly to the **Continue** extension in VS Code.

---

## 📦 1. Pre-flight Check: Folder Structure

Before running anything, ensure your folder structure looks exactly like this:

glm-4.7-flash/
│
├── docker-compose.yml    # Docker configuration
├── Readme.md             # This file
└── models/               
    ├── Modelfile         # Tells Docker how to load the model
    └── glm-4.7-flash.gguf # The actual model file (~18.5 GB)

(Note: If the .gguf file is missing, you must download it 
and place it directly into the models/ directory).

## 2. Verify the Modelfile
Open the Modelfile located inside your models/ folder. It must use the absolute path so the Docker container knows exactly where to find the file.

It should look exactly like this:

FROM /models/glm-4.7-flash.gguf

3. Start the AI Server
Ensure Docker Desktop is open and the engine is running.

Open your terminal in this folder and run:

```bash
docker compose up -d
```

Docker will start the server, read the Modelfile, and load the model directly into your GPU.
(Note: It may take 15–30 seconds the very first time as it transfers the large model data).

To safely shut down the server later, run: 
```bash
docker compose down
```
## 4. Connect to VS Code (Continue)
Now that the AI is running locally on port 11434, configure Continue to use it.

In VS Code, open your Continue settings (~/.continue/config.yaml).

Add this exact block to your models list:

```YAML
  - name: GLM 4.7 Flash (Local)
    provider: ollama
    model: glm-4.7-flash
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply

```

Save the file.

## 5. How to Use It

Select the Model: Open the Continue sidebar. Click the model name at the bottom and select GLM 4.7 Flash (Local).

Chat: Type in the sidebar to ask questions about your code.

Inline Edit: Highlight code, press Ctrl + I (Windows) or Cmd + I (Mac), and type your instructions.

Apply Code: Click the "Play" button on any code blocks generated in the chat to insert them into your file.