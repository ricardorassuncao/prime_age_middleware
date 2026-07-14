# Constitution — Site Prime Age & Portal White Label Supera

**Versão:** 0.3 (revisão após eliminação da área autenticada — 13/07/2026)
**Owner:** Ricardo Ramos Assunção (FiftyMore)
**Escopo:** `primeage.com.br` (institucional) + camada white label do cliente Supera
**Última atualização:** 2026-07-13

> Este documento é a fonte de verdade para qualquer pessoa ou agente (humano ou IA) que
> desenvolva, revise ou dê manutenção nestas páginas. Em caso de conflito entre um pedido
> pontual e este documento, este documento prevalece — a menos que seja formalmente
> atualizado.

---

## 0. Decisões em aberto (bloqueantes — resolver antes de codar)

Estas são escolhas que mudam a arquitetura. Não avance sem fechá-las.

| # | Decisão | Status | Detalhe |
|---|---|---|---|
| 1 | Estrutura de URL do white label | **Reaberta para reconsideração (13/07/2026)** | Motivo original (isolamento de cookie/sessão por cliente) não existe mais, já que não há autenticação no frontend (ver item 2). Argumentos que ainda sustentam subdomínio: (a) theming por cliente branco — hoje replicável via path também, argumento mais fraco; (b) possibilidade futura de um cliente apontar domínio próprio via CNAME para seu subdomínio Prime Age — só viável com subdomínio, não com path. Contra: custo de SSL wildcard + coordenação DNS (item 7) fica proporcionalmente mais caro para um site agora simples/estático. Decisão pendente de confirmação explícita de Ricardo. |
| 2 | Autenticação do usuário final | **Resolvida por eliminação (13/07/2026)** | Não haverá login nem sessão autenticada no frontend. Saldo, extrato e resgate via WhatsApp/Guper nativo. Ver Princípio 1.2. |
| 3 | Origem dos dados de saldo/extrato/parceiros | Resolvida — ver Princípio 1 e seção 3.1 | Frontend nunca chama Guper direto; sempre via middleware FiftyMore na AWS. Middleware calcula pontos e envia à Guper via API de evento externo. Saldo/extrato deixam de ser consumidos pelo frontend (ver item 2). |
| 4 | Prazo real vs. escopo | Em aberto — porém escopo do frontend caiu bastante | Full stack completo até Rio Innovation Week (início de agosto/26) vs. MVP com dados mockados. A eliminação da área logada reduz risco de prazo, mas ainda depende do contrato de API middleware↔Guper para o mural/parceiros. |
| 5 | Hospedagem distribuída | **Resolvida — decisão registrada** | Middleware ("cérebro" da regra de resgate/ganho) em AWS. Frontend provavelmente na Hostinger, **fora** da infraestrutura AWS. Ver seção 2.4 para as implicações arquiteturais. |
| 6 | Tipo de plano Hostinger (estático/SPA vs. VPS com Node) | Em aberto, porém menos crítico agora | Sem área autenticada, a exigência de BFF no frontend cai bastante — um site estático simples atende. Ainda vale confirmar o plano para decidir se algo além de HTML/CSS/JS estático é necessário. |
| 7 | Autoridade de DNS (Hostinger vs. Route 53) | Em aberto | Se a API AWS precisar de certificado ACM para um subdomínio (`api.primeage.com.br`), a validação DNS precisa ser gerenciável — decidir se a zona DNS fica no Hostinger ou migra para Route 53, mesmo com o site continuando hospedado no Hostinger. |
| 8 | Estrutura para múltiplas unidades de um mesmo cliente (ex: Tijuca, Grajaú, Copacabana, Botafogo) | **Resolvida** | Unidade não é subdomínio — é atributo de rota/conteúdo público (mural, parceiros). Ver seção 2.5. |
| 9 | Identificação do cliente no ponto de resgate — QR code + Lambda vs. telefone informado no caixa | **Encaminhado para QR code, não 100% fechado** | Reunião de 13/07/2026 menciona "código de resposta rápida" (QR code) para validar desconto e debitar saldo — reverte a indicação anterior de identificação por telefone (reunião de 02/07). Fonte é resumo condensado, não transcrição completa. Confirmar antes de especificar qualquer tela/lógica de leitura de QR. Ver seção 3.1. |
| 10 | Schema real de `POST /api/connect/auth` da Guper | **Moot — não aplicável** | Sem login no frontend (item 2), este endpoint não precisa mais ser especificado para uso do frontend. Pode ainda ser relevante para a Guper internamente, fora do escopo deste documento. |
| 11 | Significado exato de "sistema de integração" e "infraestrutura de serviços web" (termos usados no resumo da reunião de 13/07) | Em aberto — suposição registrada | Assumindo "sistema de integração" = Guper e "infraestrutura de serviços web" = AWS, mas o resumo é vago e pode estar mascarando qual sistema faz o quê. Confirmar antes de tomar decisão de arquitetura baseada nesses termos. |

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

