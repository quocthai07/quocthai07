# Đổng Quốc Thái

I'm an Information Technology student at Ho Chi Minh City University of Education (HCMUE). I study how computer vision models recognize classroom activities and how to interpret their predictions through movement.

## [lesson](https://github.com/quocthai07/lesson) · Classroom action recognition

**What distinguishes writing from using a phone when both involve looking down?**

In *lesson*, I explore this question using EduAction, a dataset of 350 classroom videos across seven activities. I approach the problem from two angles. VideoMAE predicts the activity from a clip. A separate analysis tracks upper-body movements to describe what the person does.

| Notebook | What to look for |
| --- | --- |
| [01 · Dataset preparation](https://github.com/quocthai07/lesson/blob/main/stage_0_data_preparation/01_prepare_dataset.ipynb) | Five balanced folds. Each video appears in the test set once. |
| [02 · VideoMAE](https://github.com/quocthai07/lesson/blob/main/stage_1_backbone/01_train_videomae.ipynb) | Fine-tuning, per-class scores and the confusion matrix for the first fold. |
| [03 · Motion concepts](https://github.com/quocthai07/lesson/blob/main/stage2/stage_2a_motion/01_motion_concept_rebuild.ipynb) | 11 upper-body keypoints and 24 motion concepts, including head and wrist movements. |

**First-fold result.** VideoMAE correctly classified **59 of 70 clips (84.3%)**. It labeled one writing clip as phone use and one phone-use clip as writing. The score covers one fold of the five-fold protocol.

**Open question.** Can wrist motion help explain these errors when head posture alone is ambiguous?

## Selected software projects

- **[CampusMate](https://github.com/quocthai07/campusmate)** · A React Native study planner that schedules reminders on Android so students receive alerts even when offline. [Verification notes](https://github.com/quocthai07/campusmate/blob/main/docs/VERIFICATION.md)
- **[HCMUE Warehouse Management](https://github.com/quocthai07/HCMUE-warehouse-management)** · A .NET and PostgreSQL inventory system that reserves items on approval and deducts them from stock at handover.
