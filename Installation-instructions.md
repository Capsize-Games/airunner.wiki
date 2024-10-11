## 💿 Packaged installation (recommended)

[Download the official build from itch.io](https://capsizegames.itch.io/ai-runner) or by using the [itch.io app](https://itch.io/app) which will allow you to easily update AI Runner, keep up with the devlogs and more.

### Itch.io app

Use the [itch.io launcher](https://itch.io/app) which will automatically check for updates.

![image](https://github.com/Capsize-Games/airunner/assets/25737761/921e4561-23fe-44a0-b520-991332fb96a9)


---

## 💻 Development installation

There are two ways to install and use AI Runner for development purposes.

### 📦 Source and PyPi

All of the following methods assume you are running on a Linux machine. The windows build is handled with Wine.

**Install prerequisites**

```bash
sudo apt update
sudo apt install -y fonts-noto-color-emoji
sudo apt install -y libportaudio2
sudo apt install -y libxcb-cursor0
sudo apt install -y espeak
sudo apt install -y xclip
sudo apt install -y git
sudo apt install -y python3-pip
sudo apt install -y python3.10-venv
```

#### PyPi Installation

```bash
pip install airunner
```

Run AI Runner

```bash
airunner
```

#### Source Installation

Clone and checkout the latest version of AI Runner

```bash
git clone -b develop https://github.com/Capsize-Games/airunner.git
cd airunner && pip install -e .
```

Run AI Runner

```bash
cd src/airunner
python main.py
```

## 🐳 Packaging with Docker

[Current builds of AI Runner are compiled with pyinstaller on docker.](https://github.com/Capsize-Games/airunner/pkgs/container/airunner%2Fairunner)

### Linux

**Pull Docker container from repo**

Linux
```bash
docker pull ghcr.io/capsize-games/airunner/airunner:linux
```

**Build Docker**

```bash
docker-compose -f docker-compose.yml build
```

**Push latest docker image to Github (admin only)**

```bash
docker tag ghcr.io/capsize-games/airunner/airunner:linux ghcr.io/capsize-games/airunner/airunner:linux
docker push ghcr.io/capsize-games/airunner/airunner:linux
```

**Build latest version** of AI Runner using Docker locally - this will output a `build` and `dist` folder on your machine.

Linux
```bash
docker run -it --privileged \
    -e DEV_ENV=0 \
    -e AIRUNNER_ENVIRONMENT=prod \
    -e AIRUNNER_OS=linux \
    -e PYTORCH_CUDA_ALLOC_CONF=garbage_collection_threshold:0.9,max_split_size_mb:512 \
    -e NUMBA_CACHE_DIR=/tmp/numba_cache \
    -e DISABLE_TELEMETRY=1 \
    -e TCL_LIBDIR_PATH=/usr/lib/x86_64-linux-gnu/ \
    -e TK_LIBDIR_PATH=/usr/lib/x86_64-linux-gnu/ \
    -v $(pwd)/build:/app/build \
    -v $(pwd)/dist:/app/dist \
    --user root \
    ghcr.io/capsize-games/airunner/airunner:linux \
    bash -c "mkdir -p /app/build /app/dist && chmod -R 777 /app/build /app/dist && su appuser -c 'cd /app && bash build.sh'"
```

Run the build
```bash
./dist/airunner/airunner
```

### Windows

**Pull Docker container from repo**

```bash
docker pull ghcr.io/capsize-games/airunner/airunner:windows
```

**Build Docker**

```bash
docker-compose -f docker-compose.windows.yml build
```

**Push latest docker image to Github (admin only)**

```bash
docker tag ghcr.io/capsize-games/airunner/airunner:windows ghcr.io/capsize-games/airunner/airunner:windows
docker push ghcr.io/capsize-games/airunner/airunner:windows
```

**Build latest version** of AI Runner using Docker locally - this will output a `build` and `dist` folder on your machine.

```bash
docker run -it \
    -e DEV_ENV=0 \
    -e AIRUNNER_ENVIRONMENT=prod \
    -e AIRUNNER_OS=windows \
    -e PYTORCH_CUDA_ALLOC_CONF=garbage_collection_threshold:0.9,max_split_size_mb:512 \
    -e NUMBA_CACHE_DIR=/tmp/numba_cache \
    -e DISABLE_TELEMETRY=1 \
    -v %cd%/build:/app/build \
    -v %cd%/dist:/app/dist \
    ghcr.io/capsize-games/airunner/airunner:windows \
    wine64 build.windows.cmd
```
