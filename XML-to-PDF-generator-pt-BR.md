# Descrição
O script pdf_generator é uma ferramenta projetada para converter arquivos XML em artigos em PDF utilizando Python. Cada arquivo XML corresponde a um único PDF gerado. O script utiliza as bibliotecas lxml e python-docx para extrair dados e preencher um layout estruturado em DOCX. Após a criação do arquivo DOCX, o LibreOffice é usado para convertê-lo em um documento PDF. Para dúvidas ou contribuições, entre em contato com os mantenedores na SciELO.

# Instalação
Para instalar as dependências necessárias, siga estas etapas:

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
Para usar a ferramenta, forneça o caminho para o arquivo XML da SciELO e o caminho desejado para o arquivo PDF de saída. Opcionalmente, você pode fornecer um arquivo de layout DOCX para formatação personalizada. Você pode encontrar um arquivo de layout padrão [aqui](https://github.com/scieloorg/packtools/blob/master/tests/fixtures/pdf/layout.docx). Este arquivo contém um conjunto de estilos DOCX predefinidos usados para formatar o conteúdo do artigo.

## Argumentos da Linha de Comando

```bash
usage: pdf_generator [-h] -i PATH_TO_READ [-l LAYOUT] -o PATH_TO_WRITE

Converta arquivo XML no formato SciELO para PDF.

argumentos opcionais:
  -h, --help            mostra esta mensagem de ajuda e sai
  -i PATH_TO_READ, --xml_scielo PATH_TO_READ
                        Caminho para leitura do arquivo XML da SciELO.
  -l LAYOUT, --layout LAYOUT
                        Caminho para leitura do arquivo de layout DOCX.
  -o PATH_TO_WRITE, --pdf PATH_TO_WRITE
                        Caminho para salvar o arquivo PDF gerado.
```

### Exemplo
```bash
pdf_generator -i path/to/article.xml -o path/to/article.pdf
```

Se você tiver um arquivo de layout DOCX personalizado, pode incluí-lo como a seguir:

```bash
pdf_generator -i path/to/article.xml -l path/to/layout.docx -o path/to/article.pdf
```

Saída:

```bash
Documento intermediário salvo em path/to/article.docx
convert /home/user/article.docx as a Writer document -> /home/user/article.pdf using filter : writer_pdf_Export
```

### Capturas de Tela

Figura 1. Arquivo XML usado como entrada.