# Dio-miniguia-estudos-notebooklm
Desafio Dio uso do notebooklm

Objetivo: Aprender com a ferramenta notebooklm funciona.

Para isso criei um novo notebook na ferramenta com o titulo.
"Desenvolver uma aplicação web para chatbot com ia integrada ao whatsapp"

Alem de você pode inserir as suas fontes, a Ferramenta é capaz de procurar sozinha na internet as fontes sobre o assunto, tanto paginas da web, quando transcrever videos do youtube.
Com as fontes carregadas os resultados são fortemente enviesados pelas fontes.
Neste momento uma pergunta como "Que Stack de desenvolvimento utilizar para construir este projeto?" a resposta vai ser a stack utilizada e citada nas fontes e não necessariamente a melhor stack 

No entanto os resultados com a visão geral do negocio e os modelos de uso da IA e da API do Whatsapp foram bem explorados.
Onde conseguimos informações de que por exemplo existe 2 formas de integração com Whatsapp cada uma com suas vantagens e desvantagens

Então mesmo que você não tenha uma fonte confiável, a ferramenta consegue entregar resultados de qualidade sobre o assunto.

Mas acredito que o melhor uso dela é quando se temos uma fonte confiável com pro exemplo, 3 pdfs com versões de convenções coletiva trabalhista de uma determinado sindicado 
Nesta condição a ferramenta é capaz de listar qualquer alteração entre as versões, e responder perguntas diretas sobre um determinado assunto dentro da convenção.


Voltando ao projeto "Desenvolver uma aplicação web para chatbot com ia integrada ao whatsapp"

Para IA do chatbot como sugestão avaliar:
  - API
    - ChatGPT
    - Gemini
    - Open Router
   
Para integração com Whatsapp avaliar:
  - API oficial
      (menor risco de bloqueio de numero, mais estavel, tem custo)
  - API não oficial/Self-hosted/QR Code
      (risco de bloqueio de numero, menor estavel, não tem custo)

Fluxo da interação com o usuário
  - Recebimento da mensagem do whatsapp
  - Criação do prompt pelo backend
  - Chamada da API de IA
  - Recebimento da resposta pelo backend
  - Envio da resposta ao usuário



Fontes
1.	Como Configurar Webhooks na WhatsApp Business API: Guia Técnico Completo – Artigo técnico de Micael Garcez detalhando a implementação de webhooks12.
2.	Como Criar um Chatbot do WhatsApp em 2026 (Sem Programação) – Guia do blog Wiz Message (disponível em wizmessage.com) sobre ferramentas no-code e IA34.
3.	Como configurar um servidor node que responderá às mensagens do WhatsApp? – Discussão técnica na comunidade r/node do Reddit56.
4.	Como criar um Chatbot de WhatsApp DO ZERO (IA Local + Ollama + APIDOG) – Tutorial em vídeo do canal Gabuldev no YouTube78.
5.	Melhores APIs de WhatsApp em 2026: comparativo completo – Artigo analítico do Blog da Zapster API (zapsterapi.com). O texto cita links relacionados como https://blog.zapsterapi.com/post/api-oficial-whatsapp-vs-nao-oficial-qual-escolher910.
6.	TCC II: Chatbot de Serviços Integrado ao WhatsApp: Um Comparativo de Modelos de IAs – Monografia acadêmica de Marcos Vinicius Pereira Lemes para a graduação em Engenharia da Computação na PUC Goiás (2025)11.
7.	Termo de Referência Versão 1 - Projeto Piloto Canal de Atendimento (0158088) – Documento oficial da AgSUS (Agência Brasileira de Apoio à Gestão do SUS). Site institucional: http://www.agenciasus.org.br12.
8.	What is the difference between Dialogflow bot framework vs Rasa nlu bot framework? – Discussão no fórum Stack Overflow. O link direto citado no documento é https://stackoverflow.com/q/473884971314.
9.	WhatsApp Bot Profissional 2026: Estrutura Anti-Ban com Baileys e Node.js – Vídeo técnico do canal CodigoPraticoOficial no YouTube focado em bibliotecas leves e integração com IA via Open Router1516.


prompts
Gostaria de desenvolver uma aplicação web para chatbot com ia para uma empresa.
Basicamente a o chatbot deve atender a pessoa que esta entrando em contato, entender a demanda e direcionar ela para um setor ou diretamente para uma pessoa.
O chatbot vai fazer o papel de uma telefonista passiva de uma empresa.
No final, na hora de direcionar para um atendente ele pode sugeri para pessoa já ir enviado os documentos caso seja necessário, que na hora que o atendente da empresa analisar o caso já veria os documentos, para ir adiantando o caso

Este chat pode ser iniciado a partir de um link na pagina do cliente ou a partir do whatsapp

Este chatbot poderá ser utilizado para mais de uma empresa.
Onde poderemos cadastrar a empresa, seus setores e cada colaborador 

Faça a descrição em lista explicando passo a passo de como este chatbot deve se comportar, descrevendo as suas funcionalidades e alguns casos de uso. 	

Certifique que a interação com o usuário seja simples e intuitiva, de forma que a pessoa esta entrando em contato sinta que é o mais perto possível de um atendimento humano.

 
---
em relação a IA: OpenAI GPT
Explique para um novato como o sistema deve se integrar com a IA.
A IA deve conhecer cada empresa / setor / colaborador.
Para cada nova pessoa que esta entrando em contato a IA deve saber quem indicar para atender
faça a descrição passo a passo, com 2 casos de uso de empresa diferentes de como vão ser as chamada da IA.
Existe um treinamento da IA, ou sempre em cada chamada da IA devo informar os dados da empresa?

