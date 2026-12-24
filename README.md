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

**Can wrist movement help distinguish writing from using a phone?**

A student looking down at a desk could be doing either. In [lesson](https://github.com/quocthai07/lesson), I use two analyses of the same classroom videos to investigate this ambiguity. One predicts the activity. The other describes how the student moves.

### [Research pipeline](https://github.com/quocthai07/lesson#research-design)

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/pipeline-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/pipeline-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="The EduAction subset has 350 clips across seven activities. VideoMAE uses 16 frames per clip to predict an activity. A separate branch tracks 11 keypoints with ViTPose and groups motion windows into 24 concepts.">
</picture>

[01 · Prepare EduAction](https://github.com/quocthai07/lesson/blob/main/stage_0_data_preparation/01_prepare_dataset.ipynb) &nbsp; · &nbsp; [02 · Train VideoMAE](https://github.com/quocthai07/lesson/blob/main/stage_1_backbone/01_train_videomae.ipynb) &nbsp; · &nbsp; [03 · Analyze motion](https://github.com/quocthai07/lesson/blob/main/stage2/stage_2a_motion/01_motion_concept_rebuild.ipynb)

I use **VideoMAE** to find clips where the predicted activity differs from the recorded label. To investigate those errors, I can return to the same clips and inspect **ViTPose** tracks of the head, shoulders and wrists.

### Where the classifier made mistakes

On the first fold, VideoMAE correctly classified **59 of 70 test clips (84.3%)**. It mistook one writing clip for phone use and one phone-use clip for writing.

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/matrix-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/matrix-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/matrix-dark.svg">
  <img src="assets/matrix-light.svg" width="100%" alt="Fold 1 test accuracy was 84.3%, or 59 of 70 clips. Correct counts out of 10 were drinking 10, listening 8, phone use 9, sleeping 8, talking 8, computer use 8 and writing 8.">
</picture>

**Next experiment.** Compare wrist trajectories in those two clips with correctly classified examples of both activities. The score above measures VideoMAE alone. Whether motion cues improve it remains an open question.

<details>
<summary><b>How I evaluated the model</b></summary>

I used 350 clips from the [718-clip EduAction dataset](https://github.com/hhhhha-ops/EduAction-A-college-student-action-dataset-for-classroom-attention-estimation), with 50 clips per activity. I prepared five balanced folds. Each fold uses 224 training clips, 56 validation clips and 70 test clips.

The matrix shows the **first fold only**. Each row contains ten test clips from one activity. The diagonal counts correct predictions, and the green cells show errors. Empty cells represent zero clips.

[Inspect the split](https://github.com/quocthai07/lesson/blob/main/stage_0_data_preparation/01_prepare_dataset.ipynb) · [Read the classification report](https://github.com/quocthai07/lesson/blob/main/stage_1_backbone/01_train_videomae.ipynb)

</details>

<details>
<summary><b>What pose tracking can tell us</b></summary>

I normalize movement by shoulder width and examine overlapping 30-frame windows. I fit FINCH clusters on training clips, then apply the same 24 motion concepts to validation and test clips. To check whether the tracker follows the right person, I compare a skeleton overlay on the source video with the same skeleton on a blank background.

Five clips produced no visible keypoints in the recorded run. Those clips need review before I can interpret missing movement as stillness.

[Explore the tracking audit](https://github.com/quocthai07/lesson/blob/main/stage2/stage_2a_motion/01_motion_concept_rebuild.ipynb)

</details>

## Software projects

### [CampusMate](https://github.com/quocthai07/campusmate)

*Android study planner · React Native, Expo, TypeScript, ASP.NET Core and PostgreSQL*

Students can plan a week of classes, track assignments by subject and use a Pomodoro timer to study. Each subject brings together its timetable, tasks, notes and files. The app awards points for focus sessions and tracks progress toward rewards.

#### System architecture and reminder flow

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/campusmate-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/campusmate-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/campusmate-dark.svg">
  <img src="assets/campusmate-light.svg" width="100%" alt="The React Native app connects to one ASP.NET Core API backed by PostgreSQL. Its modules cover identity, subjects, tasks, materials, focus and reminders. For a Friday 16:00 deadline, Android schedules local alerts for Thursday at 16:00 and Friday at 14:00.">
</picture>

**What happens if a student loses connectivity before a deadline?** The app fetches the next 14 days of reminders and schedules them on the phone. With notification permission, Android can deliver those alerts offline. Changes to deadlines take effect on the device after the next successful sync.

<details>
<summary><b>How the API and phone keep reminders in sync</b></summary>

1. The [reminder service](https://github.com/quocthai07/campusmate/blob/main/backend/Api/Modules/Reminders/ReminderService.cs) calculates alerts 30 minutes before classes and 24 hours and 2 hours before assignment deadlines.
2. The [mobile client](https://github.com/quocthai07/campusmate/blob/main/mobile/src/api/reminders.ts) requests the upcoming alerts and checks their IDs and UTC timestamps.
3. The [notification scheduler](https://github.com/quocthai07/campusmate/blob/main/mobile/src/features/reminders/notifications.ts) removes obsolete reminders and schedules future alerts. If the download fails, existing reminders stay in place.

</details>

[Android app](https://github.com/quocthai07/campusmate/tree/main/mobile) · [API modules](https://github.com/quocthai07/campusmate/tree/main/backend/Api/Modules) · [Verification notes](https://github.com/quocthai07/campusmate/blob/main/docs/VERIFICATION.md)

### [HCMUE Warehouse Management](https://github.com/quocthai07/HCMUE-warehouse-management)

*WinNux team project · React, ASP.NET Core, EF Core and PostgreSQL*

University departments request souvenirs for events. Warehouse staff need to know how many items they can still promise while approved orders await pickup.

#### System architecture and order flow

<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/warehouse-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/warehouse-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/warehouse-dark.svg">
  <img src="assets/warehouse-light.svg" width="100%" alt="React sends requests to the ASP.NET Core API, which uses EF Core and PostgreSQL. A department requests seven of ten cups. Manager approval reserves seven. A clerk prepares an issue slip for manager approval. At handover, seven leave the warehouse and three remain available.">
</picture>

**Why does availability stay at three after handover?** Approval sets seven cups aside. When the clerk confirms pickup, the system subtracts seven from both the physical count and the reserved count. The three unreserved cups remain available throughout.

<details>
<summary><b>How the system handles competing requests and repeated submissions</b></summary>

In a [documented concurrency test](https://github.com/quocthai07/HCMUE-warehouse-management#readme), two requests competed for ten cups. The first reserved seven. The second stayed pending when the service checked availability again and found only three left.

| Event | On hand | Reserved | Available |
| --- | ---: | ---: | ---: |
| Receive ten cups | 10 | 0 | 10 |
| Approve a request for seven | 10 | 7 | 3 |
| Hand over the seven cups | 3 | 0 | 3 |

The [stock service](https://github.com/quocthai07/HCMUE-warehouse-management/blob/main/backend/Modules/Inventory/StockService.cs) locks the relevant item records during approval. A repeated handover leaves the balance unchanged. If one line in a multi-item handover fails, the transaction rolls back the entire issue.

</details>

[Backend](https://github.com/quocthai07/HCMUE-warehouse-management/tree/main/backend) · [React interface](https://github.com/quocthai07/HCMUE-warehouse-management/tree/main/frontend) · [Reservation tests](https://github.com/quocthai07/HCMUE-warehouse-management/tree/main/tests/Reservations)
