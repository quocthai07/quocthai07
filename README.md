<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/cover-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/cover-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="Dong Quoc Thai · Computer vision · Video understanding and human motion · HCMUE">
</picture>

<p align="center">
  <a href="mailto:dongquocthai.31082006@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-Gmail-dark.svg"><img src="assets/contact-Gmail-light.svg" width="54" alt="Gmail" title="Gmail"></picture></a> &nbsp;
  <a href="https://www.facebook.com/share/1BqMV37KV6/?mibextid=wwXIfr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-Facebook-dark.svg"><img src="assets/contact-Facebook-light.svg" width="54" alt="Facebook" title="Facebook"></picture></a> &nbsp;
  <a href="https://github.com/quocthai07?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-Github-dark.svg"><img src="assets/contact-Github-light.svg" width="54" alt="GitHub" title="GitHub"></picture></a>
</p>

I'm an Information Technology student at **Ho Chi Minh City University of Education**. I study how computer vision models recognize classroom activities, especially when two actions look similar in a single frame.

## Technology stack

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/tools-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/tools-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg">
  <img src="assets/tools-light.svg" width="100%" alt="Languages: Python, C#, JavaScript, TypeScript, Java, PHP. Web &amp; scripting: HTML, CSS, SQL, Bash, PowerShell. Vision &amp; ML: PyTorch, OpenCV, scikit-learn, Jupyter, Colab. Web &amp; mobile: React, React Native, Expo, Vite, Android. Backend &amp; data: ASP.NET Core, EF Core, PostgreSQL, SQLite, SQL Server. Tools &amp; testing: Git, Docker, xUnit, Playwright">
</picture>

## [lesson](https://github.com/quocthai07/lesson) · Classroom action recognition

**When a student looks down, what distinguishes writing from using a phone?**

In [EduAction](https://github.com/quocthai07/lesson/blob/main/stage_0_data_preparation/01_prepare_dataset.ipynb), both activities can involve a lowered head and a hand near the desk. I fine-tuned [VideoMAE](https://github.com/quocthai07/lesson/blob/main/stage_1_backbone/01_train_videomae.ipynb) on classroom clips and examined which activities it confused. In a separate [pose analysis](https://github.com/quocthai07/lesson/blob/main/stage2/stage_2a_motion/01_motion_concept_rebuild.ipynb), I track 11 upper-body keypoints to describe movements of the head, shoulders and wrists.

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/matrix-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/matrix-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/matrix-dark.svg">
  <img src="assets/matrix-light.svg" width="100%" alt="Fold 1 test accuracy was 84.3%, or 59 of 70 clips. Correct counts out of 10 were drinking 10, listening 8, phone use 9, sleeping 8, talking 8, computer use 8 and writing 8.">
</picture>

VideoMAE classified one writing clip as phone use and one phone-use clip as writing. **My next question** is whether wrist movement helps distinguish these two cases.

<details>
<summary><b>How I evaluated the model</b></summary>

The dataset contains 350 clips across seven activities. I prepared five balanced folds. Each fold uses 224 training clips, 56 validation clips and 70 test clips.

The matrix shows the **first fold only**. Each row contains ten test clips from one activity. The diagonal counts correct predictions, and the green cells show errors. Empty cells represent zero clips.

[Inspect the split](https://github.com/quocthai07/lesson/blob/main/stage_0_data_preparation/01_prepare_dataset.ipynb) · [Read the classification report](https://github.com/quocthai07/lesson/blob/main/stage_1_backbone/01_train_videomae.ipynb)

</details>

<details>
<summary><b>What pose tracking can tell us</b></summary>

The motion notebook defines 24 movement concepts. To check whether the tracker follows the right person, I compare a skeleton overlay on the source video with the same skeleton on a blank background.

Five clips produced no visible keypoints in the recorded run. Those clips need review before I can interpret missing movement as stillness.

[Explore the tracking audit](https://github.com/quocthai07/lesson/blob/main/stage2/stage_2a_motion/01_motion_concept_rebuild.ipynb)

</details>

## Software projects

**[CampusMate](https://github.com/quocthai07/campusmate)** &nbsp; · &nbsp; React Native, ASP.NET Core<br>
The Android app fetches two weeks of reminders and schedules them locally so students can receive alerts offline. [Verification notes](https://github.com/quocthai07/campusmate/blob/main/docs/VERIFICATION.md)

**[HCMUE Warehouse Management](https://github.com/quocthai07/HCMUE-warehouse-management)** &nbsp; · &nbsp; .NET, PostgreSQL<br>
The system reserves items when a request is approved and deducts them at handover. Staff can see how many items are on the shelf and how many are still available.
