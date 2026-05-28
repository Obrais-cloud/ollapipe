# ollapipe

**Chain prompts through multiple Ollama models sequentially.**

A pipeline is a JSON (or YAML if PyYAML is installed) file listing `steps`. Each step picks a model and renders a prompt template. `{{input}}` is the first input; `{{prev}}` is the previous step's output; `{{<step-name>}}` is any earlier step's output.

```jsonc
// pipe.json
{
  "steps": [
    {"name": "extract",   "model": "qwen3:30b",
     "prompt": "Extrae los hechos clave de: {{input}}"},
    {"name": "summarize", "model": "llama3.3:70b",
     "prompt": "Resume estos hechos en 3 frases: {{prev}}"}
  ]
}
```

```bash
./ollapipe show pipe.json
./ollapipe run  pipe.json --input "$(cat article.txt)"
cat article.txt | ./ollapipe run pipe.json -v
./ollapipe example > pipe.json     # scaffold a starter pipeline
```

`think:false` is sent by default to hybrid-thinking models (so Qwen3 et al. don't return empty). `<think>...</think>` blocks are stripped from every step's output before passing to the next. Use `--emit <step-name>` to output an earlier step instead of the last.

Single file, Python stdlib + urllib. YAML is optional (`pip install pyyaml`).

## License

MIT
