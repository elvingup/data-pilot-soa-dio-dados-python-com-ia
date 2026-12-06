
# Data Pilot — Análise de Dados com Python e IA no Google Colab

O **Data Pilot** é um projeto prático de **Data Analytics** desenvolvido no **Google Colab** que combina limpeza e padronização de dados tabulares com **Python (`pandas`)** e uma interface conversacional construída com **Streamlit** e o SDK oficial **`google-genai`** (`gemini-2.5-flash`).

O objetivo do projeto é permitir que estudantes e analistas preparem um dataset de vendas, auditem as transformações no notebook e façam perguntas em linguagem natural sobre os dados processados.

---

## Visão Geral do Projeto

* **Ambiente de execução:** [Jupyter Notebook do Google Colab para o Data Pilot](https://colab.research.google.com/github/elvingup/data-pilot-soa-dio-dados-python-com-ia/blob/main/data_pilot_soa_dio_dados_python_com_ia.ipynb) (sem necessidade de instalação local pesada ou máquinas virtuais locais).
* **Linguagem e bibliotecas principais:** Python, `pandas`, `streamlit` e `google-genai`.
* **Modelo de IA:** `gemini-2.5-flash`, configurado com instrução de sistema voltada à análise de vendas e apoio à tomada de decisão.
* **Fluxo ponta a ponta:**
  1. Carregamento do arquivo bruto `sales.csv`.
  2. Limpeza, tipagem, criação de variáveis derivadas e aplicação de regras de negócio.
  3. Exportação do dataset tratado para `data/data_processed/sales_clean.csv`.
  4. Geração do script `app.py` e abertura do chat interativo em Streamlit pela porta exposta do Colab.

---

## Arquitetura e Estrutura de Arquivos

```text
.
├── data_pilot_soa_dio_dados_python_com_ia.ipynb   # Notebook principal (pipeline + app + execução)
├── sales.csv                                      # Dataset bruto de entrada (no ambiente do Colab)
├── data/
│   └── data_processed/
│       └── sales_clean.csv                        # Dataset limpo e padronizado gerado no pipeline
└── app.py                                         # Aplicação Streamlit com chat integrado ao Gemini

```

### Como os Componentes se Conectam

1. **Camada de Dados (`pandas`):** Lê `sales.csv`, corrige inconsistências e grava `data/data_processed/sales_clean.csv`.
2. **Camada de Aplicação (`app.py` em Streamlit):** Lê `data/data_processed/sales_clean.csv` e embute o conteúdo do arquivo no contexto enviado ao modelo `gemini-2.5-flash`, mantendo o histórico da conversa em `st.session_state.messages`.
3. **Camada de Entrega no Colab:** Utiliza `google.colab.output` para encerrar eventuais instâncias anteriores na porta `8501`, iniciar o servidor Streamlit em background e abrir a janela da interface diretamente no navegador.

---

## Pré-requisitos e Configuração no Google Colab

1. **Chave da API do Gemini (`GEMINI_API_KEY`):**
* Abra o painel **Secrets** (ícone de chave na barra lateral esquerda do Google Colab).
* Crie um segredo chamado exatamente `GEMINI_API_KEY` com sua chave da API do Google AI Studio.
* Ative a chave (**Notebook access**) para permitir a leitura no ambiente.


2. **Arquivo de entrada (`sales.csv`):**
* Certifique-se de que `sales.csv` esteja disponível no diretório de trabalho do Colab antes de rodar a etapa de preparação.


3. **Dependências:**
* Instale/verifique os pacotes necessários (`pandas`, `streamlit`, `google-genai`) conforme a célula de setup do notebook.



---

## Preparação e Limpeza de Dados

Antes de abrir o chat, execute as células de preparação do notebook para transformar `sales.csv` em `data/data_processed/sales_clean.csv`.

As etapas principais do pipeline incluem:

* **Padronização de colunas e textos:** Normalização de nomes de colunas, datas (`data` e `mes`), categorias, canais e cidades.
* **Conversão de tipos numéricos:** Garantia de que `preco_unitario`, `quantidade` e `receita` estejam em formatos numéricos adequados para cálculos.
* **Regra de negócio de receita:** Pedidos que não estão concluídos recebem `receita = 0.0`, evitando inflar o faturamento com vendas não efetivadas.
* **Persistência do resultado:** Criação do diretório `data/data_processed/` e salvamento de `sales_clean.csv` para consumo pelo `app.py`.


---

## Como Usar o Chat na UI do Streamlit

Com `data/data_processed/sales_clean.csv` já gerado, siga estes passos para usar a interface:

1. **Gerar o `app.py`:** Execute a célula com `%%writefile app.py` para criar o script do Streamlit.
2. **Subir o servidor e abrir a UI:** Execute a célula de execução que chama `output.serve_kernel_port_as_window(8501, path='/')` e clique no link gerado para abrir o aplicativo (vale notar que a webpage é https://localhost:8501/ ).
3. **Verificar a API Key:** O app tenta carregar `GEMINI_API_KEY` automaticamente das variáveis de ambiente. Se a chave não estiver carregada, preencha o campo **Gemini API Key** na barra lateral da interface.
4. **Explorar o dataset por perguntas:** Digite sua dúvida na caixa de chat.

### Exemplos de Perguntas para Testar

* **Métricas gerais:** *"Qual é a receita total dos pedidos concluídos e quantos pedidos existem por status?"*
* **Análise por canal e localidade:** *"Compare a receita por canal e identifique as cidades com maior faturamento."*
* **Sazonalidade e portfólio:** *"Como evoluiu a receita por `mes` e quais produtos ou categorias se destacaram?"*

### Cuidados Importantes na Execução

* **Ciclo de vida da runtime do Colab:** Se a sessão do Colab for desconectada ou reiniciada, arquivos locais temporários (`data/data_processed/sales_clean.csv` e `app.py`) podem ser removidos. Nesse caso, basta rodar novamente as células de preparação, escrita do `app.py` e abertura da porta `8501`.


---

> Esse laboratório foi desenvolvido com uso intensivo de Assistência de Inteligência Artificial. Vale observar que o principais modelo utilizados foram (1) o DIO Agent no Harness Google Antigravity, (2) o Google Gemini integrado ao ambiente do Google Colab, (3) o Google Gemini integrado ao web browser Google Chrome.
