<h1 align="center">Find Frequency Peak of PSD Data</h1>

<p align="center">
  Finds the dominant peak frequency of each channel's power spectral density within a frequency band, using the MNE-Python peak finder.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.531"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.531-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Finds the dominant peak frequency of each channel's power spectral density within a frequency band, using the MNE-Python peak finder.**

Reads a per-channel power spectral density table (TSV) and, for each channel, searches the band strictly between `fmin` and `fmax` for local maxima with `mne.preprocessing.peak_finder`, keeping the main one as the channel's peak frequency (`NaN` when no usable peak is found). It writes the peak frequency of every channel to a TSV table, together with three figures (the PSD of each channel with its detected peak, the PSD of all channels with the mean peak frequency marked, and a histogram of the peak frequencies); `product.json` shows the per-channel PSD figure and the histogram. Use it, for example, to detect the individual alpha peak. It needs a PSD table whose first column is `channels` and whose other columns are the frequencies in Hz.

| | |
|---|---|
| **Inputs** | `neuro/meeg/psd` |
| **Outputs** | `neuro/meeg/psd` (tag `peak_freq`) · `raw` (tag `peak_freq`) |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.531](https://doi.org/10.25663/brainlife.app.531) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `psd` | `neuro/meeg/psd` | yes | Per-channel power spectral density table (`psd.tsv`): a `channels` column followed by one column per frequency, named by the frequency in Hz. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/psd` (tag `peak_freq`) | Peak frequency per channel (`psd.tsv`, columns `channels` and `peak`). |
| `out_figs` | `raw` (tag `peak_freq`) | Figures: per-channel PSD with the detected peaks (`psd_allchannels.png`), PSD of all channels with the mean peak frequency (`psd_peak_frequency.png`) and histogram of the peak frequencies (`hist_peak_frequency.png`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `fmin` | number | required | Lower edge of the frequency band (Hz); only frequencies strictly above it are searched. |
| `fmax` | number | required | Upper edge of the frequency band (Hz); only frequencies strictly below it are searched. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.531](https://doi.org/10.25663/brainlife.app.531), choose the PSD table (`neuro/meeg/psd`, config key `psd`) from your project, set `fmin` and `fmax` to the band of interest, and press **Execute**. The peak frequency table is saved to your project as `neuro/meeg/psd` (tag `peak_freq`) and the figures as `raw` (tag `peak_freq`).

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/peak-frequency.git
   cd peak-frequency
   ```

2. Create `config.json` with the path to the PSD table and the band:

   ```json
   {
       "psd": "/path/to/psd.tsv",
       "fmin": 8,
       "fmax": 12
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `psd` | string | required | Path to the per-channel PSD table (TSV); set by brainlife.io from the `neuro/meeg/psd` input. |
| `fmin` | number | required | Lower edge of the frequency band (Hz); only frequencies strictly above it are searched. |
| `fmax` | number | required | Upper edge of the frequency band (Hz); only frequencies strictly below it are searched. |

A missing or blank `psd`, `fmin` or `fmax` stops the run with an error message in `product.json`.

## Local Testing

With MNE-Python, pandas, matplotlib and seaborn available in your environment (for instance inside the container image named above), run `main.py` directly.

```bash
# Update config.json with the PSD table and the band, then
python3 main.py
```

## Technical Details

Peaks are searched with `mne.preprocessing.peak_finder(extrema=1)` (maxima) on the frequencies strictly inside the band, so `fmin` and `fmax` themselves are excluded. The peak of a channel is chosen as follows:

- no peak found: the channel gets `NaN` and its name is printed in the log;
- one peak: it is used, unless it is the first frequency of the band, which is treated as a decreasing curve and gives `NaN`;
- several peaks: the highest is used; if it falls on the first or the last frequency of the band, the highest of the other peaks is used instead, and the channel name is printed in the log.

The mean peak frequency across channels (`NaN` channels ignored) is the vertical line in `psd_peak_frequency.png`. The `psd_allchannels.png` figure is a grid of ten panels per row with a low resolution (20 dpi) when there is more than one channel.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Find Frequency Peak of PSD Data. brainlife.io App. [doi:10.25663/brainlife.app.531](https://doi.org/10.25663/brainlife.app.531)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
