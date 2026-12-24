# OCR_Dockling_v2
**Dockling Streamlit** is a local Streamlit application for converting documents into page images and processing those images with **IBM Granite Docling V2**. It is designed for batch-oriented document extraction: prepare page images, select the folders to process, and export the results as Markdown together with extracted figures and layout overlays.

> **Important — GPU requirement:** the current implementation loads the model using `device_map="cuda"` and `torch.bfloat16`. It therefore requires a compatible **NVIDIA GPU and CUDA-enabled PyTorch installation**. Windows and Linux are the intended runtime platforms. macOS is documented below, but **the current code is not macOS-compatible** because it does not yet include an Apple Silicon/MPS or CPU device fallback.


export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

---

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [System requirements](#system-requirements)
- [Supported input formats](#supported-input-formats)
- [Installation](#installation)
  - [Windows](#windows)
  - [Linux--ubuntu-debian-based-distributions](#linux--ubuntu--debian-based-distributions)
  - [macOS](#macos)
- [Configure and verify the environment](#configure-and-verify-the-environment)
- [Run the application](#run-the-application)
- [User guide](#user-guide)
  - [1. Convert documents into page images](#1-convert-documents-into-page-images)
  - [2. Capture or upload images](#2-capture-or-upload-images)
  - [3. Parse an images folder](#3-parse-an-images-folder)
  - [4. Import a parsing table](#4-import-a-parsing-table)
  - [5. Review the results](#5-review-the-results)
- [Output structure](#output-structure)
- [Model information](#model-information)
- [Troubleshooting](#troubleshooting)
- [Limitations and notes](#limitations-and-notes)
- [Development](#development)
- [License](#license)

---

## Features

- Convert supported documents into page images.
- Convert multiple uploaded documents in one operation.
- Recursively process a folder of documents while preserving its subfolder structure.
- Capture images using a camera, or upload image files directly.
- Parse folders of page images using IBM Granite Docling V2.
- Save extracted content as Markdown.
- Save extracted figure crops and page-layout overlays.
- Add optional DOI and URL metadata to a document.
- Import and export the parsing worklist as CSV or JSON.
- Display parsing progress, logs, and a live Markdown preview.
- Save Markdown incrementally as pages are processed, helping preserve completed work if a later page fails.

## How it works

The application has two main stages:

```text
                    STAGE 1 — DOCUMENT PREPARATION
 ┌─────────────────────────────────────────────────────────────┐
 │ PDF / EPUB / Office / text / images / camera / input folder  │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
                 Document conversion and rendering
                    (PyMuPDF / LibreOffice)
                                │
                                ▼
                     Page images (PNG/JPG...)
                                │
                                ▼
                       extracted_pages/


                     STAGE 2 — DOCUMENT PARSING
 ┌─────────────────────────────────────────────────────────────┐
 │                    Selected image folders                   │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
                   IBM Granite Docling V2
                                │
                                ▼
                    Docling document structure
                                │
                 ┌──────────────┼──────────────┐
                 ▼              ▼              ▼
              Markdown      Figure crops   Layout overlays
                 │              │              │
                 └──────────────┴──────────────┘
                                │
                                ▼
                       parsed_documents/
```

The application separates document preparation from parsing. This means you can prepare page images first, inspect or organize them, and parse selected folders later.

## Project structure

The expected project layout is:

```text
OCR_Dockling_v2/
├── dockling.py
├── requirements.txt
├── README.md
├── .gitignore
├── extracted_pages/
└── parsed_documents/
```

The two output directories are created or used by the application:

- `extracted_pages/` — converted page images and image inputs prepared for parsing.
- `parsed_documents/` — Markdown files, extracted figure images, and layout overlays.

You can choose different output paths in the application sidebar. Keep generated output directories separate from the source-code files.

## System requirements

### Hardware

| Component | Requirement / recommendation |
|---|---|
| GPU | NVIDIA GPU with CUDA support — required by the current code |
| GPU memory | Depends on the model, image resolution, and workload. A GPU with more available VRAM is preferable. |
| GPU data type | The current model-loading code requests `bfloat16`; hardware and driver support must be compatible. |
| RAM | 16 GB or more is a practical starting point for document batches; larger documents may require more. |
| Storage | Allow space for the model cache, rendered page images, Markdown, figure crops, and overlays. |
| Internet | Required the first time the model is downloaded from Hugging Face, unless it is already cached locally. |

These are practical guidelines, not guaranteed minimum specifications. Actual memory use depends on the documents and the environment.

### Software

- Python version compatible with the packages pinned in your `requirements.txt`.
- pip.
- Git (optional, for cloning the repository).
- NVIDIA GPU driver and a compatible CUDA-enabled PyTorch build.
- LibreOffice for formats that are converted through LibreOffice.
- A modern browser.

### Operating-system support

| Operating system | Current status | Notes |
|---|---|---|
| Ubuntu / Linux | Supported, with NVIDIA CUDA | Install the NVIDIA driver, CUDA-enabled PyTorch, and LibreOffice. |
| Windows 10/11 | Supported, with NVIDIA CUDA | Install the NVIDIA driver, CUDA-enabled PyTorch, and LibreOffice. |
| macOS | Not supported by the current model-loading code | The application currently forces CUDA. macOS does not provide NVIDIA CUDA in the normal Apple Silicon/modern Mac setup. The code must be adapted to support MPS or CPU before it can run there. |

**Do not interpret the macOS installation notes as confirmation that the current application will run on macOS.** They cover the general Python and LibreOffice setup only.

---

## Supported input formats

The application supports the following formats.

### Formats handled directly by PyMuPDF

- `.pdf`
- `.epub`
- `.fb2`
- `.xps`
- `.oxps`
- `.cbz`

### Image formats

- `.png`
- `.jpg`
- `.jpeg`
- `.webp`
- `.bmp`
- `.tif`
- `.tiff`

Multi-frame TIFF files are handled as multiple images/pages.

### Formats converted through LibreOffice

The following formats are converted to PDF by LibreOffice and then rendered as page images:

- Word: `.docx`, `.doc`
- PowerPoint: `.pptx`, `.ppt`
- Excel: `.xlsx`, `.xls`
- OpenDocument: `.odt`, `.odp`, `.ods`
- Other: `.rtf`, `.txt`, `.md`, `.csv`, `.html`, `.htm`

LibreOffice must be installed and its executable (`soffice` or `libreoffice`) must be available on the system `PATH`.

### Rendering resolution

The current conversion code renders document pages at **300 DPI**. High-resolution rendering can improve the legibility of small text, but it also increases image size, processing time, storage requirements, and GPU memory pressure during parsing.

---

# Installation

The instructions below assume that you have the project files in a directory named `OCR_Dockling_v2`.

## 1. Get the project

If you use Git:

```bash
git clone <REPOSITORY_URL>
cd OCR_Dockling_v2
```

If you received the project as an archive, extract it and open a terminal in the `OCR_Dockling_v2` directory.

Confirm that the expected files are present:

```text
dockling.py
requirements.txt
README.md
```

## Windows

### 1. Install Python

Install a Python version compatible with the packages in `requirements.txt`. During installation, enable the option to add Python to `PATH`.

Verify the installation in PowerShell:

```powershell
py --version
py -m pip --version
```

### 2. Install the NVIDIA driver

Install an appropriate NVIDIA driver for your GPU from NVIDIA's official driver download page. Restart Windows if the installer requests it.

Check that Windows can see the GPU:

```powershell
nvidia-smi
```

If `nvidia-smi` is not recognized or cannot communicate with the driver, resolve the driver installation before continuing.

### 3. Install LibreOffice

Install LibreOffice for Windows. The application needs LibreOffice for Office, OpenDocument, and other formats listed in [Supported input formats](#supported-input-formats).

If Streamlit cannot find LibreOffice, add the directory containing `soffice.exe` to the Windows `PATH`, then close and reopen the terminal.

Verify:

```powershell
where.exe soffice
```

The command should return the path to `soffice.exe`.

### 4. Create a virtual environment

From the project directory:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation because of the execution policy, you can activate the environment for the current terminal session with:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 5. Install Python dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**CUDA/PyTorch note:** verify that the `torch` version installed by `requirements.txt` is a CUDA-enabled build compatible with your NVIDIA driver. If the requirements file installs a CPU-only PyTorch build, the application will not be able to load the model on CUDA. Follow the official PyTorch installation selector to choose the correct command for your system, and avoid installing conflicting PyTorch builds into the same environment.

## Linux — Ubuntu / Debian-based distributions

### 1. Update the package index

```bash
sudo apt update
```

### 2. Install Python tools and LibreOffice

```bash
sudo apt install -y python3 python3-venv python3-pip libreoffice
```

If your distribution provides a separate package for additional LibreOffice components required by your documents, install it as appropriate.

Verify LibreOffice:

```bash
which soffice
soffice --version
```

### 3. Install and verify the NVIDIA driver

Install a suitable NVIDIA driver for your GPU using the recommended method for your Linux distribution. Reboot if required.

Verify:

```bash
nvidia-smi
```

The command should show the NVIDIA GPU and driver information. If it fails, fix the driver before attempting model inference.

### 4. Create a virtual environment

From the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 5. Install Python dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**CUDA/PyTorch note:** confirm that the installed PyTorch build supports CUDA and is compatible with your NVIDIA driver. If `requirements.txt` installs a CPU-only build, install the appropriate CUDA-enabled PyTorch build using the official PyTorch installation selector. Check the result using the verification commands below.

## macOS

The following steps install the general Python and document-conversion tools. **They do not make the current application compatible with macOS.** The current code forces CUDA and has no Apple MPS or CPU fallback.

### 1. Install prerequisites

Using Homebrew:

```bash
brew install python
brew install --cask libreoffice
```

Verify:

```bash
python3 --version
which soffice
soffice --version
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The application is still expected to fail when it attempts to load the model with `device_map="cuda"`. To support Apple Silicon, the model-loading and inference code must be changed to select an available backend (for example, MPS where supported), and the model's dtype and device placement must be handled accordingly. This is a code change, not an installation setting.

---

# Configure and verify the environment

Run these checks with the project virtual environment activated.

## 1. Check Python and packages

```bash
python --version
python -m pip list
```

If a dependency is missing, install it using the project's requirements file:

```bash
pip install -r requirements.txt
```

## 2. Check PyTorch and CUDA

Run:

```bash
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA available:', torch.cuda.is_available()); print('CUDA version:', torch.version.cuda); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA GPU detected')"
```

For the current application, `CUDA available` must be `True`.

If it is `False`, the model-loading step will not work as written. Check the NVIDIA driver, PyTorch build, and CUDA compatibility.

## 3. Check LibreOffice

Linux:

```bash
which soffice
soffice --version
```

Windows PowerShell:

```powershell
where.exe soffice
soffice --version
```

macOS:

```bash
which soffice
soffice --version
```

LibreOffice is needed only for input formats that use the LibreOffice conversion path. Directly supported PDF and image inputs do not require that conversion step.

## 4. Check the output directories

The default output directories are:

```text
extracted_pages/
parsed_documents/
```

Create them manually if you want to ensure they exist before the first run:

```bash
mkdir -p extracted_pages parsed_documents
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force extracted_pages, parsed_documents
```

---

# Run the application

Make sure that:

1. You are in the `OCR_Dockling_v2` project directory.
2. The virtual environment is activated.
3. PyTorch can detect the NVIDIA CUDA GPU.
4. LibreOffice is installed if you intend to convert Office or text formats.

Start Streamlit:

```bash
streamlit run dockling.py
```

If the `streamlit` command is not found, use:

```bash
python -m streamlit run dockling.py
```

Streamlit will print a local URL in the terminal, usually:

```text
http://localhost:8501
```

Open that address in your browser.

To stop the application, return to the terminal and press `Ctrl+C`.

---

# User guide

The application provides two main tabs:

1. **Transform documents into images or upload images**
2. **Parse images folder**

The first tab prepares image files. The second tab sends selected image folders to the model for parsing.

## 1. Convert documents into page images

Open the **Transform documents into images or upload images** tab.

### Convert uploaded documents

1. Select the file-upload option.
2. Choose one or more supported documents.
3. Set or confirm the output directory in the sidebar.
4. Start the conversion.
5. Wait for the conversion to finish.
6. Inspect the generated page images in `extracted_pages/` or in the output path you selected.

Each document is rendered as a sequence of page images. The application uses the source document name to organize the generated output.

### Convert a folder of documents

Use the folder-processing option when you have a large collection of documents.

1. Select the source folder.
2. Set the destination directory.
3. Start the batch conversion.
4. Wait for the application to process the files.
5. Review the resulting folder structure.

The folder conversion is recursive. It preserves the relative subfolder structure of the source directory. Unsupported file types and hidden or temporary files (for example, names beginning with `.` or Office temporary files beginning with `~$`) are skipped. If an output name already exists, the application adds a suffix such as `_(2)` to avoid overwriting it.

### Conversion notes

- PDF and the other formats handled by PyMuPDF are rendered directly.
- Office and text formats use LibreOffice to create a PDF, which is then rendered into page images.
- Images are copied or processed as image inputs; multi-page TIFF files can produce multiple pages.
- The default rendering resolution in the current code is 300 DPI.

## 2. Capture or upload images

The first tab also supports image input.

### Upload image files

1. Select the image-upload control.
2. Choose one or more supported image files.
3. Confirm the destination or session.
4. Continue with the next step in the interface.

### Capture images using a camera

1. Open the camera input in the first tab.
2. Allow the browser to access the camera if prompted.
3. Capture the required pages or images.
4. Review the captured images.
5. Save or submit the image session using the interface.

Camera access depends on browser permissions. In general, browsers require a secure context for camera access; `localhost` is normally treated as a secure context.

## 3. Parse an images folder

After preparing the page images, open **Parse images folder**.

The application scans the configured input directory and presents folders that can be parsed. The table includes information such as:

- Input folder.
- Number of pages/images detected.
- Corresponding output folder.
- Whether the folder appears to have already been parsed.
- A `parse_now` selection.
- Optional DOI.
- Optional URL.

### Parse a document

1. Open the **Parse images folder** tab.
2. Locate the folder corresponding to the document you want to process.
3. Review the page count and output location.
4. Select `parse_now` for the folder.
5. Optionally enter the document DOI and URL.
6. Click the parsing action in the interface.
7. Allow the model to process the pages.
8. Monitor the progress indicator, logs, and Markdown preview.

The application loads the model when requested through the model-loading control. The first model load can take longer because the model files may need to be downloaded from Hugging Face.

### Processing behavior

- Pages are processed sequentially.
- The application uses deterministic generation (`do_sample=False`).
- The generation limit is configured as `max_new_tokens=8192`.
- Markdown is saved incrementally as pages are processed.
- Page-level exceptions are handled so that a problem with one page does not necessarily terminate the entire batch.
- CUDA out-of-memory errors are handled separately and may require reducing the workload or using a GPU with more available memory.

For best results, use clear, correctly oriented, high-resolution page images. Very large images and large batches can increase processing time and VRAM use.

## 4. Import a parsing table

The parsing tab supports importing a previously saved CSV or JSON worklist.

The imported table must contain these columns:

| Column | Purpose |
|---|---|
| `input_folder` | Path to the folder containing the page images. |
| `parse_now` | Indicates whether the folder should be parsed. |
| `DOI` | Optional document DOI metadata. |
| `URL` | Optional source URL metadata. |

Example CSV:

```csv
input_folder,parse_now,DOI,URL
extracted_pages/paper_001,True,10.1234/example,https://example.org/paper
extracted_pages/paper_002,False,,
```

Use paths that are valid on the computer running the application. A worklist moved between Windows, Linux, and macOS may need its paths adjusted because the operating systems use different path conventions.

## 5. Review the results

After parsing, open the corresponding output folder under `parsed_documents/`.

You should find:

- A Markdown document containing the extracted content.
- An `images/` directory containing extracted figure crops.
- An `overlays/` directory containing page-layout visualizations.

The application also provides a live preview of the Markdown output while parsing.

---

# Output structure

The default directories are configurable in the sidebar.

A typical result has this general structure:

```text
OCR_Dockling_v2/
├── dockling.py
├── requirements.txt
├── README.md
├── .gitignore
├── extracted_pages/
│   └── document_name/
│       ├── page_1.png
│       ├── page_2.png
│       └── ...
└── parsed_documents/
    └── document_name/
        └── document_name/
            ├── document_name.md
            ├── images/
            │   ├── page_1__figure_1.png
            │   ├── page_2__figure_1.png
            │   └── ...
            └── overlays/
                ├── page_1.png
                ├── page_2.png
                └── ...
```

The exact folder nesting depends on the relative input-folder path and the document folder name. The names shown above are illustrative.

### Markdown

The `.md` file contains the extracted document content in Markdown form.

### Figure crops

The `images/` directory contains extracted figures. The current naming convention is similar to:

```text
page_1__figure_1.png
```

### Layout overlays

The `overlays/` directory contains visualizations of the detected document layout. These overlays help inspect the regions and elements identified during parsing.

### Metadata

The parsing interface allows optional DOI and URL values. These are associated with the document parsing metadata handled by the application.

---

# Model information

The application uses:

**Model:** `ibm-granite/granite-docling-v2-2b`

The model and processor are loaded through Hugging Face Transformers:

- `AutoProcessor`
- `AutoModelForImageTextToText`

The current implementation requests:

- `device_map="cuda"`
- `dtype=torch.bfloat16`

This means the model is loaded onto a CUDA device and uses bfloat16 precision. A compatible NVIDIA GPU is therefore required by the current implementation.

### First model load

On the first load, Hugging Face may download the model files. This requires an internet connection and sufficient disk space for the model cache.

Subsequent runs can reuse the local cache, provided the cached model files remain available.

### Model memory

GPU memory consumption depends on:

- Model weights and runtime allocations.
- Input image dimensions.
- Number of pages being processed.
- Generation settings.
- Other processes using the GPU.

Close other GPU-intensive applications before processing large batches if VRAM is limited.

---

# Troubleshooting

## `CUDA available: False`

**Symptoms**

- PyTorch reports that CUDA is unavailable.
- The application fails when loading the model.
- The model cannot be placed on `cuda`.

**Checks**

```bash
nvidia-smi
python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available())"
```

**Possible causes**

- NVIDIA driver is missing or not working.
- A CPU-only PyTorch package was installed.
- The installed PyTorch CUDA build is incompatible with the environment.
- The application is running in a Python environment different from the one where PyTorch was installed.

**Resolution**

1. Verify that `nvidia-smi` works.
2. Activate the project's virtual environment.
3. Verify which Python is being used:

   ```bash
   python -c "import sys; print(sys.executable)"
   ```

4. Install a CUDA-enabled PyTorch build compatible with your driver, following the official PyTorch installation selector.
5. Repeat the CUDA verification command.

## `RuntimeError: No CUDA GPUs are available`

The application is trying to use CUDA, but PyTorch cannot access an NVIDIA GPU.

Check the NVIDIA driver and CUDA-enabled PyTorch installation. On Linux, also check that the process has permission to access the GPU and that it is not running inside an environment without GPU passthrough.

## `torch.OutOfMemoryError` or CUDA out-of-memory

**Cause**

The GPU does not have enough free VRAM for the current model and input workload.

**Try the following**

1. Close other applications using the GPU.
2. Process fewer documents at a time.
3. Reduce the input image resolution before parsing, if acceptable for your OCR quality requirements.
4. Avoid processing unnecessarily large page images.
5. Restart the application to release allocations left by previous runs.
6. Use a GPU with more VRAM if the workload consistently exceeds available memory.

The current application uses a fixed generation limit and does not expose a complete set of memory-optimization controls in the interface.

## `bfloat16` is not supported or causes a dtype error

The current model-loading code requests `torch.bfloat16`. Not all GPUs support bfloat16 equally.

Check your GPU's capabilities and PyTorch/CUDA environment. Supporting a different dtype, such as `float16`, may require a deliberate code change to the model-loading and inference paths. Do not change only the model dtype without checking that input tensors and model execution use compatible types.

## `No module named ...`

The active Python environment does not contain one of the required packages.

Activate the project virtual environment and reinstall the requirements:

```bash
# Linux / macOS
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Confirm that Streamlit is being launched from the same environment:

```bash
python -m streamlit run dockling.py
```

## `LibreOffice not found`, `soffice not found`, or conversion fails

**Cause**

LibreOffice is not installed, or its executable is not available on `PATH`.

**Resolution**

- Install LibreOffice.
- Confirm that `soffice --version` works in the same terminal used to start Streamlit.
- On Windows, add the directory containing `soffice.exe` to `PATH`.
- Close and reopen the terminal after changing `PATH`.

PDF and image inputs that use the direct PyMuPDF/image path may still work without LibreOffice.

## The application starts, but the browser cannot connect

Check that Streamlit is still running in the terminal and that the terminal has not reported an exception.

Start it explicitly with:

```bash
python -m streamlit run dockling.py
```

Use the local URL printed by Streamlit. If port `8501` is already occupied, Streamlit may select another port or report that the port is unavailable.

## The model download fails

Possible causes include:

- No internet connection.
- Hugging Face is temporarily unavailable.
- A proxy or firewall blocks the download.
- Insufficient disk space for the model cache.

Check the connection and available disk space, then retry. If your environment uses a proxy, configure it for the shell session before starting the application.

## Camera access does not work

- Allow camera permission in the browser.
- Use `localhost` for local access.
- Check that another application is not exclusively using the camera.
- If accessing Streamlit from another device over the network, configure a secure HTTPS setup; browser camera access may be blocked on an insecure remote origin.

## Office document conversion produces an unexpected result

LibreOffice performs the initial conversion to PDF. Complex layouts, embedded objects, fonts, charts, or unsupported document features may render differently from Microsoft Office.

Try opening and exporting the source file to PDF with LibreOffice manually. If the PDF output is already incorrect, the issue is in the conversion stage rather than the Docling parsing stage.

## A folder is shown as already parsed

The application identifies a folder as already parsed when its output directory contains at least one Markdown file and an `images/` subdirectory.

If you need to run the folder again, inspect the existing output first and manage the old result carefully. Avoid deleting output directories unless you are certain that you no longer need their contents.

## A page fails during parsing

Inspect the Streamlit logs and the source page image.

Potential causes include:

- Corrupted or unreadable image.
- Unsupported or unusual image encoding.
- Extremely large image dimensions.
- GPU memory exhaustion.
- Model inference failure on a particular page.

Because Markdown is saved incrementally, check the existing Markdown file before rerunning the document.

## macOS: CUDA error

This is an expected limitation of the current code, not a missing macOS driver.

The application explicitly requests a CUDA device. Installing Python packages or LibreOffice on macOS does not provide CUDA support. The model-loading and inference code must be adapted for Apple MPS or CPU execution before macOS can be supported.

---

# Limitations and notes

- **Current GPU backend:** NVIDIA CUDA only. There is no active CPU or Apple MPS fallback.
- **Precision:** the current model-loading code requests bfloat16; hardware support is required.
- **LibreOffice:** required for Office, OpenDocument, and the listed text/markup formats that use the conversion pipeline.
- **Rendering:** page rendering defaults to 300 DPI; large images can consume substantial disk space and GPU memory.
- **Model download:** the model must be available in the local Hugging Face cache or downloadable when first loaded.
- **OCR/parsing quality:** results depend on source quality, layout complexity, language, scan resolution, and model behavior. Always review extracted content for critical use.
- **Cross-platform worklists:** CSV/JSON paths may need adjustment when moved between operating systems.
- **Output management:** parsing may create many images and overlays. Back up important output before deleting or regenerating it.

## Privacy and data handling

The application runs locally, but the model may be downloaded from Hugging Face the first time it is loaded. Document images are processed by the local model in the running Python environment. If you use this project with confidential documents, review your organization's policies and your environment's network configuration before processing them.

---

# Development

## Start the application from the source directory

```bash
# Activate the virtual environment first
python -m streamlit run dockling.py
```

## Update dependencies

After intentionally changing the Python environment, update `requirements.txt` using the project's chosen dependency-management process. Test the application in a clean virtual environment before committing dependency changes.

## Suggested `.gitignore`

If you have not already configured `.gitignore`, consider excluding virtual environments, Python caches, Streamlit secrets, and generated document outputs:

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd

# Virtual environments
.venv/
venv/
env/

# Environment and secrets
.env
.streamlit/secrets.toml

# Editor / OS files
.vscode/
.idea/
.DS_Store
Thumbs.db

# Generated outputs
extracted_pages/*
parsed_documents/*

# Keep the output directories in Git
!extracted_pages/.gitkeep
!parsed_documents/.gitkeep
```

If the output directories contain files that you intentionally want to version, adjust these rules accordingly. Do not commit confidential source documents, extracted pages, or parsed content unintentionally.

---

# License

No license information was present in the supplied project files. Add a license before publishing or distributing the project, and update this section with the selected license and any third-party model or library notices that apply.
