# Smartan Unity: CSV-Driven Animation

> Animates a rigged Unity character from a CSV of body keypoints, without animation clips.

Each CSV row describes one pose. The script converts the keypoints to 3D positions and rotates the character's spine, arms and legs to match.

## Files

- `Assets/KeypointIKAnimator.cs` - loads the CSV and applies each pose
- `Assets/AnimeNaturalEnvironment/` - environment art and camera scripts

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Smartan-Unity.git
cd Smartan-Unity
git lfs pull
```

Large files are stored with [Git LFS](https://git-lfs.com/), so install it first.

1. Install Unity **2022.3.62f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open a scene from the `Assets` folder and press **Play**.

## Setting up a character

1. Add `KeypointIKAnimator` to a character with a Mixamo-style skeleton.
2. Assign the hips, spine, head, arm and leg bones in the Inspector.
3. To use your own motion, replace the included `Assets/StreamingAssets/keypoints.csv`. Sample files are in the [smartan](https://github.com/DURKESH-KUMAR/smartan) repository.
4. Adjust the settings if the pose looks wrong:

| Setting | Purpose |
| --- | --- |
| `frameRate` | Seconds between frames (default 0.1) |
| `heightScale`, `depthScale` | Convert keypoint units to Unity units |
| `yOffset`, `zOffset` | Move the character |
| `imageHeight` | Height of the source video in pixels |

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
