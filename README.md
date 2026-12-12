# VideoML Editor

**Medical video analysis and annotation software for evaluating fluoroscopy exams**

---

## About the Project

**VideoML Editor** is a medical video analysis tool built to help physicians and speech-language pathologists evaluate **VFSS** (Videofluoroscopic Swallowing Study) fluoroscopy exams using the **ASPEKT** method.

It loads AVI and MP4 videos, lets you step through them frame by frame, and lets you create structured annotations directly on the video. The software provides features for:

- Creating and editing **points**, **lines**, **angles**, and **masks** (free-hand selection and brush)
- Visually recording relevant clinical events
- Exporting binary masks for use in Machine Learning pipelines
- Organizing frames of interest and their associated geometries in a hierarchy

---

## Target Audience

| Profile | Use |
|---------|-----|
| **Healthcare professionals** | Temporal and spatial analysis during clinical swallowing assessment |
| **Researchers** | Quantitative swallowing studies in healthcare |
| **Students** | Systematic annotation of medical videos for learning or research |

---

## Important Notice

> This software is a **proof of concept under development**, built to show that a video player, annotation tools, and an object management structure can be combined in a single environment.
>
> - Some features are still being expanded
> - Performance may vary depending on video size and annotation complexity
> - **This version has not yet undergone formal clinical validation**

---

## Requirements

### Operating System
- Windows 10/11
- Linux (Ubuntu 20.04+)
- macOS 11+

### Dependencies
- Python 3.10 or later
- PySide6 (Qt6 for Python)

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/caioseda/MLVideoEditor.git
cd MLVideoEditor
```

### 2. Create a virtual environment (recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the dependencies

Install the libraries listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

---

## How to Run

### Option 1: Run the main file

```bash
python main.py
```

---

## Quick Start Guide

### Loading a Video
- **Menu:** File → Open
- **Drag & Drop:** Drag the video file into the program window
- **Supported formats:** AVI, MP4

### Navigation
| Action | Control |
|--------|---------|
| Play/Pause | ▶/⏸ button or `Space` |
| Forward 1 frame | `→` (right arrow) |
| Back 1 frame | `←` (left arrow) |
| Go to position | Click on the timeline |

### Annotation Tools
| Tool | Button | Description |
|------|--------|-------------|
| Select | 🖱 | Default cursor |
| Hand (Pan) | ✋ | Move the view while zoomed in |
| Point | ● | Mark points of interest |
| Line | ╱ | Draw lines |
| Angle | ∠ | Measure angles (Shift = 90°) |
| Free-hand | ◌ | Free drawing for masks |
| Brush | 🖌 | Brush for masks |

### Configuring Tools
- **Right-click** a tool button to open its color, size, and thickness options

### Exporting a Binary Mask
1. Create a mask using Free-hand or Brush
2. In the frame tree, **right-click** the mask (▣)
3. Select "Create binary mask..."
4. Choose where to save the PNG file

---

## 📁 Project Structure

```
MLVideoEditor/
├── videoml_editor/
│   ├── __init__.py
│   ├── app.py                 # Application entry point
│   ├── main_window.py         # Main window and UI logic
│   ├── video_view.py          # Video display and annotations
│   └── player_controller.py   # Video playback control
├── README.md
├── requirements.txt
├── main.py
└── ...
```

---

## Features

### Implemented
- [x] Video loading (AVI, MP4)
- [x] Frame-by-frame navigation
- [x] Play/pause controls
- [x] Zoom and pan in the viewer
- [x] Point annotation
- [x] Line annotation
- [x] Angle annotation (with 90° snapping via Shift)
- [x] Free-hand mask
- [x] Brush mask
- [x] Binary mask export (PNG)
- [x] Hierarchical organization of frames and geometries
- [x] Rename/delete annotations

### In Development
- [ ] Saving/loading projects
- [ ] Exporting annotations in a structured format
- [ ] Support for more video formats
- [ ] Clinical validation

---

*Developed to support clinical analysis and research in videofluoroscopic swallowing studies.*


## Authors
Developed by **Vinicius Costa** and **[Caio Seda](https://github.com/caioseda)**
as the final project for the *Machine Learning* course (PhD in Computer Science, UNIVERSITY).

**My contributions:** Annotation Tools
