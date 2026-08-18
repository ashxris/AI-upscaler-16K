# AI Photo Upscaler - Up to 16K

Upscale old, blurry, or low-resolution photos with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) in Google Colab. The notebook targets up to 16K pixels on the image's long edge and downloads the processed images automatically.

[Open the notebook in Google Colab](https://colab.research.google.com/github/ashxris/AI-upscaler-16K/blob/main/AI_Upscaler_16K.ipynb)

## Features

- AI image upscaling with the `RealESRGAN_x4plus` model
- Target long-edge resolution from 1K to 16K
- Batch upload and automatic downloads
- Tiled inference to reduce GPU memory usage
- No face-restoration pass, tracking, analytics, or third-party logging

## Requirements

- A Google account with access to [Google Colab](https://colab.research.google.com/)
- An image file in a format supported by PIL/Real-ESRGAN
- A Colab GPU runtime for practical processing speeds

The notebook installs Real-ESRGAN and its Python dependencies inside the Colab runtime. No local Python setup is required.

## Usage

1. Open `AI_Upscaler_16K.ipynb` in Google Colab using the link above.
2. Run **Cell 1: Install AI Upscaling Engine** once per runtime session. It clones Real-ESRGAN, installs dependencies, and applies a compatibility patch.
3. Run **Cell 2: Upload Photos & Execute Up-to-16K Upscaling**.
4. Select one or more photos when prompted. Each completed result is downloaded automatically.
5. To process another batch, run Cell 2 again. Re-run Cell 1 if the Colab runtime restarts.

## Settings

The main controls are at the top of Cell 2:

| Setting | Default | Description |
| --- | ---: | --- |
| `TARGET_LONG_EDGE` | `15360` | Desired maximum long-edge size in pixels. Use `7680` for 8K or `3840` for 4K. |
| `MAX_OUTSCALE` | `16` | Maximum scale factor applied to any input image. |
| `TILE_SIZE` | `400` | Tile size used during inference. Lower this value if the GPU runs out of memory. |

The notebook calculates the required scale factor for each upload, while enforcing the `MAX_OUTSCALE` ceiling. Output size and processing time increase substantially at higher resolutions.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| `CUDA out of memory` | Lower `TARGET_LONG_EDGE` or reduce `TILE_SIZE` to `200`. |
| No output files are generated | Let Cell 2 finish; interrupting it before the final write can leave no results. |
| `NameError` involving Real-ESRGAN | Run Cell 1 again after a runtime restart. |
| Downloads do not start | Allow browser pop-ups for `colab.research.google.com`. |
| Runtime disconnects or no GPU is available | Wait and retry, or use a Colab plan with more reliable GPU access. |

## Privacy and data handling

Images are uploaded to the active Google Colab runtime for processing and are not sent to a project server. The notebook communicates with GitHub and PyPI to retrieve the model and dependencies, and with the browser to upload and download files. Colab runtime storage is temporary and can be cleared when the session ends.

## Project structure

```text
.
├── AI_Upscaler_16K.ipynb
└── README.md
```

## Attribution

This project uses [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) for image upscaling. Please review its license and the licenses of its dependencies before redistributing or deploying the notebook.