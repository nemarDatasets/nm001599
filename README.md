[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001599-blue)](https://doi.org/10.82901/nemar.nm001599)

Mind wandering during breath counting

Two adults completed eleven EEG sessions each at the Centre de Recherche Cerveau et Cognition in Toulouse, France. Participants silently counted breaths backward from ten to one and pressed a button when they noticed that their minds had wandered. A questionnaire followed each report. An auditory oddball sequence played in the background.

The dataset contains 22 continuous BioSemi ActiveTwo BDF recordings sampled at 1024 Hz. Each file contains 64 scalp EEG signals, 15 auxiliary signals and one digital status channel. The auxiliary sensor labels reflect the recording hardware. Their presence does not establish which external sensors were attached. The same cap coordinates were supplied for every session. Eye tracking and questionnaire answers are not included.

For each participant, ses-01 to ses-11 contain EEG in the original session order. The sessions table gives the interval in days since the first EEG session. BDF calendar dates and clock times are synthetic. The unchanged signal samples, including the status channel, retain the original timing within each recording. The events tables list each run of a nonzero digital trigger using its first sample, its code, and its pulse width. One recording starts with an undocumented code of 255. Code 60 appears in the original codebook but was not observed in these recordings.

Each ses-anat directory contains one T1-weighted structural MRI. This label groups the scans by modality. The source did not assign them to numbered EEG visits. Both MRIs were defaced with PyDeface 2.1.0 and identifying header metadata were removed.

Please cite the publications in dataset_description.json. Grandchamp, Braboszcz and Delorme (2014), doi:10.3389/fpsyg.2014.00031, describe the task and report ethics committee approval CPP 2010-A00744-35. Grandchamp, Braboszcz, Makeig and Delorme (2012) describe EEG independent component analysis across sessions. The work was supported by a French Ministry of Research thesis fellowship, the FRM Foundation and ANR.
