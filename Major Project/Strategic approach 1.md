
*Idea:*
Instead of just training data on a yolo model directly, we first find the scenarios or vehicles that the base yolov11s (pretrained) model performs bad on. Then we simply train the model by targeting on those weaknesses. 

Objectives:
1. Validate the model on our dataset.
2. Extract the classes from the dataset to train on them specifically.
3. Train on them with care so as to not destroy the generalization.

