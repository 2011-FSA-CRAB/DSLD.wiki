# Pose Event Shape Pseudocode Notes

```
poses: {
  0: {
    pose: {
      score: 0.98
      keypoints: {
        0: {
          score: confidence %
          part: body_part_name
          position: {
            x: num
            y: num
          }
        }
       ...keypoints 1-16
      }
    }
  }
}
```