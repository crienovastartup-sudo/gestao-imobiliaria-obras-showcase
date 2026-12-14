# Gestão Imobiliária, Obras e Frota

> **Vitrine.** O código-fonte deste sistema é privado. Este repositório mostra o que o sistema faz.
> Projeto sob gestão de [David Araújo](https://www.linkedin.com/in/davidjaraujo) · INTERA Technology

![Painel](screenshots/01-painel.png)

## O problema

Quem constrói e aluga casas nos EUA lida com terreno, empréstimo de construção, draws, construtoras, inquilinos, garantias e corretores ao mesmo tempo. Planilhas separadas não mostram o lucro real de cada propriedade.

## A solução

Um sistema web que acompanha cada propriedade do terreno à venda ou à locação, com finanças, tarefas e agenda integradas.

## Funcionalidades

**Obras**
- Custo por propriedade: terreno, despesas, depósitos, empréstimo e custo bancário
- Acompanhamento do permit ao Certificate of Occupancy (CO)
- Resultado real na venda: comissão de corretor, custos e lucro
- Propriedades organizadas por grupo de investidores

**Aluguéis**
- Inquilinos, contratos e cobranças
- Chamados de garantia da construtora e de home warranty
- Seguros por propriedade

**Gestão**
- Finanças de pessoa física e jurídica
- Frota de veículos: uso, manutenção e cobranças
- Tarefas, agenda sincronizada com o calendário do celular e log de alterações
- Leitura de documentos com IA para agilizar lançamentos, com fila de pendências e relatório
- Treinamento guiado com voz, por perfil (usuário, supervisor e administrador)
- Interface em português e inglês
- Backups completos e agendados do banco de dados e do código

## Tecnologias

JavaScript · Cloudflare Workers · Cloudflare D1 (SQLite) · Google Apps Script · Gemini API · Google Calendar

## Telas

| Treinamento guiado | Menu |
| --- | --- |
| ![](screenshots/02-treinamento.png) | ![](screenshots/03-menu.png) |

*Valores e nomes ocultados nas imagens.*

## Demonstração

Demonstração com dados fictícios disponível sob solicitação pelo [LinkedIn](https://www.linkedin.com/in/davidjaraujo).

---

**English:** A web system for real estate developers and landlords: construction cost per property from land to sale, permit-to-CO tracking, rentals, tenants and warranty claims, finance, vehicle fleet, tasks, calendar sync, AI document reading and scheduled full backups. Source code is private; demo available on request.
