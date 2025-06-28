This page documents how we use **DataLad** to version-control, publish, and share large research datasets in the FRESH Lab. It includes background, rationale, challenges, solutions, and step-by-step instructions.

---

# Why DataLad?

**DataLad** builds on top of `git` and `git-annex` to enable:

- Version control of *large* files (like geospatial datasets, simulation outputs, etc.).
- Clear provenance of data transformations.
- Easy sharing with collaborators.
- Consistency with the **FAIR** principles (Findable, Accessible, Interoperable, Reproducible).

We chose DataLad because:

- A plain `git` repository cannot handle large files.
- Raw `git-annex` is very powerful but difficult to use without tooling.
- DataLad manages nested datasets, metadata, and reproducible workflows more easily.

However, DataLad doesn’t itself *host* your data — you must set up storage (e.g., S3 buckets) that:

- Can store terabytes of files.
- Is accessible without requiring users to create accounts.
- Ideally resides in Canada (e.g., Compute Canada Arbutus) to meet FIPPA compliance.
- Doesn’t incur high per-GB fees.

---

# Overall Solution

**Structure:**

- **GitHub repository** (`origin` sibling): stores lightweight dataset metadata and small files.
- **Arbutus S3 bucket** (`arbutus-s3` sibling): stores the large data content.
- **Optional**: Split large files into multi-part ZIP archives to stay under S3 upload limits.

---

# Step-by-Step Instructions

Below is a workflow you can adapt.

---

## 1. Project Setup (Initial Author)

### 1.1 Create and Activate a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install datalad
```

*(Also install `awscli` or `s3cmd` if needed to create S3 buckets.)*

---

### 1.2 Create the DataLad Dataset

```bash
datalad create my-dataset
cd my-dataset
```

---

### 1.3 Add Data Files

```bash
mkdir data
# Copy your files into ./data
```

If you have files larger than 5GB, split them:

```bash
zip -s 4G merged_stands_split.zip merged_stands.gpkg
```

This creates:
- `merged_stands_split.zip`
- `merged_stands_split.z01`

Add everything:

```bash
datalad save -m "Add data files"
```

---

### 1.4 Create a GitHub Repository Sibling

```bash
datalad create-sibling-github \
  --github-organization UBC-FRESH \
  --name origin \
  --private no \
  --publish-depends arbutus-s3 \
  --repo my-dataset
```

---

### 1.5 Create an S3 Bucket and Initialize Remote

Make sure your bucket exists in Arbutus. Then:

```bash
git annex initremote arbutus-s3 \
  type=S3 \
  encryption=none \
  bucket=ubc-fresh-my-dataset \
  public=yes \
  publicurl=https://object-arbutus.cloud.computecanada.ca/ubc-fresh-my-dataset \
  host=object-arbutus.cloud.computecanada.ca \
  protocol=https \
  requeststyle=path \
  autoenable=true
```

Configure multipart threshold:

```bash
git config remote.arbutus-s3.annex-multipartthreshold 50M
```

---

### 1.6 Push Data

First push metadata to GitHub:

```bash
datalad push --to origin
```

Then copy file content to S3:

```bash
git annex copy --to arbutus-s3 --all
```

---

## 2. Project Deployment (External Collaborators)

To clone the dataset:

```bash
datalad clone https://github.com/UBC-FRESH/my-dataset.git
cd my-dataset
```

To retrieve files:

```bash
datalad get . -r
```

If you split files, reassemble them:

```bash
zip -s 0 merged_stands_split.zip --out merged_stands_full.zip
unzip merged_stands_full.zip
```

---

# Notes on Challenges

- **S3 upload limits:** We split files over 5GB.
- **Public access:** We set `public=yes` in `git annex initremote`.
- **Canadian storage:** Arbutus ensures compliance.
- **No accounts required:** Files are directly downloadable.
- **Versioning:** All changes are tracked.

---

# Additional Tips

- Always `datalad save` before pushing.
- Use `datalad status` to see untracked files.
- Use `git annex whereis` to verify content locations.
- For very large datasets, consider `datalad run` to record processing steps.

---

*Maintained by the FRESH Lab.*
```