# Pose Event Shape Pseudocode Notes

```
pose = {
  score: 0.98
  keypoint: {
    0: {
      score: confidence %
      part: bodypart_name
      position: {
        x: num
        y: num
      }
    }
  }
}
```