### 1.2 Não há mais área autenticada no frontend (decisão de 13/07/2026)

**Atualização importante:** ficou definido em reunião de 13/07/2026 que **toda a
comunicação do aluno com saldo, extrato e resgate de cupom acontece via WhatsApp**,
usando a camada nativa da Guper (incluindo a IA conversacional dela, já confirmada na
reunião técnica de 02/07). **Não haverá login, sessão autenticada ou exibição de dado
pessoal (saldo, extrato) no frontend do Prime Age/Supera.**

Isso substitui o desenho anterior deste documento (que prescrevia JWT, token de sessão
via WhatsApp, e telas de saldo/extrato no site). O princípio de segurança abaixo
permanece registrado por precaução — caso alguma tela de dado pessoal seja reintroduzida
no futuro — mas **não se aplica a nenhuma tela prevista hoje**:

> Se, no futuro, qualquer tela do frontend voltar a exibir dado pessoal (saldo, extrato,
> histórico), ela exige sessão autenticada por token autoverificável (JWT), nunca por QR
> code sozinho, CPF na URL ou parâmetro adivinhável — e nunca por estado de servidor do
> lado do frontend, dado o cenário de hospedagem distribuída (Hostinger + AWS).

**Implicação direta:** os itens #2 e #10 da tabela de decisões (seção 0) ficam
resolvidos por eliminação do problema, não por especificação de solução — não é mais
necessário desenhar token, expiração ou schema de login.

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

### 2.2 `supera.primeage.com.br` — portal público do aluno (sem login)
Objetivo revisado após a decisão de 13/07/2026: **não é mais uma "área do aluno"
autenticada** — é uma página pública informativa e de apoio, sem exibir dado pessoal de
ninguém. Saldo, extrato e resgate de cupom acontecem inteiramente via WhatsApp
(camada nativa Guper). O banner "Parceiros" da página institucional aponta para este
subdomínio.

Conteúdo mínimo (revisado):
- **Identidade visual do SUPERA** ("cara e cores do SUPERA" — já definido em reunião como
  requisito do white label), mantendo o motor técnico Prime Age por trás.
- **Painel de recados / publicações** — mural simples, estático ou vindo de um CMS leve,
  para avisos da unidade.
- **Links de vídeo** — conteúdo educativo/institucional (ex: boas-vindas, explicação de
  como funciona o programa), sem exigir download de app.
- **Diretório público de parceiros** — organizado por frequência de uso, replicando a
  lógica já definida em reunião:
  - Alta frequência (diário): padaria, farmácia, pet shop.
  - Média frequência (semanal): hortifrúti, supermercado.
  - Baixa frequência (mensal): ótica, laboratório, cinema, cafeteria.
  Cada parceiro exibe: nome, categoria, tipo de benefício disponível, distância/local
  físico se relevante. **Este diretório é público e genérico — não mostra saldo, cupom
  ou qualquer dado do usuário específico**, por isso não exige autenticação nem viola o
  Princípio 1.2.
- **Chamada clara para o WhatsApp** como único canal para consultar saldo, extrato e
  resgatar cupons — ex: botão/link "Fale com a gente no WhatsApp para ver seus pontos".

Removido desta fase (substituído por WhatsApp): card de saldo, tela de extrato,
qualquer fluxo de login. Se precisar reintroduzir no futuro, revisar o Princípio 1.2.

