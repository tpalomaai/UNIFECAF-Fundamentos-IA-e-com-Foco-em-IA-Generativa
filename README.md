# Fundamentos de IA com Foco em IA Generativa  
### Copiloto de IA para Respostas Automáticas no Telegram

## 📌 Visão Geral
Este projeto apresenta o desenvolvimento de um **Copiloto de Inteligência Artificial** voltado para **respostas automáticas**, com foco na aplicação de **IA Generativa** no contexto da comunicação corporativa.

A solução foi criada como parte da disciplina **Fundamentos de IA**, na **Faculdade de Inteligência Artificial (2026)**, e tem como objetivo reduzir tarefas repetitivas, padronizar respostas e otimizar o tempo das equipes, especialmente em setores como Recursos Humanos.

## 📌 Video Pitch 
https://www.youtube.com/watch?v=HjsrZVeeyn4
Assista o vídeo e acompanhe o PDF para entender a demonstração e desenvolvimento do projeto
---

## 🎯 Problema
A comunicação interna das empresas costuma ser sobrecarregada por:
- Perguntas repetitivas  
- Mensagens padronizadas reescritas manualmente  
- Alto consumo de tempo operacional  
- Risco de inconsistência na comunicação  

Esses fatores impactam diretamente a produtividade das equipes.

---

## 💡 Solução Proposta
Foi desenvolvido um **Copiloto de IA** integrado ao **Telegram**, capaz de:
- Receber mensagens automaticamente  
- Interpretar contexto e intenção do usuário  
- Selecionar respostas adequadas a partir de uma base de conhecimento  
- Retornar respostas claras, padronizadas e imediatas  

A solução utiliza **Modelos de Linguagem (LLMs)** e conceitos de **Prompt Engineering**, sem exigir conhecimento prévio em programação avançada.

---

## 🧩 Arquitetura do Sistema
O sistema foi estruturado de forma **modular**, facilitando manutenção, compreensão e escalabilidade.

### 🔹 Módulo 1 – Telegram Bot: Watch Updates
- Captura mensagens enviadas pelos usuários
- Monitora novas interações em tempo real
- Encaminha o conteúdo para processamento

### 🔹 Módulo 2 – OpenAI
- Analisa o texto recebido
- Identifica contexto e intenção da mensagem
- Seleciona a resposta adequada com base na base de conhecimento
- Prepara o texto para envio

### 🔹 Módulo 3 – Telegram Bot: Send a Message or Reply
- Envia a resposta automática ao usuário
- Finaliza o fluxo de comunicação

---

## 🔄 Fluxo de Funcionamento
1. O usuário envia uma mensagem no Telegram  
2. O bot captura a mensagem (Módulo 1)  
3. A IA processa e interpreta o conteúdo (Módulo 2)  
4. A resposta é enviada automaticamente ao usuário (Módulo 3)  

---

## 🛠️ Tecnologias Utilizadas
- **Telegram Bot API**
- **OpenAI (LLM)**
- **Make (Integromat)** para automação e integração
- **Prompt Engineering**

---

## ✍️ Prompt Base Utilizado
O sistema foi treinado para atuar como um **Assistente de Recursos Humanos**, respondendo exclusivamente com base em uma **Base de Conhecimento (FAQs)** previamente definida.

O prompt:
- Restringe respostas apenas às informações fornecidas
- Evita improvisações ou vazamento de dados
- Encaminha dúvidas não previstas para atendimento humano

---

## ✅ Benefícios Observados
- Redução de tarefas repetitivas  
- Respostas rápidas e padronizadas  
- Facilidade de implementação  
- Ideal para iniciantes em IA  
- Maior foco em atividades estratégicas  

---

## ⚠️ Desafios Enfrentados
- Integração entre APIs
- Gerenciamento de chaves e créditos
- Pequenos erros operacionais em automações
- Limitações de serviços gratuitos

**Aprendizado principal:**  
> Sistemas simples e bem definidos tendem a ser mais eficazes do que soluções excessivamente complexas.

---

## 🔐 Limites Éticos e de Segurança
O projeto considera riscos como:
- Vazamento de informações confidenciais
- Uso indevido da base de conhecimento

### Medidas propostas:
- Restrições explícitas no prompt
- Respostas condicionais para dados sensíveis
- Encaminhamento automático para gestores
- Registro e auditoria de conversas

---

## 🚀 Possíveis Aplicações Futuras
- Treinamento de novos funcionários  
- Suporte interno corporativo  
- Central de dúvidas operacionais  
- Atendimento inicial automatizado  

---

## 👩‍💻 Autora
**Paloma Ai Tsuchinaga**  
Faculdade de Inteligência Artificial – 2026
