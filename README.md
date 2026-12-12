# BarberFlow

**Agenda online para barbearias independentes** · Projeto de Luan Cruz

Criei o BarberFlow para que um cliente consiga escolher um serviço e reservar um horário pelo celular enquanto o barbeiro atende outra pessoa. Cada loja tem sua própria página, com identidade visual, equipe, catálogo e horários de funcionamento.

![Painel da Barbearia Horizonte com agenda do dia, atendimentos concluídos e distribuição dos serviços](imagens/painel.png)

> As capturas mostram uma instalação de demonstração com clientes, lojas e valores fictícios. Este repositório apresenta o projeto por meio de imagens e documentação.

## Como funciona uma reserva

O cliente chega pelo link ou QR Code da barbearia. Ele informa nome e telefone, combina serviços e escolhe o profissional. A página calcula a duração total e consulta os horários no fuso da loja. A reserva é gratuita e dispensa a criação de conta.

| Escolha dos serviços | Dia, profissional e horário |
|:---:|:---:|
| <img src="imagens/servicos.png" width="310" alt="Corte e barba selecionados na página móvel"> | <img src="imagens/horarios.png" width="310" alt="Horários disponíveis para um profissional na segunda-feira"> |

No exemplo, corte e barba somam **50 minutos e R$ 75**. Se o horário das 9h for confirmado, o sistema considera também os 10 minutos de intervalo entre atendimentos. Para esse profissional, a próxima reserva pode começar às 10h.

## A rotina da barbearia

O painel mostra os horários do dia, as reservas dos próximos sete dias e o faturamento dos atendimentos concluídos. A equipe pode localizar uma reserva pelo nome, atualizar o atendimento ou cancelar e liberar o horário. Novos agendamentos geram avisos no painel e podem gerar notificações nos dispositivos autorizados.

O responsável configura os serviços, os preços e a jornada de trabalho. Ele também escolhe a foto de capa, o texto de apresentação e as cores da página. O link e o QR Code da loja continuam válidos depois de uma mudança visual.

![Editor de aparência com controles de capa, cores e prévia da página de agendamento](imagens/aparencia.png)

## Decisões de engenharia

| Desafio | Implementação |
|---|---|
| Separar empresas na mesma plataforma | Cada loja usa um banco SQLite próprio. O link identifica a página pública e a sessão autenticada determina a loja nas operações internas. |
| Evitar reservas simultâneas | A aplicação verifica conflitos e grava a reserva na mesma transação. Se duas pessoas disputam um horário, uma recebe a confirmação e a outra pode escolher outro horário. |
| Atender cidades em fusos diferentes | A agenda interpreta o horário local da loja e registra o instante em UTC. |
| Administrar equipes | O administrador da plataforma cria lojas e gerencia acessos. A troca de senha e a revogação invalidam as sessões da conta. |
| Preservar a privacidade dos avisos | A notificação informa que chegou uma reserva. Os dados de contato ficam no painel autenticado da loja. |

## Tecnologias e validação

Desenvolvi a API em **Node.js e Express**, com SQLite, autenticação JWT e processamento de imagens com Sharp. A interface usa HTML, CSS e JavaScript. A aplicação web utiliza manifest e service worker para instalação e Web Push em dispositivos compatíveis.

Os testes de integração cobrem autenticação, isolamento de lojas, agendamentos concorrentes, cancelamento, reagendamento, personalização e envio simulado de notificações. O fluxo de agendamento também foi exercitado em navegadores com tamanhos de tela de celular, tablet e computador.

**Autoria** · Luan Cruz
