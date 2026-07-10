# Constitution — Site Prime Age & Portal White Label Supera

**Versão:** 0.1 (rascunho para validação)
**Owner:** Ricardo Ramos Assunção (FiftyMore)
**Escopo:** `primeage.com.br` (institucional) + camada white label do cliente Supera
**Última atualização:** 2026-07-10

> Este documento é a fonte de verdade para qualquer pessoa ou agente (humano ou IA) que
> desenvolva, revise ou dê manutenção nestas páginas. Em caso de conflito entre um pedido
> pontual e este documento, este documento prevalece — a menos que seja formalmente
> atualizado.

---

## 0. Decisões em aberto (bloqueantes — resolver antes de codar)

Estas são escolhas que mudam a arquitetura. Não avance sem fechá-las.

| # | Decisão | Status | Detalhe |
|---|---|---|---|
| 1 | Estrutura de URL do white label | **Resolvida — subdomínio** (`supera.primeage.com.br`) | Permite theming (cores, logo, contraste) e isolamento de cache/cookies por cliente white label sem retrabalho quando o 2º cliente chegar. Implicação técnica registrada na seção 2.3. |
| 2 | Autenticação do usuário final | Em aberto | Recomendação: WhatsApp passwordless (OTP via link único) gerando **token assinado (JWT) autoverificável**, não sessão de servidor — obrigatório dado o cenário de hospedagem distribuída (item 5). |
| 3 | Origem dos dados de saldo/extrato/parceiros | Resolvida — ver Princípio 1 | Frontend nunca chama Guper direto; sempre via middleware FiftyMore na AWS. |
| 4 | Prazo real vs. escopo | Em aberto | Full stack completo até Rio Innovation Week (início de agosto/26) vs. MVP com dados mockados enquanto o contrato de API middleware↔frontend não está fechado. Torna-se ainda mais crítico com o item 5. |
| 5 | Hospedagem distribuída | **Resolvida — decisão registrada** | Middleware ("cérebro" da regra de resgate/ganho) em AWS. Frontend provavelmente na Hostinger, **fora** da infraestrutura AWS. Ver seção 2.4 para as implicações arquiteturais. |
| 6 | Tipo de plano Hostinger (estático/SPA vs. VPS com Node) | Em aberto — assumindo estático/SPA por padrão | Determina se o frontend pode ter qualquer lógica de servidor própria (BFF) ou é 100% client-side puro chamando a API AWS diretamente do navegador. Confirmar com o time antes de travar a arquitetura de auth. |
| 7 | Autoridade de DNS (Hostinger vs. Route 53) | Em aberto | Se a API AWS precisar de certificado ACM para um subdomínio (`api.primeage.com.br`), a validação DNS precisa ser gerenciável — decidir se a zona DNS fica no Hostinger ou migra para Route 53, mesmo com o site continuando hospedado no Hostinger. |

---

## 1. Princípios não-negociáveis

### 1.1 O frontend nunca fala diretamente com a Guper
Toda consulta de saldo, extrato, parceiros ou qualquer dado do usuário passa por:

```
Página Supera (frontend, Hostinger) → API do middleware FiftyMore (AWS) → Guper
```

Motivos:
- A Guper é fonte da verdade contratual; expor credenciais/tokens dela no navegador do
  usuário é uma superfície de ataque desnecessária.
- Centraliza regras de negócio (ex: "Regra do Neto", travas de desconto, cálculo de
  Pratas) num único lugar auditável — o middleware — em vez de duplicá-las no frontend.
- Permite cache, rate limiting e monitoramento no ponto certo.
- **Com frontend e middleware em provedores diferentes (Hostinger vs. AWS), este
  princípio deixa de ser só boa prática de segurança e passa a ser a única forma
  tecnicamente viável de integração** — não existe rede privada compartilhada entre os
  dois ambientes. Toda comunicação é obrigatoriamente HTTPS público, autenticado e
  sujeito a CORS (ver seção 2.4).

Se, por qualquer motivo de prazo, o time decidir que o MVP vai chamar a Guper direto do
frontend como atalho temporário, isso deve ser:
1. Documentado explicitamente como dívida técnica com data de expiração.
2. Aprovado por escrito por Ricardo, não assumido silenciosamente por quem codar.

