## Overview

Pipeline for motion deblurring and object detection using classical
and deep learning methods on the GoPro / COCO-blur dataset.

## Setup Instructions

1. Clone the repository: `git clone <your-repo-url>`
2. Install dependencies: `pip install -r requirements.txt`
3. Download dataset (see Dataset section below)
4. Run `jupyter notebook project.ipynb`

## Dataset

- Blurry COCO 2017 val: https://www.kaggle.com/datasets/iamravigarg/cocoblur
- Original COCO 2017: https://cocodataset.org/#download

## Project Structure

- `task2/` - Image deblurring (Wiener + Richardson-Lucy)
- `task3/` - Object detection analysis
- `task4/` - Dataset preparation and model training
- `task5/` - Performance comparison and analysis
- `ai_logs/` - AI tool prompts and outputs (attribution log)

## AI Tool Usage

All AI-generated code is documented in `ai_logs/log.md` with
prompts, outputs, and my review notes.
