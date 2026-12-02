<p align="center">
  <img alt="GGUF Radar" src="assets/gguf-radar-logo.svg" width="282">
</p>

# GGUF Radar

GGUF Radar checks LLM model files for hidden malware and poisoned chat templates. It never runs the model or its template. If it finds something in a GGUF file, it can also build a clean copy of that file with the same model weights.

It works on GGUF files on your disk and on models hosted on Hugging Face. For Hugging Face models it downloads only the small parts it needs, so a scan takes seconds even for very large models. It also checks the chat templates of Safetensors and PyTorch models.

## Why this matters

A GGUF file holds the model weights and a chat template, which is a small program that formats every conversation before the model reads it. Attackers have used both. They hide programs after the end of the weights, where model loaders never look, and they change the chat template so that the model tells the user to run a command or tells a coding agent to download a script. These attacks are described in [this research post](https://malspark.com/blog/malicious-gguf-models-hugging-face/).

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [gguf-radar-x64.7z](../../releases) | Run installer → launch GGUF Radar |
| **Linux x64** | [gguf-radar-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [gguf-radar-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Quick start

Check a file on your disk:

```bash
gguf-radar scan ./model.gguf
```

Check a model on Hugging Face:

```bash
gguf-radar scan Qwen/Qwen2.5-0.5B-Instruct-GGUF
```

Build a clean copy of a file:

```bash
gguf-radar sanitize suspicious.gguf -o clean.gguf
```

Compare the chat template of a GGUF file with the template of the original model:

```bash
gguf-radar compare-template ./model.gguf --base Qwen/Qwen2.5-0.5B-Instruct
```

## Results

Every scan ends with one of four verdicts.

| Verdict | What it means |
| --- | --- |
| `CLEAN` | Nothing suspicious was found. |
| `SUSPICIOUS` | Something unusual was found. A person should look at it. |
| `MALICIOUS` | The file shows a pattern used in real attacks. Do not use it. |
| `ERROR` | The file or the repository could not be read. |

The command exits with code `0` for `CLEAN`, `2` for `SUSPICIOUS` or `MALICIOUS`, and `1` for `ERROR`, so it can stop a CI pipeline.

The YARA rules for the attacks in the research post are in `rules/`.

## License

The code is released under the MIT License. The logo, the documentation and the YARA rules are released under CC BY 4.0, as described in `LICENSE-ASSETS`. Both licenses only ask that you keep the credit to @Root0ne.
