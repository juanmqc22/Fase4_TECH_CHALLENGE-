# Fase4_TECH_CHALLENGE-
# 🩺 WomenCare Guardian AI

## Sistema Multimodal de Detção Preventiva para Saúde da Mulher

Projeto desenvolvido para o Tech Challenge da Pós-Tech FIAP — IA para Devs.

O objetivo é utilizar Inteligência Artificial multimodal para identificar sinais precoces de risco em saúde da mulher, com foco em violência doméstica, depressão pós-parto, ansiedade gestacional e vulnerabilidade emocional.

O sistema integra análise de áudio, vídeo e texto clínico para apoiar decisões preventivas e priorização de atendimento médico, mantendo revisão humana em casos sensíveis através de Human-in-the-Loop.

---

# 📌 Objetivos

Este projeto busca:

- Detectar precocemente riscos em saúde materna
- Identificar sinais de violência doméstica
- Monitorar bem-estar psicológico feminino
- Aplicar detecção de anomalias preventivas
- Utilizar serviços em nuvem para escalabilidade
- Garantir governança e segurança com Human-in-the-Loop

---

# 🏗️ Arquitetura do Sistema

Paciente (áudio + vídeo + relato)
↓
Audio Analyzer (Whisper + ML)
↓
Emotion + Audio Risk Score

Vídeo da consulta
↓
Video Analyzer (YOLOv8 + OpenCV)
↓
Sinais visuais de desconforto

Texto clínico
↓
Text Analyzer (NLP / LLM)
↓
Sinais de vulnerabilidade

Todos os sinais
↓
Risk Fusion Engine

↓
Risk Level
(ROTINA / MONITORAR / URGENTE)

↓
Human-in-the-Loop

↓
Encaminhamento clínico

---

# 🎙️ Módulo 1 — Audio Analysis

## Objetivo

Processar gravações de consultas médicas para identificar:

- medo
- tristeza
- ansiedade
- insegurança emocional
- sinais precoces de depressão pós-parto

## Dataset utilizado

RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)

Por questões de tamanho, o dataset não está incluído neste repositório.

Para reprodução local:

audio-analysis/dataset/ravdess/

## Modelo utilizado

- Feature Extraction: MFCC
- Classificador: Random Forest
- Output:
    - emotion
    - confidence
    - riskScore

---

# 🎥 Módulo 2 — Video Analysis

## Objetivo

Identificar sinais não-verbais de desconforto emocional durante consultas.

Detectar:

- cabeça baixa
- postura retraída
- agitação corporal
- sinais de medo
- desconforto físico

## Tecnologias

- YOLOv8
- OpenCV
- Pose Estimation

---

# 🧠 Módulo 3 — Text Analysis

## Objetivo

Interpretar relatos clínicos e prontuários para detectar:

- vulnerabilidade emocional
- inconsistências clínicas
- histórico de abuso
- sinais indiretos de violência doméstica

## Tecnologias

- NLP
- Prompt Engineering
- LLM (opcional)

---

# 🧮 Módulo 4 — Risk Fusion Engine

## Objetivo

Transformar múltiplos sinais em priorização clínica.

## Entrada

- audio_score
- video_score
- text_score

## Saída

- ROTINA
- MONITORAR
- URGENTE

## Modelo

- Logistic Regression

## Regras

- score médio > 0.75 → URGENTE
- confidence < 0.70 → revisão humana

---

# 🔁 Human-in-the-Loop

Casos são encaminhados para revisão humana quando:

- riskLevel == URGENTE
- confidence baixa
- sinais críticos detectados

Fluxo:

PENDING
→ CONFIRMED
→ DISMISSED
→ ESCALATED

Isso garante:

- governança
- segurança
- rastreabilidade
- IA responsável

---

# ☁️ Cloud Architecture

Integração com:

- Microsoft Azure Blob Storage
- Azure Speech Services
- Azure Cognitive Services
- Azure OpenAI (opcional)

Objetivo:

- escalabilidade
- segurança
- privacidade
- processamento distribuído

---

# 🐳 Infraestrutura

- FastAPI
- Python
- Streamlit
- Docker Compose
- GitHub
- Azure

---

# 🎯 Resultados Esperados

- identificação preventiva de risco
- priorização clínica inteligente
- redução de falhas de triagem
- apoio à equipe médica
- prevenção de agravamentos

---

# 🚀 Próximos Passos

- dashboard clínico
- monitoramento de drift
- retreino automático
- notificações automáticas
- versionamento de modelos

---

# 🏁 Conclusão

Este projeto demonstra como IA multimodal pode apoiar decisões preventivas em saúde da mulher com segurança, explicabilidade e supervisão humana, transformando sinais clínicos e emocionais em ações de cuidado antecipado.
