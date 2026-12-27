# Task 6: Tiny Defect Model for an Edge Device

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

Torodo Internship · AI & Machine Learning · Task 6 · Level: Capstone · about 32 hours

## The situation

Tantuvi Textiles (fictional) has a cloth-defect model that works well on a big computer in the office. It is no use there. The loom has to stop within a second of a hole appearing, so the model must run on a tiny box beside each loom, with no internet.

You have more than 3,000 labelled cloth patches, the limits of the box and a set of patches from a new camera that will be fitted next month.

Train a strong model, then make it small enough and fast enough without losing the defects that matter. After that, package it so that the mill's electrician can install it.

## What's in the kit

| File | What it is |
| --- | --- |
| `patches_dev.npy` | 3,024 grey cloth patches of 24 x 24 pixels (numpy array, one byte for each pixel) for training and testing. |
| `patches_dev.csv` | The roll, camera and label of each patch, in the same order. 3,024 rows: `index`, `roll_id`, `camera`, `label`. |
| `patches_new_camera.npy` | 560 patches from the new camera that will be fitted next month. **Do not train on these.** |
| `patches_new_camera.csv` | Roll, camera and label for the new-camera patches. 560 rows: `index`, `roll_id`, `camera`, `label`. |
| `box_limits.md` | The limits for size, speed, installed software and accuracy. **Read this first.** |
| `internship_report_guide.md` | How to write the internship report and slides your college will ask for, with a section-by-section outline. |

## Steps

1. Read box_limits.md and look at 100 patches by eye. Write down what makes each defect visible and which two classes you would confuse.
2. Split by roll into training, validation and test sets. With one quick model, compare this with a random split and explain any difference, and why splitting by roll is the fair test.
3. Build a simple baseline (hand-made features with a small classifier, or a template) and record its accuracy, size and speed.
4. Train a stronger teacher model without worrying about size. Use changes to brightness, position and noise that could really happen.
5. Design a small model and train it three ways: alone, with the teacher's help (distillation) and from a trimmed version of the teacher (pruning). Keep a table of every run.
6. Convert the best small model to 8-bit numbers and export it to ONNX or TFLite. Check that the exported model gives the same answers as the original on every test patch, or explain the differences.
7. Choose the alarm thresholds from the costs: a missed hole costs about 40 times more than a false alarm. Set them on the validation set, then use the test set once.
8. Measure size, time for one patch (middle value and slowest 1%) and memory on one processor thread. Describe how you measured.
9. Test on the new camera without training on it. Find the reason for any loss, and fix it in the preparation step or say what data the mill must collect.
10. Package it: a folder that runs offline, one install script, one command that reads a patch and prints the class, and at least eight tests, including a black image and a wrong size.
11. Write the model card, a one-page install guide for the electrician and a decision note: fit it now, fit it on two looms first, or wait.
12. Bring your internship report and slides up to date: add a section on this project (what was asked, what you did, the result, what went wrong and what you learned), refresh the introduction and conclusion, and practise the talk. The guide says how the length grows with each project. Follow internship_report_guide.md.

## Deliverables

- Public GitHub repository with training code, the final model file and a README
- runs_table.csv with every experiment and its accuracy, size and speed
- test_report.md with accuracy for each class on unseen rolls, the cost of shrinking and the new-camera result
- box_package/ with the offline install script, the command-line tool and its tests
- speed_report.md with how you measured
- model_card.md, install_guide.pdf (one page) and decision_note.md (one page)
- internship_report (PDF or .md) and slides, updated with this project, in the same place as the rest of your work

## How to submit

Put everything in one public GitHub repository. Open the link in a private or incognito window to check that it opens without signing in. Paste the link into the Task 6 box on your Torodo dashboard. Do not upload files to Torodo. A person reviews every submission within 24 hours. If something needs fixing, you'll get specific notes and can resubmit.

## Acceptance criteria

Your reviewer will check:

1. The repository opens without a login, the package runs with numpy and one small runtime, and its tests pass.
2. Training, validation and test sets share no roll, and the report compares this with a random split.
3. The final model file is 60 KB or less, and the time for one patch is 2 milliseconds or less with the method described.
4. The report gives recall for each class on unseen rolls, compares it with the limits, and says plainly which limits are met and which are not.
5. The exported 8-bit model has been compared with the original on every test patch.
6. The new-camera patches were never used for training, and the loss there is measured and explained.
7. The decision note follows from the results and names the first thing that could go wrong on the mill floor.
8. The internship report has a section on this project with its result and an honest account of what went wrong, and the slides cover it in a talk of five to eight minutes.

## Self-check before you submit

- How many holes are in your test set, and how sure can you be with that number?
- What does your tool do with an all-black image?
- Which limit did you find hardest, and what did you give up for it?
- What happens when the light in the mill changes?
- Could the electrician install it with only your one-page guide?

## Tools

Free tools only: Python 3, scikit-learn, PyTorch or TensorFlow for training (Google Colab free tier is enough), ONNX Runtime or TFLite for the box. Git and a free GitHub account.

---

Data notice: all data is synthetic and created for Torodo. Tantuvi Textiles, its looms, suppliers, cloth images and every person, number and record in this kit are fictional.
# tiny-defect-detection-edge-device-Copy-repository-name
