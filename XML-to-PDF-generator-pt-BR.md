# Descrição
O script `pdf_generator` é uma ferramenta projetada para converter arquivos XML para formato PDF utilizando Python. Cada arquivo XML corresponde a um único PDF gerado. O script utiliza as bibliotecas lxml e python-docx para extrair dados e preencher um layout estruturado em DOCX. Após a criação do arquivo DOCX, o LibreOffice é usado para converter o intermediário DOCX em um documento PDF. Em caso de dúvidas ou contribuições, entre em contato conosco.

# Instalação
É preciso instalar o `packtools` para poder usar o utilitário `pdf_generator`. Isso é possível a partir de dois modos:

## Usando pip
```bash
pip install packtools
```

## A partir do código-fonte
```bash
git clone https://github.com/scieloorg/packtools.git
cd packtools
python setup.py install
```

# Uso
Para usar o utilitário `pdf_generator`, forneça o caminho para o arquivo XML que representa um artigo e o caminho desejado para o PDF de saída. Opcionalmente, você pode fornecer um arquivo de layout DOCX para formatação. Há um arquivo de layout padrão [aqui](https://github.com/scieloorg/packtools/blob/master/tests/fixtures/pdf/layout.docx), que contém um conjunto de estilos DOCX predefinidos usados para formatar o conteúdo do artigo.

## Argumentos da Linha de Comando

```bash
usage: pdf_generator [-h] -i PATH_TO_READ [-l LAYOUT] -o PATH_TO_WRITE

Converta arquivo XML no formato SciELO para PDF.

argumentos opcionais:
  -h, --help            mostra esta mensagem de ajuda e sai
  -i PATH_TO_READ, --xml_scielo PATH_TO_READ
                        Caminho para leitura do arquivo XML.
  -l LAYOUT, --layout LAYOUT
                        Caminho para leitura do arquivo de layout DOCX.
  -o PATH_TO_WRITE, --pdf PATH_TO_WRITE
                        Caminho para salvar o arquivo PDF gerado.
```

## Exemplo
```bash
pdf_generator -i path/to/article.xml -o path/to/article.pdf
```

Se você tiver um arquivo de layout DOCX personalizado, pode utilizá-lo como indicado a seguir:

```bash
pdf_generator -i path/to/article.xml -l path/to/layout.docx -o path/to/article.pdf
```

Saída:

```bash
Documento intermediário salvo em path/to/article.docx
convert /home/user/article.docx as a Writer document -> /home/user/article.pdf using filter : writer_pdf_Export
```

## Capturas de Tela

![image](https://github.com/user-attachments/assets/1e01fd0e-a13e-433a-9029-96c2780a965d)

**Figura 1.** Arquivo XML usado como entrada.


![image](https://github.com/user-attachments/assets/8a6b8dcb-eb64-4f4b-a660-db3c9f7ba01c)

**Figure 2.** Arquivo PDF gerado a partir do utilitário pdf_generator.