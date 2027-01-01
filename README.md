# little-genie-dataset

Iteration 1 dataset for **Little Genie** (*The Legend of Zelda: The Minish Cap*, GBA).

- **Resolution:** 240x160 RGB (`libx264`, `yuv444p`, `crf=12`)
- **Frame rate:** 20 FPS (3:1 downsampled from ~60 FPS native)
- **Episodes:** 60 total (54 train, 6 val) x 600 frames = 36,000 frames (30.0 min)
- **Actions:** synchronized `actions.npz` (10-bit GBA buttons: `up, down, left, right, a, b, l, r, start, select`; `action_duty[t]` is executed to reach `frames[t]`)
- **Total size:** ~92 MB

## Clone on a cloud GPU
```bash
git clone --depth 1 https://github.com/boldbug1/little-genie-dataset.git dataset
```
Data will be available at `dataset/iter1`.
