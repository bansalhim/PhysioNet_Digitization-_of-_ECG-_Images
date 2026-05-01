# PhysioNet_Digitization-_of-_ECG-_Images

## Project Overview

This project focuses on reconstructing digital ECG signals from ECG images using deep learning techniques. The goal is to convert ECG image segments into corresponding 12-lead ECG signal values.

The project is based on the PhysioNet ECG Image Digitization dataset.

## Problem Statement

Many legacy ECG systems store ECG recordings as images instead of digital signal data. This makes automated analysis difficult. This project attempts to reconstruct numerical ECG signals from ECG image inputs so that they can be processed by modern deep learning and signal processing systems.

## Dataset

Dataset used: PhysioNet ECG Image Digitization Dataset

Each ECG record contains:

- Multiple ECG image files in `.png` format
- One corresponding `.csv` file containing 12-lead ECG signal values

The original dataset size was approximately 85GB. A representative subset of around 5GB was created using random sampling.

## Dataset Structure

```text
sample_train/
│
├── 972085095/
│   ├── 972085095-0001.png
│   ├── 972085095-0003.png
│   ├── ...
│   └── 972085095.csv
│
├── 629987266/
│   ├── image files
│   └── signal csv
