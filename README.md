# TinyGPT

A tiny version of ChatGPT's core idea. It reads text, learns to guess the next character, and then writes new text on its own.

## Run it

```bash
pip install torch
python tiny_gpt.py
```

In Google Colab, paste the file into one cell and run it.

## Use your own text

Change this line at the top of `tiny_gpt.py`:

```python
TEXT_FILE = "input.txt"
```

More text gives better results.

## How it works

1. Turn each character into a number.
2. Show the model some text and ask it to guess the next character.
3. Use self-attention, so each character can look back at the characters before it.
4. If the guess is wrong, adjust the model a little. Repeat many times.
5. To write new text, guess a character, add it, and repeat.

## What is self-attention?

Each character decides which earlier characters matter most for the next guess. It can only look backwards, never ahead, so it can't cheat.

## Settings

| Setting | What it does |
|---------|--------------|
| `TRAIN_STEPS` | How long it trains |
| `EMBED_SIZE` | How big the model is |
| `TEMPERATURE` | Low = safe, high = more random |

## Results

- **Loss** shows how wrong the model is. It should go down.
- With the small built-in text, it mostly memorizes it. A bigger file gives better output.

## Limitations

- Small model, one attention head
- Works letter by letter, so it can invent odd words
