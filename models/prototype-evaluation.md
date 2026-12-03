# BuildRush block detector prototype

Fine-tuned YOLO11n on 13 photos with 44 labeled blocks. Used 3 validation photos and 6 held-out test photos from the submitted batch. Skipped 3 duplicate attachments.

The test used the exported ONNX model with phone-sized JPEGs, confidence ≥ 0.65, and one-to-one, class-independent matching at IoU ≥ 0.50. The background column counts missed blocks and the background row counts unmatched predictions.

| Actual / predicted | Sand | Rock | Brick | Background |
|---|---:|---:|---:|---:|
| Sand | 7 | 0 | 0 | 0 |
| Rock | 0 | 6 | 0 | 0 |
| Brick | 0 | 0 | 6 | 1 |
| Background | 0 | 0 | 0 | 0 |

The detector returned the exact per-class tally in 5/6 photos. The scoring worker accepted and counted 4/6 correctly using its default retake rules.

All visible blocks in this test set were inside the finish zone. The worker used the full frame. These results do not measure automatic white-sheet boundary detection.

| Photo | Expected Sand/Rock/Brick | Predicted Sand/Rock/Brick | Expected Classic | Worker Classic | Expected Challenge target | Worker Challenge target |
|---|---|---|---:|---:|---|---|
| 02 | 1/2/1 | 1/2/1 | 190 | 190 | 1/2/1 | 1/2/1 |
| 09 | 2/0/2 | 2/0/1 | 180 | Retake | 2/0/2 | Retake |
| 10 | 2/0/2 | 2/0/2 | 180 | 180 | 2/0/2 | 2/0/2 |
| 11 | 1/2/1 | 1/2/1 | 190 | 190 | 1/2/1 | 1/2/1 |
| 12 | 1/2/1 | 1/2/1 | 190 | 190 | 1/2/1 | 1/2/1 |
| 25 | 0/0/0 | 0/0/0 | 0 | Retake | No match | Retake |

The booth should validate fresh photos from the actual finish zone before using this model for prize scoring. The test images share a capture setting and similar physical blocks with training. The included ONNX file works with the existing local scoring worker and accepts the classes sand, rock, and brick.
