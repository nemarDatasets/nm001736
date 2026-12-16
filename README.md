[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001736-blue)](https://doi.org/10.82901/nemar.nm001736)

# A multimodal dataset of human gait at different walking speeds established on injury-free adult participants.

Processed (band-pass filtered, cropped) surface EMG of 8 right-leg muscles from 50 injury-free adults walking at five speeds, 0.77 hours in total (1131 trials), converted to BIDS-EMG. This is a derivative of the source recordings: the source authors filtered and cropped the signals before publication.

## Source
Schreiber, C. & Moissenet, F. A multimodal dataset of human gait at different walking speeds established on injury-free adult participants. Figshare, doi:10.6084/m9.figshare.7734767.v8, https://figshare.com/articles/dataset/7734767/8 (version 8), licence CC-BY-4.0. Described in Schreiber & Moissenet, Scientific Data 6, 111 (2019), doi:10.1038/s41597-019-0124-4.

## Contents
- 50 participants (sub-YYYYNNN = upstream folder names, acquisition year + passage number).
- 1131 walking trials, `task-walking`. `acq-c1`..`acq-c5` are the paper's speed conditions: C1 0-0.4 m/s, C2 0.4-0.8 m/s, C3 0.8-1.2 m/s (these three paced by a metronome), C4 self-selected spontaneous speed, C5 self-selected fast speed ("fast but not running"). `run-NN` is the trial number in the upstream file name.
- Per trial 8 EMG channels at 1500 Hz (Noraxon Desktop DTS, Ambu Neuroline 720 electrodes, 20 mm inter-electrode distance, SENIAM recommendations): tibialis anterior, soleus, gastrocnemius medialis, vastus medialis, rectus femoris, semitendinosus, gluteus maximus, gluteus medius of the right leg.
- Upstream processing (paper): EMG band-pass filtered 30-300 Hz (4th order Butterworth), data cropped a few frames before the first and after the last event. Source values are in volts; they are stored here in uV (multiplied by 1e6) in 24-bit BDF with a per-channel physical range from the data.
- Channel names are the upstream analog labels truncated to the 16 characters allowed by the BDF format; the description column gives the muscle.
- Reconciliation: 1143 upstream trial files = 1131 converted + 2 NaN + 10 duplicate-signal trials.
- Events: foot strike and foot off events with side, taken from the c3d EVENT group (time in seconds from the first sample of the cropped trial).
- Participant age, sex (0 = woman, 1 = man in the files), weight and height come from the SUBJECT group of the c3d files.

## Not converted
The 3D marker trajectories (52 markers, 100 Hz), ground reaction forces and moments (two force plates, 1500 Hz), the 50 static trials (no EMG channels), the PDF documents (stored data details, anthropometric information) and the upstream licence file; the original c3d files are available from the source record. 2 trial files were not converted because their EMG channels contain no valid samples (NaN): 2015027_C1_02.c3d, 2015027_C1_03.c3d. A further 10 trial files were excluded because their EMG signals are identical (to 0.001 uV) to those of another trial of the same participant and condition (five pairs, the genuine trial cannot be identified): 2014004_C1_01.c3d, 2014004_C1_02.c3d, 2014030_C1_02.c3d, 2014030_C1_03.c3d, 2014040_C1_01.c3d, 2014040_C1_02.c3d, 2015020_C1_02.c3d, 2015020_C1_03.c3d, 2015021_C1_03.c3d, 2015021_C1_04.c3d.

## Ethics
From the paper (Schreiber & Moissenet 2019, Methods, Participants): "The study was approved by the institutional medical ethic committee of the Rehazenter and follows the recommendations of the declaration of Helsinki."
