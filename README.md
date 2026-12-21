# Data and analysis files for personality-based individual differences in emergency reading
This repository contains the datasets, experimental materials, experiment programs, and analysis files for the manuscript:
"Personality-based individual differences interact with reading efficiency in emergency situations: Evidence from eye tracking."
# 1 Study Overview
The study involved 110 native Chinese speakers (55 per group) and examined how personality-based individual differences interact with reading efficiency in emergency situations. Participants were randomly assigned to a high-emergency or a low-emergency condition and completed a simulated fire-rescue reading task while their eye movements were recorded with an EyeLink 1000 Plus eye tracker (1000 Hz).
The study examined:
- Differences between emergency conditions in reading behavior (accuracy, reaction time) and eye-tracking measures (reading speed, number of fixations, pupil diameter, average fixation duration, forward saccades, regression count).
- The mediating role of pupil diameter in the effect of emergency situation on the number of fixations.
- Whether the similarity of a participant's personality pattern to that of less-achieving readers predicts reading comprehension performance.
On Day 1, participants completed a battery of general cognitive tasks (2-back, digit span backward, Simon, go/no-go, Stroop, reading fluency) and individual-difference questionnaires (Big Five personality, emotion regulation, self-control). On Day 2, participants completed the personality test and the fire-rescue reading task under either the high-emergency or the low-emergency condition.
# 2 Repository Files
- 3 PreprocessedData/data.xlsx
Preprocessed dataset used for the main analyses: behavioral, eye-tracking, and personality variables after data cleaning (missing data removed; fixations outside 80–1200 ms excluded; values more than 3 SD from the mean removed).
- 4 Analysis/exp_bal_SEL.xlsx
High-emergency group dataset for the personality-pattern similarity analysis. Sheet 1 contains reading-performance scores and personality variables; Sheet 2 contains the five personality dimensions used to compute Euclidean distance and Spearman similarity.
- 4 Analysis/con_bal_SEL.xlsx
Low-emergency group dataset for the personality-pattern similarity analysis, in the same format as exp_bal_SEL.xlsx.
- 4 Analysis/Spearman.m
MATLAB (R2016a) script for the personality-pattern similarity analysis. For each dataset, it computes the Euclidean distance and Spearman similarity between each participant and the reference (less-achieving reader) profile, then correlates these with reading performance.
- 4 Analysis/mediation.spv
IBM SPSS Statistics 26 output for the mediation analysis using PROCESS 4.1 (Model 4, 5000 bootstrap samples), testing pupil diameter as a mediator of the effect of emergency situation on fixation count.
- 2 RawData/eyemovement_data.7z
Compressed archive of the raw eye-tracking data.
- 2 RawData/Chinese Big Five Personality Inventory Brief Version.xlsx
Raw item-level responses to the Chinese Big Five Personality Inventory Brief Version (CBF-PI-B).
- 2 RawData/emotional regulation questionnaire.xlsx
Raw item-level responses to the Emotion Regulation Questionnaire (ERQ).
- 2 RawData/self-control scale.xlsx
Raw item-level responses to the Self-Control Scale (SCS).
- 2 RawData/reading fluency task.xlsx
Raw scores from the reading fluency task.
- 2 RawData/GonoGo.7z, N-back.7z, Simon Task.7z, Stroop.7z, digit span backward task.7z
Raw data for the Day-1 general cognitive tasks.
- 1 Materials and Methods/1 Materials/high_emergency.pptx
Reading materials and questions for the high-emergency condition (colored fire-background images).
- 1 Materials and Methods/1 Materials/low_emergency.pptx
Reading materials and questions for the low-emergency condition (grayscale fire-background images).
- 1 Materials and Methods/2 ExperimentPrograms/Experimenter Instructions.docx
Experimenter manual (Chinese and English versions), including instructions to participants and the experimental procedure.
- 1 Materials and Methods/2 ExperimentPrograms/Chinese Big Five Personality Inventory Brief Version.docx
Questionnaire instrument (Chinese Big Five Personality Inventory, Brief Version).
- 1 Materials and Methods/2 ExperimentPrograms/Chinese version of the State-Trait Anxiety Inventory.docx
Questionnaire instrument (Chinese version of the State-Trait Anxiety Inventory), used for participant screening.
- 1 Materials and Methods/2 ExperimentPrograms/emotional regulation questionnaire.docx
Questionnaire instrument (Emotion Regulation Questionnaire).
- 1 Materials and Methods/2 ExperimentPrograms/self-control scale.docx
Questionnaire instrument (Self-Control Scale).
- 1 Materials and Methods/2 ExperimentPrograms/reading fluency task.docx
Materials and instructions for the reading fluency task.
- 1 Materials and Methods/2 ExperimentPrograms/informed consent.pdf
Informed consent form.
- 1 Materials and Methods/2 ExperimentPrograms/high_emergency task/
Experiment program for the high-emergency reading task.
- 1 Materials and Methods/2 ExperimentPrograms/low_emergency task/
Experiment program for the low-emergency reading task.
- 1 Materials and Methods/2 ExperimentPrograms/GonoGo/, N-back/, Simon Task/, Stroop/, digit span backward task/
Experiment programs for the Day-1 cognitive tasks.
# 3 Data and Analysis
The dataset includes demographic information, questionnaire responses, behavioral measures, eye-tracking measures, and standardized (Z-score) variables. Eye-tracking data were cleaned following the criteria reported in the manuscript: missing data were removed; fixations with duration shorter than 80 ms or longer than 1200 ms were excluded; and data points more than three standard deviations from the mean on average fixation duration, reading speed, number of fixations, pupil diameter, forward saccade, and regression count were removed.
The main analyses were conducted in IBM SPSS Statistics 26. Two-sample t-tests compared behavioral performance and eye-tracking measures between the high-emergency and low-emergency groups. A two-factor repeated-measures ANOVA examined the effect of emergency condition on pressure levels before and after the task. Mediation analysis was conducted with PROCESS 4.1 (Model 4) in SPSS, using 5000 bootstrap samples, with pupil diameter as the mediator between emergency situation and fixation count.
The personality-pattern similarity analysis was conducted in MATLAB R2016a using Spearman.m. For each group, the personality profile of the less-achieving readers (the lowest 10% in reading comprehension, 5 participants per group) was computed as a reference. For each remaining participant, the Euclidean distance and Spearman similarity to this reference profile were calculated across the five personality dimensions, and were then correlated with reading comprehension performance. The reading comprehension score was a synthesized index computed as RT × (1 + 2 × error) and standardized to Z scores.
To reproduce the analyses, place the files in 4 Analysis/ in the same directory (or adjust the path in Spearman.m) and run Spearman.m in MATLAB. The SPSS output for the mediation analysis is provided in mediation.spv; the SPSS syntax for the t-tests and ANOVA can be reconstructed from the variable definitions in data.xlsx.
# 4 Data Availability
The study dataset, experimental materials, experiment programs, and the analysis files supporting the results reported in the manuscript are provided in this repository.
