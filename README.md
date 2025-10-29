# Neuro fMRI Codespace (Teaching Repo)

A Codespaces-ready repository with notebooks for preprocessing, inspecting fMRIPrep outputs,
basic image manipulation, parcellation, and functional connectivity using **nilearn**/**nibabel**.

## Quick start (students)

1. Click **Code ▸ Create codespace on main** (on GitHub).
2. After the container builds, open the `notebooks/` folder and start with `01_preprocessing.ipynb`.
3. When prompted, select the kernel **neuro-class**.

> If a dataset is required, your instructor may update `data/fetch_data.sh` or provide small sample files.

## Contents

```
notebooks/
  01_preprocessing.ipynb
  02-exploring_fmriprep.ipynb
  03-basic_image_manipulation.ipynb
  04-integrating_functional_data.ipynb
  05_data-cleaning-with-nilearn.ipynb
  06_applying-a-parcellation.ipynb
  07_functional-connectivity-analysis.ipynb
```

## Development notes

- Dependencies are in `requirements.txt` and installed automatically in Codespaces via `.devcontainer/devcontainer.json`.
- Kernel is registered as **neuro-class**.
- Large data should not be committed. Use `data/fetch_data.sh` as a hook to download resources at container setup.
- If you need private downloads, add a **Codespaces secret** (e.g., `DATA_TOKEN`) at the repo/org level and read it in `fetch_data.sh`.

## Optional: Git LFS

If you plan to include medium/large sample files, consider Git LFS and add to `.gitattributes`:
```
data/* filter=lfs diff=lfs merge=lfs -text
```
