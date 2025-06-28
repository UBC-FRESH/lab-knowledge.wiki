# 📚 Background and Rationale

Research datasets in the FRESH Lab are often:

- **Large** (gigabytes to terabytes)
- **Evolving** (updated over months or years)
- **Critical to reproducibility** (FAIR principles: *Findable, Accessible, Interoperable, Reusable*)

While Git provides excellent version control, **Git alone is not designed for large data files**:

- **Bare Git repositories** can quickly become impractical for storing data >100 MB.
- **git-annex** is a lower-level solution for managing large file content without bloating the repository—but **its usage can be complex and error-prone** for most researchers without additional tooling.
- **DataLad** builds on Git and git-annex, providing a higher-level workflow to:
  - Track large files separately from code.
  - Organize datasets hierarchically.
  - Support reproducible research pipelines.
  - Share data easily with internal and external collaborators.

We use DataLad to:

- Ensure datasets are versioned, documented, and reproducible.
- Avoid per-GB-per-month cloud storage fees.
- Comply with BC FIPPA guidelines by keeping data in Canadian-hosted infrastructure.
- Share data publicly *without requiring special accounts or authentication*.

This workflow allows the FRESH Lab to **publish datasets to GitHub** for metadata and version tracking, while **storing large file contents in Arbutus Cloud S3 buckets** (Compute Canada).

---

# ⚠️ Challenges and Considerations

When working with DataLad and git-annex:

- **Data file content must be stored somewhere**—GitHub cannot store large files.
- **S3 storage needs to be properly configured**:
  - No bandwidth fees for collaborators downloading data.
  - Storage is in Canada.
  - Permissions allow anonymous read access.
- **Large individual files (>5 GB) exceed default S3 upload limits.**
  - To get around this, we use **split zip archives**, which can later be reassembled by collaborators.

---

# 🛠️ Project Setup and Publication

Below are **step-by-step instructions** to set up a new dataset.

---

## 1️⃣ Create and populate your dataset directory

```bash
# Example: create a directory
mkdir ecotrust-dss-data
cd ecotrust-dss-data

# Optional: create and activate a virtual environment with datalad installed
python3 -m venv .venv
source .venv/bin/activate
pip install datalad