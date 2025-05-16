# 💽 Installation

## 💾 Installation Quick Start

### 🐳 Docker

**Recommended for most developers**—it avoids Python environment headaches and streamlines GPU access.

**Note:** 

AI Runner's Docker setup uses Wayland by default for optimal performance and compatibility with modern Linux desktop environments. This means you will need wayland support on your host system.

1. **Install NVIDIA Container Toolkit**  
   Follow the [official guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) to enable GPU passthrough for Docker.
2. **Clone AI Runner**
   ```bash
   git clone https://github.com/Capsize-Games/airunner.git
   cd airunner
   ./src/airunner/bin/docker.sh airunner
   ```

#### Custom docker compose file

Docker compose allows you to customize the container environment.

For example, if you want access to a directory on your host machine, you can mount it in the container by creating a `airunner/package/dev/docker-compose.local.yml` file with the following content

```yaml
version: '3.8'

services:
  airunner_dev:
    volumes:
      - /mnt/YourDrive:/mnt/YourDrive:rw,z
```

---

### 🖥️ Ubuntu (including Windows WSL 2)

Choose this if you want to run AI Runner natively on your machine without Docker.

These instructions will assume the following directory structure. *You should only deviate from this structure if you know what you're doing.*

```plaintext
~/Projects
├── airunner
├── OpenVoice
└── venv
```

1. Install system requirements
   **All platforms**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git nvidia-cuda-toolkit pipewire libportaudio2 libxcb-cursor0 gnupg gpg-agent pinentry-curses espeak xclip cmake qt6-qpa-plugins qt6-wayland qt6-gtk-platformtheme espeak-ng-espeak mecab libmecab-dev mecab-ipadic-utf8
   ```
   **Linux**
   ```bash
   sudo apt install -y espeak
   ```
   **Windows**
   ```bash
   sudo apt install -y espeak-ng-espeak
   ```
2. Create airunner directory
   ```bash
   sudo mkdir ~/.local/share/airunner
   sudo chown $USER:USER ~/.local/share/airunner
   ```
3. Install pyenv (allows management of multiple Python versions)
   ```bash
   curl https://pyenv.run | bash
   ```
4. Add pyenv to shell configuration
```bash
# Check and add pyenv configuration if not already present
if ! grep -q "Pyenv configuration added by AI Runner" ~/.bashrc; then
     cat << 'EOF' >> ~/.bashrc

# Pyenv configuration added by AI Runner setup
export PYENV_ROOT="$HOME/.pyenv"
if [ -d "$PYENV_ROOT/bin" ]; then
  export PATH="$PYENV_ROOT/bin:$PATH"
fi
if command -v pyenv &>/dev/null; then
  eval "$(pyenv init - bash)"
fi
EOF
   fi

   # Check and add WSLg XDG_RUNTIME_DIR fix if not already present
   if ! grep -q "WSLg XDG_RUNTIME_DIR Fix added by AI Runner" ~/.bashrc; then
     cat << 'EOF' >> ~/.bashrc

# WSLg XDG_RUNTIME_DIR Fix added by AI Runner setup
if [ -n "$WSL_DISTRO_NAME" ]; then
    if [ -d "/wslg/runtime-dir" ]; then
        export XDG_RUNTIME_DIR="/wslg/runtime-dir"
    elif [ -d "/mnt/wslg/runtime-dir" ]; then # Older WSLg path
        export XDG_RUNTIME_DIR="/mnt/wslg/runtime-dir"
    fi
fi
EOF
   fi

   # Check and add Qt environment variables for WSLg if not already present
   if ! grep -q "Qt environment variables for WSLg added by AI Runner" ~/.bashrc; then
     cat << 'EOF' >> ~/.bashrc

# Qt environment variables for WSLg added by AI Runner setup
if [ -n "$WSL_DISTRO_NAME" ]; then
    export QT_QPA_PLATFORM=wayland
    export QT_QPA_PLATFORMTHEME=gtk3
fi
EOF
fi
```
5. Install python and set to local version
   ```bash
   . ~/.bashrc
   pyenv install 3.13.3
   ```
6. Clone repo, set local python version, create virtual env, activate it
   ```bash
   mkdir ~/Projects
   cd ~/Projects
   pyenv local 3.13.3
   python -m venv venv
   source ./venv/bin/activate
   git clone https://github.com/Capsize-Games/airunner.git
   ```
7. Install AI Runner requirements
   ```bash
   pip install "typing-extensions==4.13.2"
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
   pip install -e .[all_dev]
   pip install -U timm
   ```
8. Run app 
   ```bash
   airunner
   ```

**Optional**

- Flash attention 2
- xformers
- FramePack

**Note**

AI Runner, like all local AI tools, uses code and models from third-party libraries. You should be aware of the licenses and terms of use for these libraries, and ensure you practice responsible AI usage. For an extra layer of security and privacy, consider using a service like [OpenSnitch](https://itsfoss.com/opensnitch-firewall-linux/) on Linux to monitor outgoing connections from the app.

By default, AI Runner only connects to the internet to download models and to get latitude and longitude data should you decide to enter a zipcode. That data is stored on your local machine and is not sent to any third-party services. The latitude and longitude data is used to get the weather data for the weather-based chatbot prompt.

Services used for this are openstreetmap.org for the latitude and longitude data, and open-meteo.com for the weather data. Both of these services are free to use and do not require an API key. If you do not enter a zipcode or use the weather-based chatbot prompt, these services are not used.

#### Selective Installation
AI Runner provides optional extras that allow you to install only the necessary dependencies based on your use case. You can install these selectively using:

```bash
pip install airunner[gui,linux,art,llm,llm_weather,tts]
```

For development, you can install AI Runner with editable mode and the dev requirements:
```bash
pip install -e .[gui,linux,dev,art,llm,llm_weather,tts]
```

**Available Extras:**
- `gui` - Installs PySide6 for the graphical user interface
- `linux` - Installs Linux-specific dependencies like `faiss-gpu` and `tensorrt`
- `dev` - Installs development tools like `pytest` and `python-dotenv`
- `art` - Installs dependencies for Stable Diffusion and image generation
- `llm` - Installs dependencies for language models and AI processing
- `llm_weather` - Installs dependencies for weather API (used with LLM requests in handler if enabled).
- `tts` - Installs text-to-speech dependencies

If you plan to run AI Runner as an application, install all of the extras.

#### Run AI Runner
```bash
airunner
```