Fora de escopo nesta fase: resgate transacional diretamente pelo site — o resgate
acontece no PDV, provavelmente via código de resposta rápida (QR code), conforme
indicado na reunião de 13/07/2026 (ver ⚠️ na seção 3.1, que reavalia a discrepância
anterior entre QR code e identificação por telefone).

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

### 2.5 Múltiplas unidades dentro de um mesmo cliente white label

**Distinção importante:** "unidade" (Tijuca, Grajaú, Copacabana, Botafogo) não é o mesmo
conceito que "cliente white label". Subdomínio é reservado para clientes/marcas
distintas (ex: Supera vs. um futuro cliente com identidade visual e contrato próprios).
Unidade é um atributo dentro de um mesmo cliente — mesma marca, mesmo contrato (MOU),
mesma identidade visual.

**Modelo adotado:**

| Camada | Unidade entra como | Exemplo de URL |
|---|---|---|
| Área autenticada (saldo, extrato, parceiros) | Atributo do usuário/sessão, resolvido pelo middleware — **não aparece na URL** | `supera.primeage.com.br/minha-conta` |
| Área pública (mural, recados, vídeos, parceiros locais) | Rota dentro do mesmo app/subdomínio | `supera.primeage.com.br/tijuca`, `/grajau`, `/copacabana`, `/botafogo` |

Motivos para não usar subdomínio por unidade:
- As Pratas pertencem à pessoa, não à unidade — se o aluno migra de unidade, o saldo
  não pode ficar "preso" a um subdomínio.
- Evita multiplicar custo de SSL/DNS/theming (decisão que evitamos ao escolher path
  para unidade) para um problema que não existe — não há identidade visual diferente
  entre unidades da mesma rede.
- Rotas por unidade são baratas de adicionar (nova linha numa tabela de unidades no
  banco/config), o que é um argumento direto para a apresentação ao conselho da Supera
  sobre escalar para mais unidades.

Justificativa de negócio para a rota pública por unidade (não é só técnica):
- Material físico (quadro de aviso) já mencionado em reunião como fixado por unidade,
  com QR code apontando para conteúdo daquela unidade especificamente.
- Comunidades de WhatsApp por unidade que crescem organicamente ("grupo Tijuca" →
  "grupo Tijuca + Grajaú").

**Implicação para o modelo de dados (seção 3):** a API do middleware precisa expor
`unidade` como atributo do perfil do usuário (para filtrar parceiros por proximidade) e
como parâmetro de consulta para o conteúdo público do mural/vídeos por unidade.

**Não resolvido intencionalmente:** se a rede Supera expandir para franqueados de outros
donos (fora das 4 unidades desta franqueada), a pergunta sobre subdomínio por unidade
pode voltar a fazer sentido, porque nesse cenário cada franqueado pode ter contrato e
até identidade visual próprios — mais parecido com "cliente white label" do que com
"unidade". Revisar quando/se esse cenário se concretizar.

---

## 3. Modelo de dados e integração (contrato mínimo com o middleware)

### 3.1 Modelo de integração confirmado com a Guper (reunião técnica 02/07/2026)

Fonte: alinhamento entre FiftyMore (Marcelo, Ricardo) e Guper (Kim Lima, Roney Almeida).
Confirma e detalha o Princípio 1.1.

- **Guper é o "coração"**: processa saldo, extrato, CDP (cadastro/histórico do cliente) e
  dispara mensagens WhatsApp. **Toda a inteligência dinâmica de negócio (regras por
  faixa etária, intercâmbio geracional, regras específicas Prime Age) roda fora, na
  camada FiftyMore/AWS** — não na Guper.
- **Modelo de cálculo confirmado**: o middleware calcula o valor final de pontos
  (considerando idade, tipo de transação, etc.) e envia para a Guper via **API de
  "evento externo"**, que credita o saldo e dispara a régua de mensagens configurada.
  A Guper não decide a regra de negócio — só registra o resultado e comunica.
- **Conceito de "política" (policy)**: cada regra de onde/como um saldo pode ser usado é
  modelada na Guper como uma política — define valor, restrições de uso (ex: pontos
  ganhos no supermercado só resgatáveis no supermercado, ou política de intercâmbio
  entre estabelecimentos). Relevante para o modelo de dados do middleware: cada
  parceiro/categoria de resgate deve mapear para uma política Guper correspondente.
