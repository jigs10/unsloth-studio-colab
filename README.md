# Unsloth Studio on Colab

Run [Unsloth Studio](https://unsloth.ai) on Colab's free GPU and open it in your browser through a Cloudflare tunnel. Search any GGUF model in the UI, load it, and chat.

## Requirements

- A Colab notebook with the runtime set to **T4 GPU**
- Internet access (on by default in Colab)

## Usage

Open `unsloth_studio_colab.ipynb` and run the cells in order:

1. **Install** - installs Unsloth (once per session).
2. **Start Studio** - launches Studio on port `8899`. You want a `200` response at the end.
3. **Get the public link** - starts a Cloudflare tunnel and prints a `https://*.trycloudflare.com` URL.
4. **First-login password** - prints the bootstrap password. Paste it into **Current password** on the login page, then set your own.

## Notes

- Keep the session running. Closing it stops Studio and the tunnel link.
- The tunnel link changes every time you restart the tunnel, and anyone with it can reach your login page.
- If `unsloth` is not found, the install did not finish. Rerun cell 1.
- If cell 2 does not print `200`, run `!tail -n 30 /content/studio.log` to see the error.
- If a model runs out of memory, pick a smaller quant or lower the context length in Studio.
