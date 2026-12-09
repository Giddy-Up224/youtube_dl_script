# Setup

## 1. Create and activate virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

## 2. Install Python requirements

```bash
pip install -r requirements.txt
```

## Troubleshooting

If it doesn't work right, you can try this
```bash
pip install -U "yt-dlp[default]"
```

## 3. Install a supported JavaScript runtime (required for YouTube extraction)

This project uses `yt-dlp` and needs a JS runtime for YouTube JS challenges.
Deno is recommended.

```bash
curl -fsSL https://deno.land/install.sh | sh
```

If your current shell does not pick up the new PATH immediately, run:

```bash
export PATH="$HOME/.deno/bin:$PATH"
```

To make PATH permanent in future shells:

```bash
source ~/.bashrc
```

## 4. Verify installation

```bash
deno --version
<path-to-venv>/bin/python -c "import yt_dlp; print(yt_dlp.version.__version__)"
```

## 5. Run the downloader

```bash
<path-to-venv>/bin/python src/main.py
```