### 1.2 Toda tela que exibe dado pessoal exige sessão autenticada
Nenhuma tela de saldo, extrato ou histórico é acessível sem um token de sessão válido,
originado do fluxo WhatsApp. Nunca inferir identidade por QR code sozinho, CPF na URL,
ou qualquer parâmetro adivinhável.

Dado o cenário de hospedagem distribuída, essa sessão **não pode depender de estado
guardado num servidor do lado do frontend** (porque, no cenário padrão assumido, não há
servidor do frontend — é conteúdo estático/SPA servido pela Hostinger). O token deve ser
**autoverificável** (ex: JWT assinado pelo middleware), com expiração curta, enviado em
cada chamada à API. Nenhum segredo de longa duração (API key fixa, credencial de
serviço) pode existir no código do frontend, porque tudo que roda no navegador é
publicamente legível.

### 1.3 Acessibilidade não é feature, é requisito de aceite
O público-alvo (perfil mapeado: 89% feminino, 67-82 anos, adaptação digital variável)
torna isto crítico, não decorativo. Nenhuma tela vai para produção sem passar no
checklist da seção 4.

### 1.4 LGPD e minimização de dado
- Nenhum dado sensível completo (CPF inteiro, endereço completo) trafega ou é exibido no
  frontend. Seguir o padrão já definido nos materiais do projeto: fragmentos
  criptografados (nome + 3 dígitos do CPF), cruzamento real só no backend.
- Dados do usuário residem na Guper; o que existe no lado FiftyMore/middleware é a chave
  de referência, não a base completa (conforme já respondido no FAQ do projeto).

### 1.5 Nomenclatura e tom são parte da especificação, não só do design visual
- O termo institucional é **"Pratas"**, não "pontos" ou "bônus" — exceto quando o
  conteúdo está deliberadamente fazendo a transição pedagógica combinada com o SUPERA
  ("seu bônus agora é Prata"). Ver seção 5.
- Qualquer copy nova (textos de erro, botões, tooltips) deve ser revisada com esse
  glossário em mente antes de ir ao ar.

---

## 2. Arquitetura de páginas

### 2.1 `primeage.com.br` — Institucional
Objetivo: apresentar o conceito Prime Age para prospects B2B (futuros clientes white
label) e stakeholders — não é a tela operacional do usuário final 50+.

Conteúdo mínimo:
- O que é a Economia Prateada / a oportunidade (dado: R$ 2 trilhões, 40% de abandono em
  programas tradicionais).
- Como funciona o motor de fidelidade (precificação dinâmica por idade, Pratas,
  cashback, retorno B2B).
- Arquitetura em 3 pilares (se aplicável ao público institucional: consultoria +
  plataforma + ecossistema de mercado).
- Seção **"Parceiros"** com cards/banners por cliente white label ativo. Cada banner
  linka para a respectiva página de camada (ex: banner "SUPERA" → página Supera).
- Contato comercial.

Público: leigo/curioso a decisor de negócio. Não precisa seguir os requisitos de
acessibilidade extrema da seção 4 (mas deve seguir WCAG AA como boa prática padrão).

### 2.2 `supera.primeage.com.br` — portal operacional do aluno
Objetivo: ferramenta de uso real pelo aluno 50+ do SUPERA. Este é o ambiente crítico em
termos de acessibilidade e segurança. O banner "Parceiros" da página institucional aponta
para este subdomínio.

Conteúdo mínimo (conforme pedido + material de reunião):
- **Identidade visual do SUPERA** ("cara e cores do SUPERA" — já definido em reunião como
  requisito do white label), mantendo o motor técnico Prime Age por trás.
- **Painel de recados / publicações** — mural simples, estático ou vindo de um CMS leve,
  para avisos da unidade.
- **Links de vídeo** — conteúdo educativo/institucional (ex: boas-vindas, explicação de
  parceiros), sem exigir download de app.
- **Saldo de Pratas** — card em destaque, fonte grande, atualizado via middleware.
- **Extrato/movimentações** — lista simples de acúmulos e resgates, com data e origem
  (aula, compra, indicação, etc.), linguagem não-técnica.