- **Modelo de resgate confirmado: cupons**, não "desconto direto genérico". Cada
  parceiro emite lotes de cupons de valor fixo (ex: 200 Pratas = cupom de 10% de
  desconto no mercado); o parceiro solicita reposição de lote conforme consome. Mais
  simples de entender pelo usuário e preserva a margem individual de cada lojista.
- **Identificação do cliente no estabelecimento parceiro — CONFIRMADO NA REUNIÃO
  COMO SIMPLES, SEM QR CODE**: a Guper suporta telefone, e-mail ou CPF como
  identificador. Para este público, **telefone foi o identificador recomendado** (Ricardo)
  — CPF é pouco lembrado de cabeça, e-mail não é confiável. O WhatsApp envia esse
  identificador na própria mensagem, e o cliente informa verbalmente/digitado no caixa
  do estabelecimento. **Não há menção, nesta reunião, a leitura de QR code no PDV.**
- **Ativação inicial via WhatsApp com opt-in**: a base de 570 alunos será "tombada"
  (carregada em lote) — não há autocadastro. A primeira ativação ocorre em sala de
  aula/evento físico, com QR code apontando para um formulário de opt-in simples
  (nome + confirmação). A partir daí, toda comunicação segue via WhatsApp com links.
- **APIs disponíveis na Guper** (confirmar detalhes em
  https://developers.guper.co/pt-BR/api-reference/): consulta de saldo, resgate de
  saldo, forçar acúmulo (evento externo), extrato/reward balance, consulta/criação de
  cliente (CDP), API de formulário (dispara campanha ao submeter), configuração de
  campanhas e políticas, templates de WhatsApp.
- **Observação prática**: a documentação da Guper foi descrita pelo próprio time deles
  como preparada para ser lida por ferramentas de IA (ex: apontar um agente como
  Claude Code diretamente para a doc ao especificar o contrato de API do middleware).

### ⚠️ Discrepância a resolver — QR code vs. identificação por telefone

O material de pitch (`_2026-07-07__03_Supera_Prime_Age.pdf`, slides "Protetor de
Margem" e "Arquitetura da Confiança") descreve um fluxo de **QR code escaneado no
PDV**, com validação de idade via AWS Lambda e anonimização criptografada do CPF no
próprio QR. A reunião técnica com a Guper (02/07/2026) descreve um fluxo mais simples
e já nativo da plataforma: **identificação por telefone informado no caixa**, sem QR
nem Lambda de validação.

Estes são dois desenhos técnicos diferentes para o mesmo problema. **Atualização de
13/07/2026:** o resumo da reunião mais recente indica *"código de resposta rápida"*
(QR code) como mecanismo de validação de desconto e débito de saldo — o que aponta
para o modelo do pitch deck, não o modelo de telefone discutido em 02/07 com o Roney.
**Status: encaminhado para QR code, mas não totalmente fechado** — esta informação vem
de um resumo condensado, não da transcrição completa da reunião de 13/07. Antes de
especificar a tela de identificação no PDV ou qualquer lógica de leitura de QR no
frontend/backoffice, **confirmar explicitamente se o "código de resposta rápida"
mencionado é de fato QR code escaneado (como no pitch deck) e se ainda envolve
validação de idade via Lambda, ou se é uma simplificação diferente das duas descrições
anteriores.**

### 3.2 Escopo de parceiros no piloto — só resgate, não acúmulo

Confirmado na reunião: *"Esse parceiro só resgata, não vai dar ponto para ninguém"*.
No piloto da Tijuca, os 15 parceiros já mapeados são **exclusivamente pontos de
resgate** (o aluno troca Pratas por cupom). O acúmulo de Pratas nesta fase vem
inteiramente de dentro do SUPERA (mensalidade em dia, matrícula, indicação, frequência,
notas). O modelo de "cross" — ganhar pontos comprando no parceiro e gastando no
SUPERA, e vice-versa — é visão de fase 2+, não do piloto.

**Implicação para a seção 2.2:** a tela "parceiros para troca de pontos" no piloto exibe
apenas opções de resgate (cupons), não indica que o aluno "ganha" pontos comprando
nesses estabelecimentos. Evitar copy que sugira acúmulo em parceiros nesta fase, para
não gerar expectativa que ainda não existe.

### 3.3 Mapeamento de endpoints Guper identificados (levantamento — requer validação)

Levantamento feito diretamente na documentação da Guper (não verificado por mim de forma
independente, já que o site bloqueia acesso automatizado — ver seção 8). Documentado
aqui como ponto de partida técnico, **não como contrato fechado**.

| Necessidade | Endpoint Guper | Chamado por |
|---|---|---|
| Token de integração (app-level) | `GET /api/connect/token` (Connect > API > Get-token), autenticado com `x-guper-apikey` + `x-guper-apisecret` | Middleware — deve ser **cacheado e renovado**, não solicitado a cada requisição do usuário |
| Login do usuário final | `POST /api/connect/auth` (Connect > User > Auth) → retorna `personId` | Middleware — **ver ⚠️ abaixo, schema real do corpo da requisição não confirmado** |
| Sessão de longa duração (opcional) | `GET /api/connect/authToken/byPerson/{personId}` (token de 30 dias) | Middleware, uso interno — nunca repassar este token ao frontend |
| Checar se login está ativo | `GET /api/connect/user/{personId}` (campo `disabledAt`) | Middleware |
| Dados cadastrais (nome, e-mail, telefone) | `GET /api/register/person/{idPerson}` (Register > Pessoa > Get) | Middleware |
| Saldo consolidado | `GET /api/loyalty/report/rewardBalances/person/{person}` — retorna `total`, `available`, `expired`, `canceled`, `used`, e `byWallet` com tipo `point` ou `monetary` | Middleware |
| Extrato (inferido, sem endpoint literal "extrato") | `GET /api/loyalty/cards/full` (Loyalty > Cartões > Card-full-data) — array `flow` por card, com filtro `q[customerId][operator]=value` e paginação `p`/`e` | Middleware |
| Detalhe de uma transação específica | `GET /api/loyalty/transaction/{TID}` | Middleware, sob demanda |

**Achado positivo a validar:** o campo `byWallet` distinguindo `point` vs. `monetary`
mapeia naturalmente para a distinção já prevista no projeto entre **Pratas** (pontos) e
**Cashback** (dinheiro) — se confirmado com dado real de sandbox, evita reinventar essa
separação na camada FiftyMore.

**⚠️ Não confirmado — verificar antes de fechar a arquitetura de autenticação:**
O levantamento descreve `POST /api/connect/auth` como login por usuário/senha. Isso
contradiz o que ficou definido na reunião técnica com a Guper (ativação via QR code em
sala de aula, base pré-carregada sem autocadastro, comunicação 100% via WhatsApp — sem
menção a senha). Duas leituras possíveis:
1. O endpoint aceita usuário/senha de fato, e o middleware precisa gerar uma "senha"
   internamente (ex: PIN único enviado por WhatsApp, usado como credencial descartável
   por trás da cena) — o fluxo visível ao usuário continua sendo só WhatsApp.
2. A descrição "usuário/senha" é uma generalização de quem levantou o endpoint, sem
   confirmar o schema real do corpo da requisição — o campo pode aceitar telefone +
   código de verificação ou outro par de credenciais.
**Ação necessária:** obter o schema exato (`request body`) de `POST /api/connect/auth`
antes de especificar tecnicamente o token de sessão (item #2 da seção 0).

**Nota de escopo:** nenhum endpoint listado acima carrega o conceito de `unidade`
(Tijuca, Grajaú etc.) — é esperado, já que unidade é um conceito exclusivo da FiftyMore,
não da Guper. O middleware precisa manter sua própria tabela de mapeamento
`personId (Guper) → unidade (FiftyMore)`, não pode depender da Guper para isso.

**Nota de arquitetura:** o "backend próprio (BFF)" mencionado neste levantamento **não é
uma camada nova** — é o mesmo middleware FiftyMore/AWS já definido no Princípio 1.1 e na
seção 2.4. Evitar interpretar como uma terceira camada de backend a ser construída.

### 3.4 Contrato mínimo esperado do middleware para o frontend (revisado — sem login)

**Atualização de 13/07/2026:** como não há mais área autenticada, a maior parte do
contrato original (saldo, extrato, perfil autenticado) deixa de ser responsabilidade do
frontend. O frontend só precisa de **conteúdo público**:

| Recurso | Método esperado | Observação |
|---|---|---|
| Diretório de parceiros | GET parceiros ativos, filtrados por `unidade`, com categoria de frequência e tipo (resgate/acúmulo) | Público, sem dado pessoal. No piloto, todos retornam tipo "resgate" |
| Conteúdo do mural/vídeos | GET conteúdo por `unidade` | Pode vir de CMS separado, não necessariamente da Guper |
| Link/CTA para WhatsApp | Não é API — é um link direto (`wa.me/...` ou número configurado) | Ponto único de entrada para saldo, extrato e resgate |

**Os endpoints de saldo/extrato/login mapeados na seção 3.3 (reward-balances, cards/full,
connect/auth) continuam relevantes — mas para a Guper consumir internamente via sua
própria IA de WhatsApp, não para o middleware expor a um frontend nosso.** O middleware
segue precisando falar com a Guper para configurar campanhas, políticas e enviar eventos
de acúmulo calculados (Princípio 1.1) — isso não muda. O que muda é que **não existe
mais a ponta "frontend consulta saldo via nosso middleware"**.

Este contrato simplificado ainda precisa ser validado com a consultoria AWS, mas o
escopo de trabalho do frontend cai substancialmente com esta decisão.

---

## 4. Checklist de acessibilidade (obrigatório para a camada Supera)

Baseado em WCAG 2.1 AA e nos requisitos já levantados nos materiais do projeto:

- [ ] Contraste mínimo de **4.5:1** em todo texto (critério WCAG 1.4.3).
- [ ] Suporte a redimensionamento de texto até **200%** sem quebra de layout.
- [ ] Fonte-base do corpo do texto **≥ 18px** (evitar fontes pequenas por padrão).
- [ ] Alvos de toque (botões, links) **mínimo 48x48dp**.
- [ ] Sem dependência de hover — tudo funcional por toque/clique direto.
- [ ] ~~Sem timeout agressivo de sessão~~ — não aplicável, não há mais sessão autenticada
      no frontend (ver Princípio 1.2). Reativar este item se dado pessoal voltar a ser
      exibido no site no futuro.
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

---

## 8. Referências externas

- **Documentação de APIs da Guper:** https://developers.guper.co/pt-BR/api-reference/
  Consultar ao especificar o contrato de API do middleware (seção 3) — endpoints de
  autenticação, consulta de saldo/extrato, webhooks de acúmulo/resgate. Nota: o site
  bloqueia acesso automatizado (robots.txt), então precisa ser consultado manualmente
  por alguém do time, não por ferramenta de IA com fetch automático. Segundo o próprio
  time da Guper, a documentação foi estruturada para ser lida por agentes de IA (ex:
  Claude Code) ao especificar chamadas.
- **Reunião de alinhamento técnico FiftyMore x Guper (02/07/2026):** base da seção 3.1
  deste documento — confirma modelo de integração (evento externo, políticas, cupons)
  e identificação por telefone no ponto de resgate. Fonte:
  `_2026-07-02__Alinhamento_Fift_More_x_Guper_Kim__Marcelo__Ricardo__Roney.pdf`.
- **Resumo de reunião de 13/07/2026:** base da decisão de eliminar a área autenticada do
  frontend (Princípio 1.2) e da atualização sobre QR code no ponto de resgate (seção
  3.1). Fonte: resumo condensado fornecido por Ricardo, não transcrição completa —
  tratar com a mesma cautela indicada nos itens 9 e 11 da seção 0.

**Itens mencionados no resumo de 13/07/2026 fora do escopo direto deste documento, mas
que merecem registro para não se perderem:**
- Procedimentos manuais de segurança para reversão de transações indevidas — relevante
  para o backoffice/operação, não para o frontend público. Especificar em documento de
  processo operacional separado.
- Estratégia de escalabilidade futura com integração de comércio eletrônico — roadmap de
  fase futura, não afeta a arquitetura do piloto. Revisar quando/se esse cenário avançar.

