# Na Hora da Unha — versão PAGA (sem teste grátis)

**Data:** 8 de dezembro de 2026
**Base:** repo `William02lopes/Na-hora-da-unha`, commit `915894e` (versão com trial-gate)
**Checkout Cakto:** https://pay.cakto.com.br/n6py9h3_904848 (produto "Na hora da hunha")
**Preço:** R$ 59,90/mês, acesso liberado só após o pagamento confirmado.

## O que é

Cópia idêntica do app atual, **sem período grátis em lugar nenhum**.
O app atual (com 7 dias grátis) continua como está, para o tráfego
orgânico do TikTok/Instagram. Esta cópia é a que vai rodar nos anúncios:
a pessoa só entra no app depois de pagar.

## Arquivos (preparados, NÃO publicados)

```
pago/
├── README.md        (este arquivo)
├── index.html       (landing paga)
├── painel.html      (painel pago)
├── agendar.html     (idêntico ao original — tela da cliente, sem teste)
└── vercel.json      (idêntico ao original: só {"regions": ["gru1"]})
```

## Mudanças exatas vs. o original

### `index.html` — landing
- Botão principal e botão do bloco de preço: agora vão direto para
  o checkout da Cakto (`https://pay.cakto.com.br/n6py9h3_904848`),
  com o texto "Assinar agora — R$ 59,90/mês". Antes iam para `painel.html`
  com "7 dias grátis".
- "Como funciona", passo 1: "Assine e crie sua conta" (antes: criar conta
  e montar o perfil para o teste).
- Bloco de preço: "Acesso liberado após o pagamento. Pagamento seguro
  via Cakto. Cancele quando quiser." + "Sem período grátis: o acesso é
  liberado após a confirmação do pagamento."
- Botão "Já tenho conta — Entrar no painel" continua para `painel.html`.
- Pixel da Meta `2435623086976392` mantido.

### `painel.html` — painel
- **Removido por completo o trial-gate:** `TRIAL_GATE_URL`,
  `TRIAL_BLOCKED_MSG`, `TRIAL_DAYS`, `sha256Hex`,
  `getDeviceId`, `computeDeviceFingerprint`, `trialGate`,
  `ensureTrialRegistered`, `showTrialBlocked` e `trialGateDone`.
  Nenhuma chamada à Edge Function `trial-gate`.
- **`getStatus()` só olha `sub_start`:** sem assinatura paga, o
  estado é `paywall_no_sub`; com `sub_start` válido (menos de 30 dias),
  `app`; vencida, `paywall_renewal`. `trial_start` é ignorado por
  completo — quem só usou o teste no app grátis **não entra** aqui.
- **`getDaysLeft()`** só conta dias da assinatura; sem assinatura, 0.
- **Tela de paywall:** título padrão "Assinatura necessária" e texto
  "O acesso ao Na Hora da Unha é liberado após o pagamento da
  assinatura de R$ 59,90/mês. Assine pelo botão abaixo usando o mesmo
  e-mail da sua conta." Botão continua indo ao checkout da Cakto.
- **`finishSetup()`:** não cria mais teste nem chama o trial-gate.
  O perfil é criado sem `trial_start`.
- **`push()`:** não grava mais `trial_start` no perfil.
- **`pullAll()` / `checkPay()`:** leem só `sub_start` do banco.
- **`activateSub()`:** continua seguro — só chama `checkPay`, que lê
  `profiles.sub_start`. Não existe mais nenhuma função que libere o
  app sem pagamento.
- **Tela de login:** selo "Acesso pago — R$ 59,90/mês", botão
  "Criar conta", e o aviso de que o acesso é liberado após o pagamento.
- **Tela de setup:** "Concluir perfil" (antes: "Começar período grátis").
- **Selo no topo do app:** "Pro · Nd" (antes: "Nd dias grátis").
- **Bloco de plano no Perfil:** sem assinatura mostra "Assinatura
  necessária"; com assinatura, "Plano Pro ativo" como antes.
- Constante de checkout renomeada de `STRIPE_URL` para `CHECKOUT_URL`
  (mesma URL da Cakto). `goToStripe()` continua passando
  `?email=<e-mail da conta>` para o checkout.
- Pixel da Meta `2435623086976392` mantido. Mesmo Supabase
  (`xqtieypxpcjibexplihg`) e mesmas chaves públicas do original.

### `agendar.html`
- Idêntico ao original. É a tela da cliente (agendamento por link do
  studio) e não tem teste nem paywall — não precisou mudar.

## O que NÃO mudou (de propósito)

- **Mesmo backend Supabase** (`xqtieypxpcjibexplihg`): mesmo banco,
  mesmas chaves, mesmo webhook `cakto-webhook` e mesmos RPCs
  `activate_subscription` / `revoke_subscription`. Nada foi criado
  nem alterado no Supabase.