- **Parceiros para troca de pontos** — organizados por frequência de uso, replicando a
  lógica já definida em reunião:
  - Alta frequência (diário): padaria, farmácia, pet shop.
  - Média frequência (semanal): hortifrúti, supermercado.
  - Baixa frequência (mensal): ótica, laboratório, cinema, cafeteria.
  Cada parceiro exibe: nome, categoria, desconto/benefício aplicável, distância/local
  físico se relevante.

Fora de escopo nesta fase (a menos que revisado): resgate transacional (efetivar troca
de pontos) diretamente pelo site — a reunião indica que o resgate acontece no PDV via
QR code; o site é consulta, não checkout.

### 2.3 Implicações técnicas da decisão de subdomínio (item 1)

Registrar como pré-requisito de infraestrutura, não como detalhe de última hora:

- **Certificado SSL wildcard** (`*.primeage.com.br`) ou emissão automatizada por
  subdomínio (ex: ACM + Route 53 na AWS), para não depender de gerar certificado manual
  a cada novo cliente white label.
- **DNS wildcard ou registro explícito por subdomínio** configurado na conta AWS que
  hospeda o domínio — decidir se o roteamento é wildcard (`*.primeage.com.br` →
  aplicação multi-tenant que resolve o tema pelo host) ou registro individual por
  cliente (mais manual, mas mais simples de isolar).
- **Arquitetura de theming multi-tenant**: a aplicação deve resolver marca/cores/logo a
  partir do subdomínio de origem da requisição (ex: `supera.` → tema SUPERA), não por
  configuração hardcoded. Isso evita reescrever a aplicação inteira quando o 2º cliente
  white label for onboardado.
- **Cookies/sessão não precisam ser compartilhados** entre `primeage.com.br` e
  `supera.primeage.com.br` — são públicos com objetivos distintos (institucional vs.
  autenticado). Não desenhar autenticação cross-subdomain a menos que surja um caso de
  uso real para isso.

### 2.4 Hospedagem distribuída — Frontend (Hostinger) x Middleware (AWS)

Decisão registrada: o middleware, com a inteligência de fator de resgate/ganho de
pontos por estabelecimento, roda inteiramente na AWS. O frontend (institucional +
Supera) muito provavelmente ficará hospedado na Hostinger, **fora** da infraestrutura
AWS. Isso muda o desenho de três formas concretas:

1. **Toda comunicação frontend↔middleware é HTTPS público, nunca rede privada.**
   Não existe VPC, security group ou rede interna compartilhada entre Hostinger e AWS.
   A API do middleware precisa estar exposta publicamente (via API Gateway, por
   exemplo), protegida por autenticação e HTTPS — não por "estar numa rede fechada".

2. **CORS é obrigatório e deve ser restritivo.** O middleware deve liberar
   `Access-Control-Allow-Origin` apenas para os domínios exatos do frontend
   (`https://primeage.com.br`, `https://supera.primeage.com.br`), nunca `*`. Isso vale
   também para qualquer ambiente de staging/homologação — usar origem explícita, não
   wildcard, mesmo em teste.

3. **O frontend é, por padrão, tratado como 100% client-side (SPA/estático).**
   Assume-se que o plano Hostinger não roda um processo de servidor Node.js dedicado
   (cenário mais comum em hospedagem compartilhada). Consequência prática:
   - Não pode existir nenhuma lógica de "backend for frontend" (BFF) escondendo
     segredos — tudo que o navegador carrega é público.
   - A URL base da API (ex: `https://api.primeage.com.br`) deve ser configurável por
     ambiente (dev/staging/produção) via variável de build, não hardcoded.
   - Se, na prática, o plano Hostinger contratado suportar Node.js (VPS), esta
     suposição deve ser revisada e a arquitetura pode ganhar uma camada BFF leve — mas
     isso precisa ser uma decisão explícita, não descoberta durante o desenvolvimento.

4. **Certificado SSL e DNS exigem coordenação entre os dois provedores.** Se a API do
   middleware usar um subdomínio próprio (ex: `api.primeage.com.br`) com certificado
   ACM na AWS, a validação desse certificado exige registros DNS específicos. Definir
   antecipadamente se a zona DNS do domínio `primeage.com.br` continua no Hostinger
   (exigindo inserção manual/pontual de registros de validação) ou migra para
   Route 53 (permitindo automação completa do lado AWS), mesmo que o site em si
   continue servido pela Hostinger.

