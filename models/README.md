# Model weights

The repository does not commit the YOLOv8 model binary. By default, `YOLO_MODEL=yolov8n.pt`; Ultralytics downloads that pretrained weight file into its local model cache when first loaded. To keep a copy in this folder, download the official `yolov8n.pt` file and set `YOLO_MODEL=models/yolov8n.pt` in `.env`.

Do not commit custom model weights unless you have confirmed their licensing and repository size requirements.