- **Como o acesso é liberado:** a pessoa paga no checkout da Cakto
  com o **mesmo e-mail da conta**; o webhook da Cakto chama
  `activate_subscription` e preenche `profiles.sub_start`; o painel
  verifica a cada 10 s na tela de paywall (`checkPay`) e libera sozinho.
- **Atenção ao e-mail:** se a pessoa pagar com um e-mail diferente
  do da conta, o webhook não acha o perfil e o acesso não libera.
  O botão do checkout já leva o e-mail da conta (`?email=`), e o
  paywall avisa para usar o mesmo e-mail.
- **Perfis compartilhados:** como o banco é o mesmo, quem pagou
  nesta cópia também teria acesso no app grátis (é a mesma conta
  paga). E quem só fez o teste no app grátis não entra nesta cópia.
  Se um dia quiser separar de verdade (banco/produto distintos),
  aí seria preciso um segundo projeto Supabase e um segundo produto
  na Cakto — não foi feito aqui, e não é necessário para lançar.

## Validação feita

- Sintaxe do JavaScript validada com `node --check` nos 2 scripts
  inline do `painel.html`, 1 do `index.html` e 2 do `agendar.html`:
  todos OK.
- Busca por "7 dias" / "grátis" / "trial" na cópia paga: só restam
  (a) o aviso "Sem período grátis" na landing, que é proposital;
  (b) o rótulo "Receita — últimos 7 dias" no dashboard, que é o
  gráfico de receita, não o teste; (c) comentários no código
  explicando a versão paga; (d) nomes de classe CSS renomeados
  para `plan-badge` / `plan-pill`. Nenhuma oferta de teste visível
  para o usuário.

## Passos para aplicar (nesta ordem)

### 1. Novo repositório no GitHub (sugestão de nome)
- Criar um repositório novo, por exemplo
  `William02lopes/na-hora-da-unha-pago` (ou `Na-hora-da-unha-pago`).
  Não subir por cima do repo atual — o app grátis continua vivo.
- Subir os 4 arquivos desta pasta (`index.html`, `painel.html`,
  `agendar.html`, `vercel.json`) na branch `main`.
- As imagens/vídeo (`logo.webp`, `favicon.png`, `vsl.mp4`,
  `avatar-*.jpg`, `apple-touch-icon.png`) **não estão nesta pasta**:
  copiar do repo original para o novo, senão a landing fica sem
  logo e sem vídeo.

### 2. Novo projeto na Vercel
- Importar o repositório novo na Vercel, como site estático
  (mesmo `vercel.json`, sem framework, sem cron).
- Conferir que o deploy ficou Ready e anotar o domínio
  (ex.: `na-hora-da-unha-pago.vercel.app`).
- **Importante:** o domínio novo é o que vai nos anúncios da
  campanha paga. O domínio antigo continua no app grátis/orgânico.
- O Pixel `2435623086976392` já está no código, então os anúncios
  da campanha paga podem usar o mesmo pixel.

### 3. Conferir o webhook (sem mudar nada)
- O webhook da Cakto já aponta para o Supabase e já libera por
  e-mail, então **não precisa mudar nada** para esta cópia.
- Só confirmar que o produto da Cakto no checkout
  `n6py9h3_904848` é o mesmo que dispara o webhook
  `cakto-webhook` (produto "Na hora da hunha").

## Testes antes de anunciar (fazer nesta ordem)

1. **Não pagante é bloqueado:** criar conta nova no site pago,
   completar o perfil, e confirmar que cai no paywall
   "Assinatura necessária" e **não** entra no app.
2. **Pagamento libera:** pagar R$ 59,90 no checkout com o mesmo
   e-mail da conta, aguardar o webhook (o painel verifica a cada
   10 s) e confirmar que o app libera e `profiles.sub_start`
   fica preenchido no Supabase.
3. **Quem só fez o teste grátis não entra:** entrar na cópia paga
   com um e-mail que só usou o teste no app grátis e confirmar
   que fica no paywall.
4. **Link de agendamento funciona:** com a conta paga, copiar o
   link de agendamento do painel e confirmar que a cliente agenda
   por ele (o `agendar.html` é o mesmo do original).
5. **Botões da landing:** clicar em "Assinar agora" e confirmar
   que abre o checkout da Cakto (e não o painel).

## Risco conhecido

- O bloqueio é no painel, não no link de agendamento: a cliente
  sempre consegue agendar pelo link, mesmo que a profissional
  esteja sem assinatura (o agendamento é a porta de entrada).
  Isso é o mesmo comportamento do app original.
