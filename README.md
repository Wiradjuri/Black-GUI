Black GUI
An AI-assisted cybersecurity lab workbench for authorised testing and education.

Black GUI brings a browser-based workspace, containerised Kali Linux tools and an AI chat assistant together in one interface. It is designed for cybersecurity students, researchers and professionals working in controlled, explicitly authorised lab environments.
Status: Experimental development release. The current application is not hardened for production or shared use. Do not expose it to the internet or run it on an untrusted network.

Features
- Dark, terminal-style web interface with a searchable tool catalogue.
- YAML-based registry containing 36 tool definitions across networking, web security, OSINT, forensics and other security disciplines.
- Manual tool execution in short-lived Kali Linux containers.
- Live manual-run output via WebSockets, with run status and cancellation controls.
- AI chat using an OpenAI-compatible API, configured for xAI/Grok by default.
- Built-in documentation lookup with help-text capture where documentation is absent.
- Startup preflight check to verify that the configured language model supports function calling.
- Configurable execution limits, timeouts and a local output directory.
- Experimental ngrok integration with tunnel lifecycle and status tracking. Do not expose lab services or the dashboard publicly.
Technology stack
Component	Technology
Interface	HTML, CSS and JavaScript
Backend	Python 3.12, FastAPI, Uvicorn
AI integration	OpenAI Python SDK (OpenAI-compatible endpoint)
Tool environment	Kali Linux (rolling), Docker
Runtime	Docker Compose, WebSockets, Server-Sent Events
Configuration	Environment variables, YAML
Optional integration	ngrok
Installation
1. Requirements
- Git, if downloading from a Git repository.
- Docker Engine and Docker Compose v2.
- A dedicated, isolated Linux lab machine or Linux VM with Docker access. Linux is the recommended operating environment.
- A few gigabytes of available disk space for the Kali and backend images; the exact size depends on the current package versions.
- Internet access for building images and reaching your configured model provider.
- A valid API key and an available model supporting OpenAI-compatible chat completions and function calling. Provider usage may incur charges.
The supplied Compose configuration uses host networking and mounts the Docker socket. Treat Docker access as privileged access to the lab machine. Use a dedicated VM without sensitive files, credentials or access to unrelated systems. Docker Desktop on macOS or Windows may require additional host-networking support; native compatibility has not been verified.

Check that Docker is running:
docker version
docker compose version
docker info
2. Obtain the source
Download the repository as a ZIP from GitHub and extract it, or clone it using the URL shown by GitHub's Code button.

Open a terminal in the extracted or cloned repository root, where docker-compose.yml and .env.example are located.

For the supplied ZIP, the folder is named Black gui:
cd "Black gui"
3. Configure the environment
On a fresh checkout, create your local configuration:
cp .env.example .env
Edit .env with a text editor. Do not reuse an old or shared API key, and never commit this file.
Setting	Purpose
LLM_API_KEY	API key for the selected provider; required for normal startup.
LLM_BASE_URL	OpenAI-compatible API base URL; defaults to https://api.x.ai/v1. This optional setting is not present in the supplied example file.
MODEL	Model identifier; the supplied default is grok-4-fast. Use a model actually available to your account that supports function calling.
NGROK_AUTHTOKEN	Optional tunnel-provider credential. Leave blank when not using the integration.
MAX_CONCURRENCY	Manual tool concurrency setting; default 3.
MAX_TUNNELS	Tunnel count setting; default 1.
RUN_TIMEOUT	Default run timeout, in seconds; manifest-specific timeouts may take precedence.
LAB_NETWORK	Lab container network mode; defaults to host.
PREFLIGHT_ATTEMPTS	Maximum startup preflight attempts; example value 5.
PREFLIGHT_SKIP	Preflight bypass flag; keep at 0 for normal operation.
Do not connect a provider until you are comfortable sending lab prompts and tool-result content to it. Model availability and API compatibility can change.
4. Build the containers
Run the following from the repository root in a Linux Bash terminal:
chmod +x scripts/build.sh backend/entrypoint.sh
bash scripts/build.sh
docker compose build
The build script creates the local blackgui/base:latest Kali image. The Compose build creates the backend image containing Python and the web application. Initial builds may take several minutes.
5. Start Black GUI
Only continue in your isolated lab VM, with inbound access to the service restricted to the lab machine. The supplied backend currently binds to all interfaces and has no authentication.
docker compose up -d
docker compose logs -f backend
A successful preflight reports preflight: PASS, followed by Uvicorn startup on port 8787. Press Ctrl+C to stop following the logs; this does not stop the service.

Open the browser inside the lab machine at:

