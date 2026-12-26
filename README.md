[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001788-blue)](https://doi.org/10.82901/nemar.nm001788)

# Hybrid Tibialis Dataset (Mamidanna et al., 2025)

This derivative contains 12 hybrid surface EMG examples of isometric tibialis anterior contractions from the MUniverse benchmark. Each example combines simulated motor-unit spike trains with experimentally measured motor-unit action potentials. The examples represent generated contractions, not individual people.

## Source

Pranav Mamidanna (2025). [Hybrid Tibialis Dataset](https://doi.org/10.7910/DVN/YHTGGA), Harvard Dataverse, version 1.0, DOI 10.7910/DVN/YHTGGA. The dataset is licensed under CC-BY-4.0. The source record credits Robin Rohlen and Dimitrios Halatsis with curation.

The [MUniverse paper](https://doi.org/10.52202/085713-5020) describes the hybrid set in sections 4.1 and 4.2. The authors extracted 1,031 motor-unit action potentials from 256-channel recordings of eight participants in [Avrillon et al.](https://doi.org/10.7554/eLife.97085.3). They sampled from that library and convolved the selected waveforms with generated spike trains. Movement profile, effort and noise varied across simulations.

## Scope and labels

The paper reports 100 hybrid recordings. The earlier conversion retained the first 128 channels of 12 signals. This release covers those same 12 examples. The other 88 examples, additional channels, source archives, individual donor recordings and ground-truth spike trains are outside this release. The original file selection cannot be reconstructed from the retained metadata.

Each `sub-` label identifies one generated example in conversion order. The rows in `participants.tsv` index these examples. They carry no donor assignments or demographic attributes. The label `task-isometric` denotes simulated isometric contraction and `run-01` is the only run per example. Effort and movement profile are unspecified at the example level.

## Signal representation

Use the 12 BDF files under `sub-*/emg/`. Each contains 128 EMG channels in microvolts at 2048 Hz, the rate in the retained headers and the [MUniverse hybrid configuration](https://github.com/dfarinagroup/muniverse/blob/9a6b92d4f5dc9003cb58eb28a234c599b2058741/src/muniverse/configs/hybrid_tibialis.json). The [experimental study](https://doi.org/10.7554/eLife.97085) reports surface EMG acquisition at 2048 Hz with an EMG-Quattrocento system (OT Bioelettronica). The hybrid configuration describes ankle bands for ground and reference. Synthesis has no acquisition device or physical reference of its own. BDF dates and times are fixed placeholders. The 12 signals total 404 seconds (0.1122 hours).

The earlier converter multiplied MNE voltage values by one million before passing them to pybv, which expected volts and applied the conversion to microvolts again. The BDF conversion divides the BrainVision header-scaled microvolt values by one million and quantizes them to 24 bits with a separate range per file. It preserves sample order and sampling frequency.

The 36 annex pointers comprise 12 BDF files, 12 legacy BrainVision signal files (`.eeg`) and 12 BrainVision headers (`.vhdr`). The latter two groups belong to 12 triplets in `sourcedata/` with 12 plain-text marker files (`.vmrk`). Their legacy EEG filenames and amplitude scaling are incorrect. They are copies of the same signals and must not be counted again. The quality report in `derivatives/neuralreport/` uses the BDF files.

## Events

The BDF files contain no annotations and the legacy marker files contain no marker entries. This subset has no event tables or spike-train labels.

## Ethics

The approvals below concern the experimental recordings used to build the waveform library. Avrillon et al. report the following in [Methods, Participants](https://elifesciences.org/articles/97085#s4-1).

> The study was reviewed and approved by Imperial College London (Study 18IC4685) and Comité de Protection des Personnes Ouest III (Study 23.00453.000166) and followed the standards of the declaration of Helsinki. Participants provided their informed written consent before starting the experimental session.

The MUniverse authors state in their NeurIPS checklist, item 15 (institutional review board approvals), that the following applies to the original experiments from which the waveform library was drawn.

> All original experiments (whose datasets we repurpose) were conducted with informed consent, approved by an IRB, and complied with the Declaration of Helsinki.
