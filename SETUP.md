# Setup — Ubuntu

## 1. Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version   # must be 24.x
```

## 2. OpenClaw

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
openclaw gateway status   # should show "running" on port 18789
```

## 3. Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &   # or: sudo systemctl enable --now ollama

# Recommended model (needs ~48 GB RAM):
ollama pull qwen2.5:72b

# Alternative for smaller machines (needs ~8 GB RAM):
ollama pull qwen2.5:7b

# Verify:
ollama list
```

## 4. PDF text extraction

```bash
sudo apt-get install -y poppler-utils
pdftotext -v   # verify
```

Optional — OCR fallback for scanned PDFs:
```bash
sudo apt-get install -y tesseract-ocr tesseract-ocr-eng
```

## 5. Configure OpenClaw to use this workspace and Ollama

Point the workspace at this directory:
```bash
openclaw config set agents.defaults.workspace "$(pwd)"
```

Add the Ollama provider block to `~/.openclaw/openclaw.json`. Open the file and merge in the contents of `openclaw.json` from this repo (the `models.providers.ollama` section and the `agents.defaults.model` and `agents.defaults.models` keys).

Alternatively, replace `~/.openclaw/openclaw.json` entirely with `openclaw.json` from this repo if you have no other configuration.

Verify the model is visible:
```bash
openclaw models list --provider ollama
```

## 6. Verify skills are loaded

```bash
openclaw skills list | grep -E "article-review|summarizer|reviewer|category|questioner|limitations|paper-grader|confidence|ethical|formatting"
```

You should see all 10 skills.

## 7. Fill in your guidelines

Edit each file in `guidelines/` — replace the placeholder content with your actual criteria, scales, and checklists. The pipeline will run with placeholders but grades will not be meaningful until the scales are defined.

## 8. Test run

Place a PDF in a test directory and invoke the pipeline:

```bash
mkdir -p /tmp/test_article
cp /path/to/some_paper.pdf /tmp/test_article/

openclaw agent --message "/article-review /tmp/test_article/"

# Check the output:
cat /tmp/test_article/review_report.md
```

---

## Updating OpenClaw

```bash
npm install -g openclaw@latest
openclaw gateway restart
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `openclaw: command not found` | Add npm global bin to PATH: `export PATH="$(npm root -g)/../bin:$PATH"` |
| `ollama: connection refused` | Run `ollama serve` or `sudo systemctl start ollama` |
| `pdftotext: command not found` | `sudo apt-get install -y poppler-utils` |
| Skills not showing up | Confirm workspace path: `openclaw config get agents.defaults.workspace` |
| Model not found | Run `openclaw models list --provider ollama` and check the exact model id in `openclaw.json` |
