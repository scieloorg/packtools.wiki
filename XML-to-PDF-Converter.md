# Description (MVP1)

The `pdf_generator` is a command line utility designed to convert XML files into PDF articles. 

# Technologies

- Python 3.x
- lxml
- python-docx
- LibreOffice

# Features

* **Single-Language Support**: Generates PDFs in a single language, ensuring consistency.
* **Complex Tables**: Supports tables with merged cells.
* **Table Layout**: Automatically decides whether a table should span the full page or a single column.
* **Figures**: Supports both remote and local figures.
* **Figure Layout**: Automatically decides whether a figure should span the full page or a single column.
* **Two-Column Layout**: Uses a default two-column layout for text.
* **Section Styling**: Automatically formats sections according to their hierarchy.
* **Simple Citations**: Formats citations in a clean and direct way.
* **Headers and Footers**:
  * **First Page Header**: Includes the journal name and article DOI.
  * **Subsequent Page Headers**: Includes the journal name and short article title.
  * **Footers**: Includes page numbering, issue details, and “cite as” (on the first page).
* **Intermediate Formats**: Supports generation of intermediate files in .docx format.

# Future versions
- Web Interface version
- Library version
- New document structures
- New pdf templates

# Prerequisites

To use the XML to PDF converter, you must have LibreOffice version 24.2 installed. You can download it directly from [this link](https://www.libreoffice.org/donate/dl/deb-x86_64/24.2.7/pt-BR/LibreOffice_24.2.7_Linux_x86-64_deb.tar.gz) or visit the LibreOffice website. 


# Installation
Packtools can be installed using pip. The following sections provide step-by-step instructions for installation on both Linux and Windows systems.


## Linux

Create a folder, enter it, create a virtual environment called .venv, activate it, and install packtools:
```bash
mkdir scielo-packtools
cd scielo-packtools
python3 -m venv .venv
source .venv/bin/activate
pip install packtools>=4.10.0
```

## Windows
Create a folder, enter it, create a virtual environment called .venv, and install packtools:
```bash
md scielo-packtools
cd scielo-packtools
python3 -m venv .venv
.venv\Scripts\activate
pip install packtools>=4.10.0
```

# Usage

Access the `scielo-packtools` folder:  
```bash
cd scielo-packtools
```

Activate the virtual environment:  
```bash
env\Scripts\activate
```

To use the utility, you need to provide the path to the XML file and the desired output path for the PDF file. Optionally, you can provide a DOCX layout file for custom formatting. You can find a default layout file [here](https://github.com/scieloorg/packtools/blob/master/tests/fixtures/pdf/layout.docx). This file contains a set of predefined DOCX styles used to format the article content.

## Command-Line Arguments

```bash
usage: pdf_generator [-h] -i PATH_TO_READ [-l LAYOUT] -o PATH_TO_WRITE

Convert XML file from SciELO format to PDF format.

optional arguments:
  -h, --help            show this help message and exit
  -i PATH_TO_READ, --xml_scielo PATH_TO_READ
                        Path for reading the SciELO XML file.
  -l LAYOUT, --layout LAYOUT
                        Path for reading the DOCX layout file.
  -o PATH_TO_WRITE, --pdf PATH_TO_WRITE
                        Path for writing the PDF file.
```

## Example

```bash
pdf_generator -i path/to/article.xml -o path/to/article.pdf
```

If you have a custom DOCX layout file, you can include it as follows:

```bash
pdf_generator -i path/to/article.xml -l path/to/layout.docx -o path/to/article.pdf
```

Output:

```bash
Documento intermediário salvo em path/to/article.docx
convert /home/user/article.docx as a Writer document -> /home/user/article.pdf using filter : writer_pdf_Export
```

## Screenshots

![image](https://github.com/user-attachments/assets/3262b887-fc4e-48ee-b792-8ead8f3e8b50)
**Figure 1.** XML file used as input.

![image](https://github.com/user-attachments/assets/1cb510f6-0ed3-40c8-bb0c-5e2d36a75420)
**Figure 2.** PDF file generated using the `pdf_generator` utility.