# Descrição (MVP1)

O `pdf_generator` é uma ferramenta de linha de comando projetada para converter arquivos XML em artigos no formato PDF.

# Tecnologias

- Python 3.x
- lxml
- python-docx
- LibreOffice

# Funcionalidades

* **Suporte a Idioma Único**: Gera PDFs em um único idioma, garantindo consistência.
* **Tabelas Complexas**: Suporte a tabelas com células mescladas.
* **Layout de Tabelas**: Decide, automaticamente, se a tabela deve ocupar a página inteira ou apenas uma coluna do layout.
* **Figuras**: Suporte a figuras remotas ou locais.
* **Layout de Figuras**: Decide, automaticamente, se a figura deve ocupar a página inteira ou apenas uma coluna do layout.
* **Layout em Duas Colunas**: Adota um layout padrão em duas colunas para o texto.
* **Estilização de Seções**: Formata automaticamente as seções de acordo com sua hierarquia.
* **Citações Simples**: Formata citações de maneira limpa e direta.
* **Cabeçalhos e Rodapés**:
   * **Cabeçalho da Primeira Página**: Inclui o nome do periódico e o DOI do artigo.
   * **Cabeçalho das Páginas Subsequentes**: Inclui o nome do periódico e o título curto do artigo.
* **Rodapés**: Inclui a numeração de páginas, detalhes da edição e "cite as" (na primeira página).
* **Formatos Intermediários**: Suporte à geração de arquivos intermediários no formato `.docx`.

# Versões Futuras

- Versão com interface web.
- Versão em formato de biblioteca.
- Suporte a novas estruturas de documentos.
- Novos templates para PDF.

# Pré-requisitos

Para usar o conversor de XML para PDF, é necessário ter o LibreOffice versão 24.2 instalado. Você pode baixá-lo diretamente [neste link](https://www.libreoffice.org/donate/dl/deb-x86_64/24.2.7/pt-BR/LibreOffice_24.2.7_Linux_x86-64_deb.tar.gz) ou visitar o site do LibreOffice.

# Instalação
O Packtools pode ser instalado usando o pip. As seções a seguir fornecem instruções passo a passo para instalação em sistemas Linux e Windows.


## Linux

Crie uma pasta, entre nela, crie um ambiente virtual chamado .venv, ative-o e instale o packtools:
```bash
mkdir scielo-packtools
cd scielo-packtools
python3 -m venv .venv
source .venv/bin/activate
pip install packtools>=4.10.0
```

## Windows
Crie uma pasta, entre nela, crie um ambiente virtual chamado .venv e instale o packtools:
```bash
md scielo-packtools
cd scielo-packtools
python3 -m venv .venv
.venv\Scripts\activate
pip install packtools>=4.10.0
```

# Uso como ferramenta de linha de comando

Acesse a pasta chamada `scielo-packtools`  
```bash
cd scielo-packtools
```

Ative o ambiente virtual  
```bash
env\Scripts\activate
```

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
