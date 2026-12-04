# Lab 06 notes

Name: Piotr Medenecki

## Class

Command used to execute the script:
    python scene_report.py
Two report rows I checked against the rules:

Observed counts at a limit of 20:
    Counts: {'ELIGIBLE': 5, 'CLOUDY': 1, 'INVALID': 2}
My explanation of one loop, return, or repeated record decision:
    Return results belongs after the loop, because inside of it the code appends a list, meaning the function returns a list, not individual scenes.
Agreed stopping point, if setup or time prevented completion:

## At home

Predicted selected labels and sizes at an individual limit of 250 MB, before running:
    H1 — 250 MB
    H3 — 150 MB
    H1 — 100 MB
Observed saved rows, and any explanation of a mismatch:
    H1 250 
    H3 150
    H1 100
Prediction and observed result at 100 MB:
    H1 100
1. What selected labels and sizes did you predict at 250 MB, and did the saved report agree?
    The saved report agrees with m predictions.
2. What changed at 100 MB? Give one included or excluded record as evidence.
    The function returned only one label and size, H1 100, as it was the only value no greater than 100MB.
3. If you used an LLM, what suggestion did you accept or change, and which exact example checked it? If you did not use one, say so and describe one check you made yourself.
    I used the supplied assess_scene() function instead of repeating its classification logic. I checked that the size limit applies independently to each scene and that repeated H1 labels are preserved.
