# Hand Surfer

Long sessions at a keyboard and mouse keep your wrists and fingers in the same tense positions for hours. Hand Surfer turns a short break into exercise for them. You play a simple game using only hand gestures, and each gesture stretches, bends or relaxes your fingers and wrists. That eases the strain and makes taking a break more fun.

Play an endless-runner game (running in BlueStacks) with your hands. A webcam tracks both hands with MediaPipe, a small neural network classifies the gesture, and the matching arrow key or Space is sent to the game.

## Demo

[▶ Watch the test video](assets/demo.mp4)

## How it works

1. **Hand tracking**: MediaPipe finds 21 landmarks per hand (`Hand_Track/HandTrackingModule.py`).
2. **Features**: for each hand, the joint angles of every finger, the finger spread, and the wrist position (`Hand_Track/Math/angle_math.py`).
3. **Classifier**: a Keras dense network trained on those features (`ANN/train_gen.py`).
4. **Control**: when both hands are visible and confidence is at least 0.7, the gesture is turned into a key press (`ANN/predict_control.py`). A key only fires on a change away from `standby`, so holding a gesture doesn't repeat it.

| Gesture           | Key   | In game     |
|-------------------|-------|-------------|
| `left_fist_hook`  | ←     | Move left   |
| `right_fist_hook` | →     | Move right  |
| `fingers_bend`    | ↓     | Roll        |
| `finger_spread`   | ↑     | Jump        |
| `ermm`            | Space ×2 | Hoverboard / special |
| `standby`         | none  | Neutral     |

## Requirements

- **Windows**: window focusing uses `pywin32` (`win32gui`).
- A webcam
- [BlueStacks](https://www.bluestacks.com/) with the game open (the window title must be `BlueStacks App Player`)
- Python 3.10 (conda)

```bash
conda env create -f Hand_Surfer.yaml
conda activate portidhee
```

Main packages: `mediapipe`, `opencv-python`, `tensorflow`, `scikit-learn`, `pynput`, `pywin32`.

## Usage

The scripts use relative paths, so run each one from its own folder.

### 1. Collect gesture data (optional, sample data is included)

```bash
cd Hand_Track
python Collect_Data.py
```

Enter a gesture name when asked, for example `finger_spread`. Hold the gesture in front of the camera with both hands. Recording stops after 1000 frames, or when you press Esc. The data is saved as `ANN/data/<name>.csv`, and the file name becomes the class label.

### 2. Train

```bash
cd ANN
python train_gen.py
```

This trains on every CSV in `ANN/data/` and saves the model, label encoder, scaler, and confusion matrix to `ANN/models/<timestamp>/`.

### 3. Play

```bash
cd ANN
python predict_control.py
```

This loads the newest folder in `ANN/models/`, brings BlueStacks to the front, and starts sending keys. Press Esc in the camera window to quit.

`predict.py` does the same classification without sending any keys, which is useful for testing.

## Project layout

```
ANN/
  data/            gesture CSVs (one file per class)
  models/          timestamped training runs
  train.py         older training script (saves to the current folder)
  train_gen.py     training script (saves to models/<timestamp>/)
  predict.py       live prediction only
  predict_control.py  live prediction and game control
Hand_Track/
  HandTrackingModule.py  MediaPipe wrapper
  Collect_Data.py        dataset recorder
  Math/                  angle and CSV helpers
control_sub/       window-focus experiments
junk/              old prototypes
Hand_Surfer.yaml   conda environment
```
