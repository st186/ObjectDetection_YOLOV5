# Custom object detection with YOLOv5

YOLOv5s trained from scratch to find eight kinds of object in photos from Google's Open Images dataset: apple, ball, bird, bus, cat, dog, elephant and person.

## Results

| Data | Images | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|---|
| Validation | 537 | 0.79 | 0.73 | **0.78** | 0.50 |
| Separate test set | 112 | 0.45 | 0.38 | **0.39** | 0.20 |

The model does much worse on the separate test set. By class:

| Class | mAP@0.5 on the test set |
|---|---|
| Bus | 0.72 |
| Dog | 0.64 |
| Bird | 0.59 |
| Elephant | 0.40 |
| Cat | 0.29 |
| Apple | 0.26 |
| Ball | 0.24 |
| Person | 0.00 |

It missed almost every person, which makes that class the first thing to investigate. Check the labels, then the variety of the training photos.

## Files

| File | Purpose |
|---|---|
| `Custom_YOLOv5_OpenImages_Training.ipynb` | Training, in Google Colab |
| `Custom_YOLOv5_OpenImages_Testing.ipynb` | Scoring on the separate test set |
| `data.yaml`, `test_data.yaml` | Class names and image folders |

The images and trained weights are not included.

## Run it

**1. Download the images**

```bash
pip3 install oidv6
oidv6 downloader en --dataset dataset --type_data all --classes Apple Ball Bird Bus Cat Dog Elephant Person --limit 1500 --multi_classes
```

**2. Convert the labels** to YOLOv5 format. The notebook uses an export from Roboflow.

**3. Train.** The notebook uses a fixed version of YOLOv5 and its own small config file, `custom_yolov5s.yaml`, which it creates:

```bash
git clone https://github.com/ultralytics/yolov5 && cd yolov5
git reset --hard 886f1c03d839575afecb059accf74296fad395b6
pip install -r requirements.txt
python train.py --img 416 --batch 16 --epochs 100 --data ../data.yaml --cfg ./models/custom_yolov5s.yaml --weights '' --name yolov5s_results --cache
```

**4. Test, then try it on your own images**

```bash
python test.py --weights runs/train/yolov5s_results/weights/best.pt --data ../test_data.yaml --task test
python detect.py --weights runs/train/yolov5s_results/weights/best.pt --img 416 --conf 0.4 --source path/to/images
```

## Licences

- This repository: MIT, see [LICENSE](LICENSE).
- [YOLOv5](https://github.com/ultralytics/yolov5) by Ultralytics has its own licence.
- [Open Images](https://storage.googleapis.com/openimages/web/index.html): annotations are CC BY 4.0, and images are listed as CC BY 2.0.
