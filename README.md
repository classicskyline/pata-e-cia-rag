# Pata & Cia: assistente RAG para um petshop online

Sistema de perguntas e respostas sobre os documentos de um petshop online fictício (Pata & Cia), construído com RAG (Retrieval-Augmented Generation) usando apenas modelos gratuitos que rodam localmente. O assistente responde com base nos documentos, cita a fonte e diz quando não encontrou a informação.

Trabalho acadêmico em dupla: Paulo Neto e Yasmin Bressan, PUC-Campinas.

## Como funciona

1. **Base de conhecimento:** 10 documentos em Markdown escritos pela dupla (empresa, catálogos, frete, pagamentos, assinaturas, trocas, cuidados com cães e gatos, FAQ), cada um com fonte e data no cabeçalho.
2. **Chunking:** `RecursiveCharacterTextSplitter` com `chunk_size=512` e `chunk_overlap=50` (comparado com 256).
3. **Embeddings:** `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Hugging Face, multilíngue, gratuito).
4. **Banco vetorial:** ChromaDB persistido em `./chroma_db`.
5. **Recuperação:** top-k = 3 trechos com limiar de similaridade de cosseno de 0,35. Se nenhum trecho passa do limiar, o sistema responde que não encontrou, sem chamar o LLM.
6. **Geração:** `llama3.2` (3B) rodando no Ollama, com prompt que obriga a usar só o contexto, citar a fonte e admitir quando não sabe.
7. **Interface:** chat no navegador feito com Gradio (seção 10.1 do notebook, em http://127.0.0.1:7860) e uma célula interativa de perguntas no próprio notebook.
8. **Avaliação:** 15 perguntas de teste (3 sem resposta na base), precision@k, hit@3, acerto da resposta, citação de fonte e recusa correta.

## Resultados (27/11/2026)

| Métrica | Valor |
| --- | --- |
| precision@1 / @3 / @5 | 0,67 / 0,44 / 0,37 |
| hit@3 | 0,58 |
| Respostas corretas | 8/12 |
| Citou a fonte correta | 7/12 |
| Recusas corretas | 2/3 |

O detalhe de cada pergunta está em `resultados_avaliacao.csv` e a análise dos erros, no relatório.

## Estrutura do repositório

```
pata-e-cia-rag/
  petshop.ipynb                 notebook com todo o sistema
  requirements.txt              dependências Python
  README.md                     este arquivo
  pata_e_cia_base_rag/          os 10 documentos da base (.md)
  perguntas_teste.json          15 perguntas de teste com o trecho correto
  resultados_avaliacao.csv      resultado de cada pergunta
  metricas.json                 métricas agregadas
```

A pasta `chroma_db/` não vai para o repositório: ela é recriada ao rodar o notebook.

## Passo a passo para reproduzir (Windows)

### 1. Pré-requisitos

* Python 3.10, 3.11 ou 3.12 (usamos o Anaconda)
* Ollama para Windows, baixado em https://ollama.com/download
* Cerca de 5 GB livres (instalador do Ollama, modelo llama3.2 de 2 GB e modelo de embeddings)

### 2. Baixar o modelo de linguagem

No PowerShell, depois de instalar o Ollama:

```powershell
ollama pull llama3.2
ollama list
```

O `ollama list` deve mostrar `llama3.2:latest`. O Ollama fica rodando em segundo plano em `http://localhost:11434`.

### 3. Instalar as dependências Python

Na pasta do repositório (no Anaconda Prompt ou em um ambiente virtual):

```powershell
pip install -r requirements.txt
```

### 4. Rodar o notebook

```powershell
jupyter notebook petshop.ipynb
```

Rode as células em ordem:

| Seção | O que faz |
| --- | --- |
| 1 a 4 | Instala pacotes, carrega os 10 documentos, compara os dois tamanhos de chunk, gera os embeddings e cria o `./chroma_db` |
| 5 | Verifica se o Ollama está ativo e com o modelo instalado |
| 6 | Define a busca com limiar de similaridade |
| 7 | Cria as 15 perguntas de teste e mostra a calibração do limiar |
| 8 | Conecta o LLM e define o prompt |
| 9 | Roda a avaliação e salva `resultados_avaliacao.csv` e `metricas.json` |
| 10 | Interface em texto no notebook (digite `sair` para encerrar) |
| 10.1 | Interface de chat com Gradio, que abre no navegador com a resposta e os trechos recuperados |

Na primeira execução, o modelo de embeddings é baixado do Hugging Face (cerca de 470 MB). A avaliação completa levou cerca de 3 minutos em CPU.

### 5. Parâmetros

| Parâmetro | Valor | Função |
| --- | --- | --- |
| `K` | 3 | trechos enviados ao LLM |
| `LIMIAR` | 0.35 | similaridade mínima (cosseno) para um trecho ser usado |
| `N_CANDIDATOS` | 10 | candidatos buscados no índice antes de reordenar por cosseno |
| `MODELO_LLM` | `llama3.2` | pode ser trocado por `llama3` (8B, mais lento e mais preciso) |

## Problemas comuns

* **"Ollama não está respondendo":** abra o aplicativo Ollama pelo menu Iniciar e rode a célula de novo.
* **"model llama3.2 not found":** rode `ollama pull llama3.2` no PowerShell.
* **Documentos não encontrados (0 carregados):** confira se a pasta `pata_e_cia_base_rag` está na mesma pasta do notebook.

## Aviso

A Pata & Cia é uma empresa fictícia. Todos os documentos, preços e políticas foram escritos pela dupla para fins acadêmicos e não contêm dados pessoais reais. As orientações de cuidados com animais são informativas e não substituem um médico-veterinário.
