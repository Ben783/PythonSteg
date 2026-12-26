# PythonSteg

PythonSteg is a Python desktop application for experimenting with digital steganography. It provides a PyQt5 interface for hiding data in images and 3D objects, extracting hidden data, and comparing stego files with their original cover files using visual, statistical, and signal-analysis tools.

The project is intended for educational and research use. The implemented methods demonstrate different steganographic concepts rather than providing a guarantee of security or concealment.

## Features

### Embedding techniques

- **Noise-based embedding**: Adds controlled noise to selected image regions.
- **DCT frequency embedding**: Embeds data into a DCT representation of an image.
- **Chaotic-map embedding**: Uses chaotic mappings to select or process image data for embedding.
- **RGBA-channel embedding**: Distributes payload data through image colour channels.
- **Topological 3D steganography**: Includes experimental support for embedding or detecting data in `.obj` 3D objects.

### Extraction and decryption

- Extracts payloads using matching methods for noise, DCT, chaotic, RGBA, and topological embedding.
- Supports advanced decryption options for selecting parameters and decomposing distributed RGBA payloads.
- Provides status and progress feedback in the graphical interface.

### Steganalysis

- Noise and LSB analysis
- Histogram analysis and chi-squared comparison
- Structural similarity (SSIM) and variance analysis
- Approximate entropy analysis
- Regular-singular (RS) group analysis
- Bit error rate calculation
- Side-by-side image comparison
- Text frequency analysis
- Quick metadata reports and detailed steganalysis reports

## Supported file types

### Images

`.jpg`, `.jpeg`, `.png`, `.bmp`, and `.webp`

### 3D objects

`.obj` is the primary supported Wavefront object format. The interfaces also include placeholders for other 3D formats in some workflows.

### Payload files

`.sty`, `.txt`, `.json`, `.html`, `.py`, `.docx`, `.pdf`, `.xlsx`, and `.csv`

Actual support can vary by embedding method; PDF, Word, Excel, and 3D workflows may require their matching extraction method or additional system dependencies.

## Project structure

```text
PythonSteg/
|-- Analysis_Package/
|   |-- Analysis_UI.py
|   `-- * backend and report modules
|-- Decryption_Package/
|   |-- decryptionUI_EXP.py
|   |-- Decryption_UI.py
|   `-- method-specific decryption backends
|-- Embedding_Package/
|   |-- Chaotic_Embedding/
|   |-- DCT_Embedding/
|   |-- Noise_Embedding/
|   `-- RGBA_Embedding/
|-- Dictionaries/
|-- Images/
|-- Objects/
|-- Text/
`-- README.md
```

- `Embedding_Package` contains the GUI and backend implementation for each image embedding method.
- `Decryption_Package` contains the extraction interfaces and method-specific decryption implementations.
- `Analysis_Package` contains comparison, statistical-analysis, metadata, and reporting tools.
- `Dictionaries`, `Images`, `Objects`, and `Text` contain example resources used by the application.

## Requirements

- Python 3
- A desktop environment that can run Qt applications

The code uses the following main Python libraries:

- PyQt5
- OpenCV (`opencv-python`)
- NumPy
- Pillow
- SciPy
- scikit-image
- Matplotlib
- Seaborn
- scikit-learn
- bitstring
- chardet
- python-magic

Install the commonly used dependencies with:

```bash
python -m pip install PyQt5 opencv-python numpy pillow scipy scikit-image matplotlib seaborn scikit-learn bitstring chardet python-magic
```

Package availability and names may vary by operating system. `python-magic` can additionally require the native `libmagic` library.

## Running the application

Run the module entry points from the repository root:

```bash
python -m Embedding_Package.DCT_Embedding.DCT_UI
python -m Embedding_Package.Chaotic_Embedding.Chaotic_UI
python -m Embedding_Package.Noise_Embedding.noiseBased_UI
python -m Decryption_Package.decryptionUI_EXP
python -m Analysis_Package.Analysis_UI
```

The repository may include Windows-specific paths in some modules. Adjust absolute paths in the source to the location of this repository when running on another system.

## Basic workflow

1. Choose an embedding method in the relevant embedding window.
2. Select a cover image or 3D object.
3. Select the payload file or enter the data to hide.
4. Configure method-specific options and generate the stego file.
5. Open the decryption window and choose the matching extraction method.
6. Select the original and stego files when the method requires both.
7. Use the analysis window to compare the files and generate a quick or detailed report.

## Development notes

- Most GUI modules are standalone Qt windows with `__main__` entry points.
- Backend modules contain the image-processing and extraction algorithms.
- Several modules are experimental and use different parameter formats or return values.
- Generated stego files and report outputs may overwrite or coexist with source files depending on the selected method.
- The repository currently does not include a packaged executable or an automated dependency manifest.