5. **Dois pipelines de deploy independentes.** Frontend e middleware não compartilham
   ambiente de CI/CD, o que reforça a necessidade do contrato de API formal entre os
   times (já listado como pendência do projeto) — sem ele, o time de frontend não tem
   como desenvolver contra um contrato estável, e qualquer mudança de schema no
   middleware quebra o frontend silenciosamente até o próximo deploy manual de
   verificação.

---

## 3. Modelo de dados e integração (contrato mínimo com o middleware)

O frontend deve poder consumir, via API do middleware FiftyMore (nunca Guper direto):

| Recurso | Método esperado | Observação |
|---|---|---|
| Autenticação | Iniciar sessão via token recebido por WhatsApp | Token de curta duração, single-use ou com expiração curta |
| Saldo atual | GET saldo do usuário autenticado | Exibir em Pratas, não em "pontos" |
| Extrato/movimentações | GET lista paginada, com tipo (acúmulo/resgate), origem, data | Paginação simples, sem infinite scroll agressivo |
| Lista de parceiros | GET parceiros ativos, com categoria de frequência | Pode ser cacheado (não é dado sensível por usuário) |
| Conteúdo do mural/vídeos | GET conteúdo da unidade | Pode vir de CMS separado, não necessariamente da Guper |

Este contrato precisa ser validado e formalizado com a consultoria AWS antes da
implementação — está listado no seu projeto como pré-requisito pendente.

---

## 4. Checklist de acessibilidade (obrigatório para a camada Supera)

Baseado em WCAG 2.1 AA e nos requisitos já levantados nos materiais do projeto:

- [ ] Contraste mínimo de **4.5:1** em todo texto (critério WCAG 1.4.3).
- [ ] Suporte a redimensionamento de texto até **200%** sem quebra de layout.
- [ ] Fonte-base do corpo do texto **≥ 18px** (evitar fontes pequenas por padrão).
- [ ] Alvos de toque (botões, links) **mínimo 48x48dp**.
- [ ] Sem dependência de hover — tudo funcional por toque/clique direto.
- [ ] Sem timeout agressivo de sessão sem aviso prévio e opção de estender.
- [ ] Linguagem simples, frases curtas, sem jargão técnico ("saldo" em vez de "balance",
      "trocar pontos" em vez de "resgatar via marketplace").
- [ ] Compatibilidade com leitor de tela (labels em botões e imagens, ordem de foco
      lógica).
- [ ] Nenhuma ação crítica depende só de cor (ex: erro não pode ser só "texto vermelho",
      precisa de ícone/texto explicativo).
- [ ] Testar com pelo menos 1 usuário real do perfil 67-82 anos antes de lançar, se
      possível — não só validação técnica automatizada.

---

## 5. Glossário e tom de voz

| Termo institucional | Não usar | Contexto |
|---|---|---|
| Pratas | pontos, bônus (exceto na fase de transição pedagógica) | Moeda do programa |
| Trocar / Resgatar | "sacar", "comprar" | Ação de usar Pratas |
| Parceiro | "loja", "fornecedor" | Estabelecimento credenciado |
| Prime Age | — | Nome do motor/plataforma, sempre em conjunto com a marca do cliente white label (ex: "Prime Age by Fifty More" ou apenas branding do cliente na camada operacional) |

Tom: acolhedor, direto, sem infantilizar. Evitar excesso de emojis ou linguagem
"jovem/gamer" que soe artificial para o público 50+.

---

## 6. Fora de escopo desta constitution

- Especificação de UI/wireframe pixel-a-pixel (fica em documento de design separado).
- Contrato de API detalhado middleware↔Guper (pertence ao time AWS).
- Precificação/comercial da MOU com SUPERA (documento jurídico separado).

---

## 7. Como revisar este documento

Qualquer mudança nos princípios da seção 1 exige aprovação explícita de Ricardo. Mudanças
de conteúdo (seções 2, 5) podem ser propostas por qualquer membro do time, mas registradas
com data e motivo nesta versão do arquivo.
