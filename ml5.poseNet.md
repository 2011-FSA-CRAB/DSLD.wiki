# Pose Event Shape Pseudocode Notes

[Official Documentation](https://learn.ml5js.org/#/reference/posenet)


eg. Get the X-axis of the nose: `noseX = poses[0].pose.keypoints[0].position.x`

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