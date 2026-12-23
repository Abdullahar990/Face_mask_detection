# Face mask detection

YOLOv8n fine-tuned to find faces with a mask, without a mask, and with a mask worn incorrectly. The notebook also converts the XML annotations to YOLO labels and splits the data 80/20.

**More:** https://m-abdullah-ab.vercel.app/projects/face-mask

## Run it

Open `Face_mask_Detection.ipynb` in Google Colab with a GPU. `requirements.txt` lists the packages it imports.

- Dataset: Kaggle `andrewmvd/face-mask-detection`. The notebook downloads it and moves it to `/content/face-mask-detection/`.
- Weights: `yolov8n.pt` is downloaded automatically. Training writes `runs/detect/train/weights/best.pt`.
- Test image: put your own `imagewithmask.jpg` in `/content/`.

It trains for 100 epochs at 640 px.

## Limits

- No metric was saved and the trained weights are not in the repo.
- The third class in `data.yaml` is now named `mask_weared_incorrect`, the same as in the XML annotations. The class ids did not change. The saved output comes from the old code.
- GitHub Actions only checks that the code cells are valid Python (`pytest`). It does not run them.
