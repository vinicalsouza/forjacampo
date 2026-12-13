# ForjaCampo — Diagnóstico Rápido, Orçamento e Checklist de Campo

Aplicativo web 100% estático (HTML, CSS e JavaScript puro, **sem backend e sem
dependências externas**), instalável no celular como PWA e **offline-first**,
feito para técnicos e prestadores de serviço de campo:

- **Diagnóstico guiado** passo a passo (uma pergunta por vez) que termina em
  causa provável + serviço sugerido;
- **Checklists de campo** padronizados (chegada/levantamento, execução e
  entrega/aceite do cliente);
- **Orçamento na hora**, no local do cliente, a partir do diagnóstico, com
  envio por WhatsApp e PDF (impressão A4);
- **Clientes, catálogo e histórico** salvos **somente no aparelho** do usuário
  (localStorage), com backup em arquivo JSON.

> **Nome provisório:** "ForjaCampo" é nome de trabalho desta fase local.
> Antes de qualquer uso público, o nome passa por verificação de conflitos
> de marca/domínio/redes.

## Privacidade

Nenhum dado sai do aparelho: não há servidor, conta, analytics nem
rastreamento. A guarda dos dados e dos backups é do usuário (ver LICENSE.txt,
item 4).

## Edições

- **Gratuita (teste):** 2 fluxos de diagnóstico, limites de uso (10
  diagnósticos no histórico, 5 orçamentos, 5 clientes, 15 itens de catálogo),
  1 modelo fixo de checklist por tipo e selo discreto no PDF.
- **Completa (pagamento único, sem mensalidade):** todos os fluxos, sem
  limites, modelos completos de checklist + editor de modelos próprios, sem
  selo.

A separação é **por build**: os módulos da edição completa simplesmente **não
existem** no pacote gratuito — não há chave nem flag que destrave. Detalhes em
`README-MANUTENCAO.md`.

**Preço da edição completa: a confirmar.**

## Como rodar

Sirva a pasta do projeto com qualquer servidor estático e abra no navegador
(ex.: `python3 -m http.server 8000`). Passo a passo completo, builds e
validações: ver **README-MANUTENCAO.md**.

## Licença

© 2026 Vinícius Almendanha de Souza / Forja Tech — Todos os Direitos
Reservados. Ver `LICENSE.txt`.
