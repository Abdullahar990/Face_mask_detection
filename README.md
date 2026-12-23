# Face mask detection

YOLOv8n fine-tuned to find faces with a mask, without a mask, and with a mask worn incorrectly. The notebook also converts the XML annotations to YOLO labels and splits the data 80/20.

**More:** https://portfolio-zeta-flame-50.vercel.app/projects/face-mask

## Run it

Open `Face_mask_Detection.ipynb` in Google Colab with a GPU. It uses the Kaggle dataset `andrewmvd/face-mask-detection` and trains for 100 epochs at 640 px.

## Limits

- No metric was saved and the trained weights are not in the repo.
