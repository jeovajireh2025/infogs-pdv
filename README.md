# INFOGS PDV

**Soluções para o seu negócio.** Sistema de caixa (PDV) simples e rápido para pequenos comércios, de qualquer ramo: mercadinho, sorveteria, açaiteria, petshop, barbearia, lan house e outros.

Criado por [Guilherme Silva](https://github.com/jeovajireh2025) para substituir um sistema pago que ele usava na própria lan house. Hoje é usado no dia a dia do comércio dele.

> O código-fonte deste projeto é privado. Este repositório é a vitrine: o que o sistema faz, como foi feito e como ele é por dentro.

## Telas

| Primeiro acesso | Escolha do ramo |
|---|---|
| ![Primeiro acesso](docs/01-primeiro-acesso.png) | ![Escolha do ramo](docs/02-escolha-do-ramo.png) |

| Caixa | Produtos e serviços |
|---|---|
| ![Caixa](docs/03-caixa.png) | ![Produtos e serviços](docs/05-produtos.png) |

![Dashboard](docs/04-dashboard.png)

> Telas de uma lan house de exemplo. Todos os dados são fictícios.

## O que o sistema faz

- **Caixa:** vendas com busca de produto ou serviço, código de barras, quantidade digitada na hora, desconto em R$ ou %, pagamento em dinheiro, Pix ou cartão, troco, abertura e fechamento de caixa.
- **Recibo em PDF** com o nome e a logo da empresa e o nome do cliente (formato cupom 80 mm ou A4).
- **Dashboard** com vendas do dia e do mês, comparativos, gráfico dos últimos 14 dias, formas de pagamento e mais vendidos.
- **Relatórios em PDF e CSV**, por dia ou de mês a mês, com extrato de entradas.
- **Vários ramos:** na primeira abertura o dono escolhe o ramo e o sistema já carrega itens de exemplo.
- **Agenda** (barbearia, petshop e outros): agendamento com mensagem de confirmação e lembrete pelo WhatsApp.
- **Usuários e perfis** (dono e caixa), com login e senhas guardadas com hash e salt.
- **Recuperação de senha por e-mail** com senha temporária de uso único.
- **Backup e importação** em arquivo, inclusive para trazer o histórico de um sistema antigo.
- **Instalador para Windows** (.exe), que funciona sem internet.

## Como foi feito

- **Interface:** HTML, CSS e JavaScript puro (vanilla), escolhido de propósito para dominar os fundamentos da web.
- **PDF:** jsPDF.
- **Versão instalável:** Electron e electron-builder (instalador NSIS para Windows).
- **Segurança de acesso:** SHA-256 com salt e iterações, feito no próprio programa.
- **Recuperação de senha:** função serverless em Node.js (Vercel) com envio de e-mail por SMTP. O pedido é assinado com HMAC, sem banco de dados.
- **Testes:** automatizados no navegador com Playwright.

## Próximos passos

- Migração para React e TypeScript, com o código separado em módulos.
- Licença mensal com liberação automática por Pix.
- Emissão de NFC-e por integração com um emissor.
- Cadastro de clientes e fiado, controle de estoque, despesas e lucro.

## Contato

Guilherme Silva, graduando em Sistemas para Internet na UESPI, Teresina - PI.
GitHub: [@jeovajireh2025](https://github.com/jeovajireh2025)

## Direitos

Todos os direitos reservados. O código-fonte é privado e este projeto não é de uso livre.