http://127.0.0.1:8787
6. Verify installation
Check the service status and the harmless catalogue endpoint:
docker compose ps
curl -fsS http://127.0.0.1:8787/api/tools
Expected: the backend is running and the endpoint returns a JSON list of tool definitions. The dashboard should also display the searchable catalogue and preflight status.

This is a basic startup check, not a functional or security test of every tool.
Stop or restart
docker compose down
To start again after configuration changes:
docker compose up -d --build
Before leaving the lab, confirm there are no unexpected running lab containers or active tunnels. Compose shutdown does not necessarily manage separate containers launched by the backend.
Project structure
Black gui/
├── backend/
│   ├── main.py              # FastAPI routes and streaming interfaces
│   ├── agent.py             # LLM chat and tool-call handling
│   ├── config.py            # Environment-based configuration
│   ├── runner.py            # Docker-based execution and output
│   ├── registry.py          # Tool catalogue and documentation
│   ├── tunnels.py           # Experimental tunnel lifecycle
│   ├── preflight.py         # Model capability startup check
│   ├── manifests/
│   │   └── tools.yaml       # Tool registry
│   ├── docs/                # Built-in tool documentation
│   ├── static/
│   │   └── index.html       # Browser interface
│   ├── requirements.txt
│   ├── entrypoint.sh
│   └── Dockerfile
├── lab/
│   └── Dockerfile.base      # Kali tool image
├── scripts/
│   └── build.sh
├── loot/                    # Local lab output (ignored by Git)
├── .env.example             # Configuration template
├── .gitignore
├── docker-compose.yml
├── README.md
└── LICENSE
Data and privacy
The Compose configuration mounts a local loot/ directory for lab artefacts. The existing tool runner's Docker bind-mount handling needs verification before relying on outputs being written there by all containers.

Keep lab data confidential. Never publish scan results, credentials, customer information, logs containing sensitive details, or API keys. The AI integration sends input and selected tool-result content to the configured model endpoint.
Development status and limitations
The following limitations are apparent in the supplied source:
- The AI tool-call path creates queued run records, but does not currently start the execution task itself. Full end-to-end autonomous execution is not implemented.
- There is no dashboard/API authentication, enforced target allowlist, or per-action human approval. The model's instruction to stay in scope is not a technical security boundary.
- The backend has access to the host Docker socket, and tool containers have additional networking capabilities. The container setup is not a strong isolation boundary.
- The backend's file-reading tool and host bind-mount behaviour need security review. Do not assume local file access is restricted safely.
- Run and tunnel state are held in memory; restart recovery and durable auditing are not implemented.
- Tool availability, provider compatibility and installation on different processor architectures need end-to-end testing. Kali rolling package names and dependencies may change.
- Some tool definitions may need additional dependencies; for example, the listener definition references rlwrap, which is not explicitly installed in the base Dockerfile.
- The source archive contains no automated test suite. Installation instructions reflect the source configuration; they have not been validated by a full container build.
Troubleshooting
Symptom	Suggested check
Docker is not responding	Verify that the Docker daemon is running using docker info.
Image is missing	Check whether docker image ls blackgui/base lists the base image. If a build failed, review its logs.
Preflight is rejected	Review docker compose logs backend and confirm the configured provider, key, model identifier and function-calling support. Do not bypass the preflight to conceal a failure.
Dashboard is not responding	Check docker compose ps, backend logs, host-network compatibility and whether port 8787 is occupied.
Tools do not produce expected output	Review run status, registry dependencies and the output-directory mount behaviour in the isolated lab.
Responsible use
Use Black GUI only in private training environments or systems for which you have explicit authorisation. Stay within the approved scope, protect assessment data, and comply with applicable requirements. Do not use the application against unrelated or third-party systems.
Contributing
Contributions that improve reliability, safety, accessibility, documentation and testing are welcome. Use a focused branch, explain the change in your pull request, and include tests or reproducible verification steps where possible. Do not attach sensitive lab data or credentials to GitHub issues.

Priority improvements include authentication, target-scope validation, human approval of privileged actions, secure file boundaries, execution lifecycle fixes, audit logging and automated tests.
Before publishing to GitHub
The original development ZIP includes a local .env, a Python virtual environment and macOS metadata. Publish only the project source and configuration template. Do not upload the original ZIP as a release archive.

Recommended root .gitignore:
.env
.env.*
!.env.example
loot/
venv/
.venv/
__pycache__/
*.py[cod]
.DS_Store
__MACOSX/
*.log
If actual secrets have already been shared or committed, revoke or rotate them; adding an ignore rule does not remove them from existing Git history.
Licence
Black GUI's original project code is distributed under the MIT Licence. See LICENSE.

Third-party tools, dependencies, container base images and externally provided services remain subject to their own licences and terms. The project licence does not replace those separate licences.
Author
Wiradjuri
