# GadoProtect - Monitoramento Inteligente de Pastagem

**Projeto de Inteligência Artificial | IFSULDEMINAS - Campus Machado** **Link da Aplicação:** [https://gado-protect.vercel.app/](https://gado-protect.vercel.app/)

---

## Sobre o Projeto
O **GadoProtect** é um sistema de visão computacional desenvolvido para o monitoramento automatizado de bovinos. Utilizando **Deep Learning** e a arquitetura **MobileNet**, o software analisa imagens e vídeos em tempo real para identificar a presença de gado ou sinalizar o estado de "Pasto Vazio".

## Sobre o teino do modelo
O sistema foi treinado a partir do uso da ferramente Teachable Machine (https://teachablemachine.withgoogle.com). Foram utilizadas duas classes, uma chama "Gado no Pasto" e outra "Não há gado no pasto" utilizando datasets próprios de imagens para o treinamento. 
### Detalhes de treinamento
O treinamento foi realizado utilizando 80 épocas com um Batch size de 16 e um Learning Rate de 0,001.
### Teachable Machine usado
<img width="1918" height="912" alt="{75F9DC16-3A4D-40EB-BB51-F7C8B438AB14}" src="https://github.com/user-attachments/assets/9c0f1bca-ef7b-4008-a6df-fdee43964e1a" />

## Tecnologias e Deploy
* **IA:** TensorFlow.js + Teachable Machine.
* **Frontend:** HTML5, CSS3 e JavaScript (ES6+).
* **Cloud & Deploy:** **Vercel** (Integração Contínua via GitHub).
* **Ambiente:** VSCode com Live Server para testes locais.

## Diferenciais Técnicos
- [x] **Threshold de Confiança:** Implementação de um filtro de 92% para evitar "vício" de rede e falsos positivos.
- [x] **Processamento em Tempo Real:** Loop de predição otimizado para frames de vídeo.
- [x] **Serverless Deployment:** Aplicação 100% estática rodando na borda (Edge) via Vercel.

## Estrutura do Repositório
* `/assets`: Mídias de teste (Gado e Pasto).
* `index.html`: Core da aplicação e motor da IA.
* `style.css`: Estilização e UI/UX.

## Imagem do sistema
<img width="763" height="908" alt="{55A2B0CD-6AF3-4893-88FE-DF270FFF7F28}" src="https://github.com/user-attachments/assets/eda760cc-cda5-4766-b7b1-284bad8b54e4" />

  
## Time de Desenvolvimento

| [<img src="https://github.com/EnrLobo.png" width=115><br><sub>Enrique</sub>](https://github.com/EnrLobo) | [<img src="https://github.com/kkjaokk.png" width=115><br><sub>João Henrique</sub>](https://github.com/kkjaokk) |
| :---: | :---: |
| [@EnrLobo](https://github.com/EnrLobo) | [@kkjaokk](https://github.com/kkjaokk) |

---
---
*Projeto acadêmico - Bacharelado em Sistemas de Informação - 7º Período (2026). PowerdBy Pimbastic Corporation*
