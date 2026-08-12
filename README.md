#  Argus: Autonomous PointGoal Navigation & Stereo Dataset Generator

**Argus** is an autonomous 3D spatial navigation and synthetic data generation engine built on top of **Habitat-Sim** and **Matterport3D (MP3D)**. The platform features dual-camera stereo vision capture, real-time synchronized telemetry logging, and modular navigation architectures ranging from VLM-driven language prompts to deterministic $(X, Y, Z)$ vector heading control.

---

##  Key Features

* **3D PointGoal Vector Navigation:** Direct spatial targeting using proportional heading control and ground-plane Euclidean distance vectors.
* **Dual-Camera Stereo Vision:** Synchronized stereo frame capturing (left/right channels) for visual odometry and spatial perception research.
* **Synchronized Telemetry Logging:** Real-time extraction of camera positions, quaternion rotations, collision flags, and step-by-step motor actions exported to `.csv`.
* **Multi-Mode Execution Pipeline:**
  1. **`Argus.py`** *(Primary)*: Coordinate-driven PointGoal autonomous navigation.
  2. **`viewer_auto_lngprmpt.py`**: VLM-based natural language prompt navigation (powered by Ollama/Llava).
  3. **`viewer_human.py`**: Interactive manual teleoperation (WASD) for scene exploration and dataset gathering.

---

##  Project Structure

* `Argus.py` — Final primary production engine using PointGoal $(X, Y, Z)$ navigation.
* `viewer_auto_lngprmpt.py` — VLM autonomous navigation mode using natural language goals.
* `viewer_human.py` — Manual human teleoperation mode for data collection.
* `scene_links_mp3d.md` — Curated MP3D scene `.glb` links and asset setup instructions.
* `IMPLEMENTATION_GUIDE.md` — Code walkthrough detailing modified core logic blocks.

---
##  Sample Dataset Download

If you wish to inspect pre-rendered dual-camera stereo outputs, camera metadata, and synchronized CSV telemetry logs without executing the simulation engine:

*  **Download Sample Dataset:** [Google Drive - Argus Sample Telemetry & Stereo Frames](https://drive.google.com/file/d/1R4Zl_OjFp0CV-thyMVfrrWZQQP3tfToK/view?usp=sharing)

The dataset archive contains:
* **Stereo Imagery:** Synchronized Left/Right camera RGB PNG renders (`.png`).
* **Camera Calibration Metadata:** Stereo camera configuration and parameter files (`.yaml`).
* **Telemetry Logs:** Real-time CSV output containing timestamped 3D camera coordinates $(X,Y,Z)$, orientation quaternions $(w,x,y,z)$, and motor actions (`.csv`).

---

##  Quick Start & Usage

### 1. Requirements
* Python 3.8+
* `habitat-sim`
* `numpy`, `opencv-python`, `quaternion`

### 2. Launching Modes

#### A. Coordinate Autonomous Navigation (Argus Engine)
```bash
python Argus.py --scene path/to/scene.glb
```
* Press **`G`** in the viewport window.
* Enter target coordinates (e.g., `2.5 -1.2 10.4`).
* Watch Argus auto-align its vector heading and navigate to the goal while logging stereo frames and CSV telemetry!

#### B. Language Prompt VLM Mode
```bash
python viewer_auto_lngprmpt.py --scene path/to/scene.glb
```
* Press **`G`** and enter a prompt (e.g., *"go to the sofa"*).

#### C. Manual Human Teleoperation
```bash
python viewer_human.py --scene path/to/scene.glb
```
* Use standard keyboard controls (`W`/`A`/`S`/`D`) to navigate manually.

---

##  Data Output Format

Output datasets are logged in real-time under `captured_frames/`:
* **Stereo Frames:** `frame_YYYYMMDD_HHMMSS_XXX.png`
* **Telemetry Logs (`.csv`):** Logs timestamps, $X, Y, Z$ camera coordinates, orientation quaternions ($w, x, y, z$), and active control actions.
