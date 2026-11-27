# 📄 PDF-to-Text Extractor

A lightweight Python tool that turns **any PDF into clean, editable text**, whether the PDF is digital or a scanned image.

- **Digital PDFs** → text is read directly with [`pdfplumber`](https://github.com/jsvine/pdfplumber)
- **Scanned PDFs** → pages are converted to images and read with **Tesseract OCR**

Useful for data extraction, NLP pipelines, and making documents searchable.

---

## ✨ Features

- Automatic detection: falls back to OCR when no selectable text is found
- Page-by-page output with clear page markers
- Works on mixed documents (some digital pages, some scanned)
- Simple functions you can drop into any Python project or notebook

## 🛠️ Tech Stack

Python · pdfplumber · pytesseract (Tesseract OCR) · pdf2image · Pillow · Jupyter Notebook

## 📁 Project Structure

| File | Description |
|---|---|
| `Message.py` | Core extraction functions (digital + OCR) |
| `Final_Project.ipynb` | Notebook walkthrough with examples and output |
| `scan.pdf` | Sample scanned PDF for testing |
| `Index.html` | Experimental web front-end |

## 🚀 Getting Started

### 1. Install system dependencies

- **Tesseract OCR** – <https://github.com/tesseract-ocr/tesseract>
- **Poppler** (needed by `pdf2image`) – <https://poppler.freedesktop.org/>

### 2. Install Python packages

```bash
pip install pdfplumber pytesseract pdf2image pillow
```

### 3. Run

```python
from Message import extract_text_from_digital_pdf

text = extract_text_from_digital_pdf("your_file.pdf")
print(text)
```

Or open `Final_Project.ipynb` in Jupyter and run the cells.

## 👤 Author

**M. Umar Nasrullah** – Full-Stack & AI Engineer
[GitHub](https://github.com/umarnasrullah) · [LinkedIn](https://www.linkedin.com/in/muhammad-umar-nasrullah-657418264)
