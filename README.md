# Hybrid Tibialis Dataset (Mamidanna et al., 2025)

This derivative contains 12 hybrid surface EMG examples of isometric tibialis anterior contractions from the MUniverse benchmark. Each example combines simulated motor-unit spike trains with experimentally measured motor-unit action potentials. The examples represent generated contractions, not individual people.

## Source

Pranav Mamidanna (2025). [Hybrid Tibialis Dataset](https://doi.org/10.7910/DVN/YHTGGA), Harvard Dataverse, version 1.0, DOI 10.7910/DVN/YHTGGA. The dataset is licensed under CC-BY-4.0. The source record credits Robin Rohlen and Dimitrios Halatsis with curation.

The [MUniverse paper](https://doi.org/10.52202/085713-5020) describes the hybrid set in sections 4.1 and 4.2. The authors extracted 1,031 motor-unit action potentials from 256-channel recordings of eight participants in [Avrillon et al.](https://doi.org/10.7554/eLife.97085.3). They sampled from that library and convolved the selected waveforms with generated spike trains. Movement profile, effort and noise varied across simulations.

## Scope and labels

The paper reports 100 hybrid recordings. The earlier conversion stopped after 12 signals and kept the first 128 channels of each. This release covers those same 12 examples. The other 88 examples, additional channels, source archives, individual donor recordings and ground-truth spike trains are outside this release. The original file selection cannot be reconstructed from the retained metadata.

Each `sub-` label identifies one generated example in conversion order. The rows in `participants.tsv` index these examples. They carry no donor assignments or demographic attributes. The label `task-isometric` denotes simulated isometric contraction and `run-01` is the only run per example. Effort and movement profile are unspecified at the example level.

## Signal representation

Use the 12 BDF files under `sub-*/emg/`. Each contains 128 EMG channels in microvolts at 2,048 Hz, the rate in the retained headers and the [MUniverse hybrid configuration](https://github.com/dfarinagroup/muniverse/blob/9a6b92d4f5dc9003cb58eb28a234c599b2058741/src/muniverse/configs/hybrid_tibialis.json). The configuration describes an ankle reference for the experimental waveforms. Synthesis has no acquisition device or physical reference of its own. BDF dates and times are fixed placeholders. The 12 signals total 404 seconds (0.1122 hours).

The earlier converter multiplied MNE voltage values by one million before passing them to pybv, which expected volts and applied the conversion to microvolts again. The BDF conversion divides the BrainVision header-scaled microvolt values by one million and quantizes them to 24 bits with a separate range per file. It preserves sample order and sampling frequency.

The 12 BrainVision triplets in `sourcedata/` preserve the earlier conversion for reproducibility. Their legacy EEG filenames and amplitude scaling are incorrect. They are copies of the same signals and must not be counted again. The quality report in `derivatives/neuralreport/` uses the BDF files.

## Ethics of the experimental source

The MUniverse authors state in their NeurIPS checklist, item 15 (institutional review board approvals), that the following applies to the original experiments from which the waveform library was drawn.

> All original experiments (whose datasets we repurpose) were conducted with informed consent, approved by an IRB, and complied with the Declaration of Helsinki.

## Sampling Rate

All EMG recordings have a sampling frequency of **2048 Hz**.

## Events

This dataset contains no `*_events.tsv` tables because the upstream release provides continuous isometric contraction recordings without discrete event-marker files.
