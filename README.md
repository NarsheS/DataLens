# DataLens

**Análise, limpeza e transformação de dados de planilhas em uma interface simples e intuitiva.**

O DataLens é uma aplicação web desenvolvida para facilitar o processamento e a organização de dados provenientes de planilhas. A ferramenta permite importar arquivos, identificar informações relevantes, remover registros duplicados, reorganizar estruturas de dados e gerar visualizações gráficas personalizadas.

O objetivo é tornar tarefas comuns de preparação e exploração de dados mais acessíveis, sem exigir conhecimentos avançados em ferramentas de análise.

## Funcionalidades

### Importação de arquivos
- Suporte para arquivos `.xlsx`, `.xls` e `.csv`.
- Leitura e processamento dos dados diretamente na aplicação.

### Análise de dados
- Identificação da quantidade de linhas e colunas.
- Contagem de células vazias.
- Identificação de registros duplicados e únicos.
- Análise das colunas e classificação dos tipos de dados.

### Limpeza e reorganização
- Identificação e remoção de linhas duplicadas.
- Detecção de estruturas de dados que podem ser reorganizadas.
- Transformação de dados em formato longo (*long format*) para formato amplo (*wide format*).
- Possibilidade de editar os títulos das colunas antes da exportação.

### Visualização gráfica
- Geração de gráficos com base nos dados processados.
- Seleção personalizada das colunas utilizadas na visualização.
- Escolha da operação matemática:
  - Soma;
  - Média;
  - Contagem de registros.
- Diferentes tipos de gráficos:
  - Barras;
  - Linhas;
  - Área.
- Organização das categorias para facilitar a interpretação dos resultados.

### Exportação
- Exportação dos dados reorganizados para arquivos CSV.
- Validação dos títulos das colunas antes da exportação.
- Geração de arquivo com codificação UTF-8 BOM para melhorar a compatibilidade com ferramentas como Microsoft Excel.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| React | Construção da interface |
| TypeScript | Tipagem e segurança do código |
| Vite | Ambiente de desenvolvimento e build |
| Tailwind CSS | Estilização da aplicação |
| shadcn/ui | Componentes de interface |
| SheetJS (xlsx) | Leitura e processamento de planilhas |
| Recharts | Construção dos gráficos |
| Lucide React | Ícones |

## Como executar o projeto

### Pré-requisitos

- Node.js
- npm

### Instalação

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/DataLens.git
```

Entre na pasta do projeto:

```bash
cd DataLens
```

Instale as dependências:

```bash
npm install
```

Inicie o ambiente de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível no endereço local informado pelo Vite, normalmente:

```text
http://localhost:5173
```

## Processamento dos dados

O DataLens realiza o processamento das planilhas diretamente no navegador, utilizando bibliotecas JavaScript para leitura, análise e transformação dos dados.

Isso permite trabalhar com os arquivos sem depender de um backend ou de uma API externa para as funcionalidades de processamento implementadas.

## Objetivo do projeto

O DataLens foi desenvolvido como um projeto de portfólio com o propósito de aplicar conceitos de desenvolvimento frontend, manipulação de dados, organização de código e visualização de informações.

Além da construção de uma interface intuitiva, o projeto explora a implementação de funcionalidades capazes de transformar conjuntos de dados em informações mais organizadas e compreensíveis.

---

**DataLens — Transformando dados em informações mais acessíveis.**
