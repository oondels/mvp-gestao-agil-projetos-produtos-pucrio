# Projeto: MVP Grava Nóis (Gestão Ágil de Projetos e Produtos)

## 1. Objetivo do Projeto

Este repositório contém a implementação técnica e a descrição do hardware para o **Mínimo Produto Viável (MVP)** do projeto "Grava Nóis", desenvolvido para controle do produto no contexto da disciplina de Gestão Ágil de Projetos e Produtos.

O objetivo é demonstrar a aplicação prática de conceitos de gestão ágil na construção de um produto **hardware + software** funcional, validando a experiência do usuário de ponta a ponta em um ambiente local, sem dependência de serviços em nuvem.

## 2. Cenário do Produto: O Problema e a Solução

O Grava Nóis ataca uma oportunidade no mercado de esportes amadores: atletas realizam jogadas incríveis, mas raramente têm uma forma fácil e instantânea de registrar esses momentos para compartilhar.

Nossa solução é um sistema "instale-e-esqueça" para arenas e quadras. Com uma câmera posicionada, o sistema grava continuamente e, ao toque de um botão físico, gera um clipe do lance que acabou de acontecer, disponibilizando-o na rede local para o jogador.

## 3. Escopo do MVP Implementado

O foco deste MVP é validar a **experiência central e autônoma** do produto. Ele abrange desde a interação física do usuário (o botão) até o software de captura e o acesso ao vídeo final (o front-end local).

### Componentes do MVP

#### A. Hardware
* **Unidade de Processamento:** Raspberry Pi (modelo 3B+ ou superior), responsável por executar todo o software.
* **Fonte de Vídeo:** Câmera compatível (webcam USB via V4L2 ou câmera IP via RTSP).
* **Gatilho Físico:** Um botão (push-button) conectado diretamente aos pinos GPIO do Raspberry Pi, servindo como a principal interface do usuário para marcar um lance.

#### B. Software (Embarcado no Raspberry Pi)
* **Captura Contínua:** O sistema utiliza FFmpeg para capturar o vídeo da câmera e armazená-lo em um buffer circular de segmentos.
* **Gatilho por GPIO:** O software monitora o pino GPIO e, ao detectar o acionamento do botão, inicia o processo de criação do clipe.
* **Geração do Clipe:** O sistema concatena os segmentos de vídeo relevantes (cobrindo um período pré e pós-acionamento) em um único arquivo MP4 de alta compatibilidade.
* **Armazenamento Final:** O clipe gerado é salvo em um diretório local definitivo (`./recorded_clips/`) no Raspberry Pi.

#### C. Front-End (Acesso ao Vídeo)
* **Aplicação para usuário final:** Aplicativo web PWA mobile first que expõe o diretório de clipes gravados + conta de usuários.

**O que NÃO está no escopo deste MVP:**
* Qualquer integração com Backend ou serviços em nuvem (upload, armazenamento remoto, APIs).