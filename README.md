<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Image Lab: a node graph turning noise into a finished picture">

The image station of Corevia. It is for the moment when one good picture is not enough and you need the same look twenty times. I use it to build repeatable pipelines for product and game visuals.

<sub>Built on [ComfyUI](https://github.com/Comfy-Org/ComfyUI) by Comfy Org and contributors · GPL-3.0 · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

## Why nodes instead of a prompt box

A prompt box gives you a result. A node graph gives you the recipe. You can change the model and keep everything else, compare two seeds side by side, or hand the whole pipeline to someone as a file. When you change one step, only that step and the ones after it run again.

## Start with a blueprint

The [blueprints](blueprints) folder holds 38 ready pieces. These are the ones I would open first:

| You want to | Open |
|---|---|
| Make a picture from text | `Text to Image (Z-Image-Turbo)` |
| Change something in a photo | `Image Edit (Qwen 2511)` or `Image Inpainting (Qwen-image)` |
| Keep a pose or an outline | `Pose to Image` or `Canny to Image` |
| Split a picture into layers | `Image to Layers (Qwen-Image Layered)` |
| Turn a picture into a 3D model | `Image to Model (Hunyuan3d 2.1)` |
| Bring a picture to life | `Image to Video (Wan 2.2)` |
| Finish it off | `Color Curves`, `Film Grain`, `Sharpen` |

## Run it

For Windows or Linux with an NVIDIA card:

```bash
git clone https://github.com/Berkedrms/corevia-image-lab.git
cd corevia-image-lab
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
pip install -r requirements.txt
python main.py
```

Then open `http://127.0.0.1:8188`. A Python virtual environment keeps this apart from your other projects.

Put your models in `models/checkpoints`. For AMD, Intel and Apple cards, see the install section of [UPSTREAM.md](UPSTREAM.md#manual-install-windows-linux). No suitable card? `python main.py --cpu` works, only slowly.

## In Corevia Labs

Corevia Labs talks to this engine in the background. You write a request in the app, and Image Lab does the drawing on your own machine.

## Credits

Corevia Image Lab stands on [ComfyUI](https://github.com/Comfy-Org/ComfyUI) by Comfy Org and contributors. The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Corevia'nın görsel istasyonu. Ürün ve oyun görselleri için akışı bir kez kurup tekrar tekrar çalıştırmak için kullanıyorum. 38 hazır şablonla geliyor ve kendi ekran kartında çalışıyor.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · [Skills](https://github.com/Berkedrms/corevia-skills) · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · **Image Lab** · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
