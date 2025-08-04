
# Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte - IFRN
### Campus Caicó

## Documentação de Projeto: [PneumoAI](https://github.com/Luckas10/PneumoAI.git)

---

## 1. Visão Geral

**Componentes:**

- Eunice Cristina de Araújo Silva  
- João Lucas Gomes de Souza  
- René Rufino de Figueiredo Junior

**Tecnologias Utilizadas:**

- Python  
- [FastAPI](https://fastapi.tiangolo.com/)  
- [Uvicorn](https://www.uvicorn.org/)  
- [PyTorch](https://pytorch.org/)  
- `efficientnet_pytorch`  
- [EfficientNet](https://arxiv.org/abs/1905.11946)  
- Requests

**Descrição:**  
API de análise de imagens médicas com foco de imagens de raio-x na detecção de pneumonia a partir de machine learning.

**Objetivo:**  
Detectar anomalias ou características em imagens médicas utilizando Inteligência Artificial, auxiliando profissionais da saúde no diagnóstico precoce da pneumonia.

---

## 2. Descrição Detalhada do Projeto

**O que é o projeto?**  
O projeto consiste no desenvolvimento de uma API baseada em Inteligência Artificial, cujo objetivo é auxiliar médicos e outros profissionais da área da saúde na análise de imagens médicas — como radiografias do tórax — para detectar sinais de pneumonia. A solução visa identificar não apenas a presença da doença, mas também o tipo específico de pneumonia (bacteriana, viral, etc.).

### 2.1 Funcionalidades Principais

| Funcionalidade | Rota                 | Descrição                                                    |
|----------------|----------------------|---------------------------------------------------------------|
| Diagnóstico    | POST `/predict`      | Retorna um diagnóstico sobre a presença ou ausência de pneumonia. |
| Tipo da doença | POST `/predict/probability` | Retorna a probabilidade de cada verificação feita              |
| Health check   | GET `/health`        | Retorna status 200 e mensagem indicando que a API está online.|

> As funcionalidades 2, 3 e 4 são unificadas na rota `/predict`, com respostas estruturadas.

### 2.2 Arquitetura do Código

```
PneumoAI/
├── main.py               # Lógica principal da API
├── train.py              # Script de treinamento do modelo IA
├── dataset_pneumonia/    # Base de dados utilizada no treinamento (não commitada)
│   ├── training/
│   │   ├── PNEUMONIA/    # Imagens com diagnóstico de pneumonia (treinamento)
│   │   └── NORMAL/       # Imagens normais (treinamento)
│   └── validate/
│       ├── PNEUMONIA/    # Imagens com pneumonia (validação)
│       └── NORMAL/       # Imagens normais (validação)
```

---

## 3. Etapas de Entrega (Cronograma Detalhado)

| Etapa  | Data       | Descrição                                                                 |
|--------|------------|---------------------------------------------------------------------------|
| Etapa 1| 17/05/2025 | Levantamento de requisitos e definição do escopo do projeto.             |
| Etapa 2| 24/05/2025 | Configuração do ambiente de desenvolvimento e estrutura inicial da API.  |
| Etapa 3| 08/06/2025 | Implementação das rotas principais da API e integração com o modelo IA.  |
| Etapa 4| 21/06/2025 | Testes com dados reais e ajustes no modelo e na API.                     |
| Etapa 5| 19/07/2025 | Implementação de testes, documentação e refinamento do projeto.          |
| Etapa 6| 03/08/2025 | Entrega final com deploy, relatório e apresentação do projeto.           |

---

## 4. Documentação Detalhada dos Endpoints

### 4.1 Diagnóstico e Classificação

- **Método:** POST  
- **Rota:** `/predict`  
- **Descrição:** Realiza inferência com o modelo treinado e retorna o diagnóstico (pneumonia ou não)

**Requisição:**
```http
Content-Type: multipart/form-data

Parâmetros do corpo:
file: Arquivo da imagem (obrigatório)
```

**Resposta:**

```json
Código 200 – Sucesso
{
  "tipo_imagem": "Radiografia",
  "confianca_tipo": 0.9456,
  "diagnostico": "Pneumonia",
  "tem_pneumonia": true,
  "classe_predita": "PNEUMONIA",
  "confianca_pred": 0.5413
}
```

Erros:
```json
Código 400 – Erro de envio
{ "detail": "Apenas imagens são permitidas." }

Código 500 – Erro interno
{ "detail": "Erro ao abrir a imagem" }
```

---

### 4.2 Retorno das Probabilidades

- **Método:** POST  
- **Rota:** `/predict/probability`  
- **Descrição:** Retorna a probabilidade de ser cada um dos casos de classes da IA

**Requisição:**
```http
Content-Type: multipart/form-data
Parâmetros do corpo:
file: Arquivo da imagem (obrigatório)
```

**Resposta:**
```json
Código 200 – Sucesso
{
  "prob_tipo": {
    "none": 0.0544,
    "radio": 0.9456
  },
  "prob_pneumonia": {
    "NORMAL": 0.4587,
    "PNEUMONIA": 0.5413
  }
}
```

---

### 4.3 Verificação de Saúde da API

- **Método:** GET  
- **Rota:** `/health`  
- **Descrição:** Verifica se a API está operando normalmente.

**Resposta:**
```json
Código 200 – Sucesso
{
  "status": "API online"
}
```

---

## 5. Códigos de Status Utilizados

| Código | Significado                         |
|--------|-------------------------------------|
| 200    | Requisição bem-sucedida             |
| 400    | Requisição malformada ou inválida   |
| 404    | Recurso não encontrado              |
| 415    | Tipo de mídia não suportado         |
| 500    | Erro interno do servidor            |

---

## 6. Repositório no GitHub

O código-fonte completo do projeto **PneumoAI** está disponível publicamente no GitHub.

🔗 Acesse o repositório: [https://github.com/Luckas10/PneumoAI.git](https://github.com/Luckas10/PneumoAI.git)
