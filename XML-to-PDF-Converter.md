# Description

The `pdf_generator` script is a utility designed to convert XML files into PDF articles using Python. Each XML file corresponds to a single PDF output. The script employs the `lxml` and `python-docx` libraries to extract data and populate a structured `DOCX` layout. Once the DOCX file is created, LibreOffice is utilized to convert it into a PDF document. Therefore, it must be installed on the system; refer to the [Prerequisites](https://github.com/scieloorg/packtools/wiki/Prerequisites.md) page. For any questions or contributions, feel free to contact the maintainers at SciELO.

# Prerequisites

To use the XML to PDF converter, you must have LibreOffice version 24.2 installed. You can download it directly from [this link](https://www.libreoffice.org/donate/dl/deb-x86_64/24.2.7/pt-BR/LibreOffice_24.2.7_Linux_x86-64_deb.tar.gz) or visit the LibreOffice website. Detailed installation steps are available on the website’s [Installation Instructions](https://www.libreoffice.org/get-help/install-howto) page.

# Installation
You can install packtools in two ways:


## Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install packtools>=4.10.0
```

## Windows
Create a new folder named scielo-packtools-v4.x
```bash
md scielo-packtools-v4.x
```

Access the folder named scielo-packtools-v4.x
```bash
cd scielo-packtools-v4.x
```

Create a virtual environment named `env`
```bash
python3 -m venv env
```

Activate the virtual environment
```bash
env\Scripts\activate
```

Install packtools
```
pip install packtools>=4.10.0
```

Deactivate the virtual environment
```bash
deactivate
```

# Usage

Access the folder named scielo-packtools-v4.x
```bash
cd scielo-packtools-v4.x
```

Activate the virtual environment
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