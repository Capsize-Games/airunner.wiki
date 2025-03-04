## 💿 Packaged installation (recommended)

[Download the official build from itch.io](https://capsizegames.itch.io/ai-runner) or by using the [itch.io app](https://itch.io/app) which will allow you to easily update AI Runner, keep up with the devlogs and more.

### Itch.io app

Use the [itch.io launcher](https://itch.io/app) which will automatically check for updates.

![image](https://github.com/Capsize-Games/airunner/assets/25737761/921e4561-23fe-44a0-b520-991332fb96a9)


---

## 💻 Development installation

There are two ways to install and use AI Runner for development purposes.

### 📦 Source and PyPi

**Install prerequisites**

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
```

#### PyPi Installation

**Windows**

```bash
pip install airunner
```

**Linux**

```bash
pip install airunner[linux]
```

Run AI Runner

```bash
airunner
```

#### Source Installation

Clone and checkout the latest version of AI Runner

```bash
git clone -b develop https://github.com/Capsize-Games/airunner.git
cd airunner
```

**Windows**

```bash
pip install -e .
```

**Linux**

```bash
pip install -e .[linux]
```

#### Upgrade timm

[controlnet-aux](https://github.com/huggingface/controlnet_aux) uses an old 
version of timm, so we must manually upgrade. You'll see this error after 
upgrading which can be safely ignored.

```bash
pip install --upgrade timm==1.0.15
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

## Expected warning messages

When you run AI Runner, you should expect to see the following messages displayed in the terminal

```bash
Activating facehugger shield...
Setting Hugging Face environment variables
INFO:defendatron:Activating defendatron
INFO:defendatron:Activating shadowlogger
Write attempt: 1
Write attempt from: /usr/lib/python3.10/tempfile.py
File system operations are not allowed. Attempted to create directory: ('~/.airunner/huggingface/hub',)
There was a problem when trying to write in your cache folder (~/.airunner/huggingface/hub). You should set the environment variable TRANSFORMERS_CACHE to a writable directory.
```

Nothing has gone wrong. 

[Facehuggershield](https://github.com/capsize-games/facehuggershield) is a configuration library for [Defendatron](https://github.com/capsize-games/defendatron) which is a wrapper library for several security based libraries. (its libraries all the way down). This suit of libraries removes the ability for huggingface libraries to access the internet, restricts disc access and more. The subsequent warning messages come from those Huggingface libraries which are complaining that they have lost this access.