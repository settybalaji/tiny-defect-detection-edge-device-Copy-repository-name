# Start here: Task 6, Tiny Defect Model for an Edge Device

This is all you need for your certificate. `README.md` describes the full project. It is optional, for those who want to do more.

## Steps

1. **Look at the patches.** Load patches_dev.npy and patches_dev.csv in Google Colab. Show five pictures of each class.
2. **Split it fairly.** Put whole rolls of cloth (roll_id) into training or test, never the same roll in both. Write in two sentences why.
3. **Train a small network.** Use Keras with one or two Conv2D layers and one Dense layer. Train 5 to 10 rounds. Show the accuracy on the test rolls.
4. **See the mistakes.** Show the confusion matrix and six pictures that the model got wrong.
5. **Make it smaller.** Convert the model to TensorFlow Lite with 8-bit numbers. Compare the file size before and after.
6. **Is it still good?.** Run the small version on the test rolls. How much accuracy did you lose? Is it small enough for the limits in box_limits.md?
7. **Try the new camera.** Test on patches_new_camera.npy without training on it. What happens, and why?
8. **Write a model card.** On half a page: what the model does, how good it is, its size, and when it should not be used.

## What you submit

- A link to your Colab notebook, with the results visible
- Your model card, in the same place

Write this title at the top of your work: **Task 6: Tiny Defect Model for an Edge Device**

Paste one link that opens without signing in into Task 6 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- No roll is in both training and test.
- Size and accuracy are shown before and after making it smaller.
- The result with the new camera is explained.
