# XML to PDF Converter

The pdf_generator script is a utility designed to convert XML files into PDF articles using Python. Each XML file corresponds to a single PDF output. The script employs the `lxml` and `python-docx` libraries to extract data and populate a structured `DOCX` layout. Once the DOCX file is created, LibreOffice is utilized to convert it into a PDF document.

## 1. Usage

To use the utility, you need to provide the path to the SciELO XML file and the desired output path for the PDF file. Optionally, you can provide a DOCX layout file for custom formatting.

### Command-Line Arguments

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

### Example

```bash
pdf_generator -i path/to/scielo.xml -o path/to/output.pdf
```

### If you have a custom DOCX layout file, you can include it as follows:

```bash
pdf_generator -i path/to/scielo.xml -l path/to/layout.docx -o path/to/output.pdf
```

#### Output
Documento intermediário salvo em ./a1.docx
convert /home/user/a1.docx as a Writer document -> /home/user/a1.pdf using filter : writer_pdf_Export

#### Screenshops

![image](https://github.com/user-attachments/assets/3262b887-fc4e-48ee-b792-8ead8f3e8b50)
Figure 1. XML file used as input.


![image](https://github.com/user-attachments/assets/1cb510f6-0ed3-40c8-bb0c-5e2d36a75420)
Figure 2.PDF file generated using the pdf_generator utility.


### Detailed Steps

- Install Dependencies: Ensure you have `packtools` installed.
- Run the Script: Use the command-line arguments to specify the input XML file, optional layout file, and output PDF file.
- Intermediate DOCX File: The script will generate an intermediate DOCX file before converting it to PDF.
- Output PDF: The final output will be the PDF file as specified in the command-line arguments.


## Additional Information

For any questions or contributions, feel free to contact the maintainers at SciELO.
