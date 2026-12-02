# Publicar o site da Scryptus 1

Guia para pôr o site no ar em `https://www.scryptus1-caboverde.com` a partir deste
repositório. Não pressupõe contexto anterior.

## Em resumo

```bash
git clone <repositório> scryptus-web && cd scryptus-web
cp .env.example .env.production      # preencher (valores reais seguem à parte)
npm ci --include=dev
npm run build
npm run start:passenger              # ou: npm run start
```

Depois: DNS e HTTPS, origem CORS no Sanity, registos de email, testes de aceitação.

## 1. Requisitos

| | |
| --- | --- |
| Node.js | **20.9 ou superior** (exigência do Next 16). Em revisão corre com Node 26. |
| Next.js | 16.2.9 (React 19.2), fixado no `package-lock.json` |
| Gestor de pacotes | npm, sempre com `npm ci` |
| Memória para compilar | cerca de 1 GB livre |
| Base de dados | nenhuma. O conteúdo vive no Sanity (serviço externo). |

O servidor precisa de acesso de saída por HTTPS a `*.sanity.io` (conteúdo e imagens)
e a `api.resend.com` (email do formulário).

## 2. Variáveis de ambiente

Todas estão descritas no `.env.example`. Ficam num ficheiro `.env.production` na raiz
da app (o Next lê-o sozinho no build e no arranque) ou no painel do alojamento.

| Variável | Obrigatória | Valor em produção |
| --- | --- | --- |
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | sim | `c1gufx1v` |
| `NEXT_PUBLIC_SANITY_DATASET` | sim | `production` |
| `NEXT_PUBLIC_SITE_URL` | sim | `https://www.scryptus1-caboverde.com` |
| `SANITY_API_WRITE_TOKEN` | para os formulários | token «Editor» próprio deste servidor |
| `RESEND_API_KEY` | para o email | chave da conta Resend |
| `CONTACT_EMAIL_TO` | para o email | `comercial@scryptus1-caboverde.com` |
| `CONTACT_EMAIL_FROM` | para o email | `site@scryptus1-caboverde.com` |

Duas coisas a saber:

- As `NEXT_PUBLIC_*` ficam **gravadas no bundle durante o build**. Têm de existir antes
  de `npm run build`, e mudá-las obriga a novo build. Sem o projeto ou o dataset, o build
  falha com `Missing environment variable`.
- O site lê o conteúdo do Sanity sem token (o dataset é público para leitura). O único
  token é o de escrita, usado só no servidor para guardar os pedidos de orçamento e as
  subscrições da newsletter.

## 3. Instalar, compilar e arrancar

```bash
npm ci --include=dev    # --include=dev: o build precisa do typescript e do tailwind,
                        # e o npm salta-os quando NODE_ENV=production
npm run build           # next build
```

Há duas formas de arrancar, consoante o alojamento:

| Situação | Comando | Porta |
| --- | --- | --- |
| Servidor com proxy à frente (nginx, Apache, Caddy) e gestor de processos (systemd, pm2) | `npm run start` | 3000; mudar com `PORT=8080 npm run start` |
| Plesk ou outro alojamento com Phusion Passenger | ficheiro de arranque `server.js` | atribuída pelo Passenger |

O `server.js` existe porque o Passenger precisa de um ficheiro que crie o servidor HTTP.
Corre sempre em modo de produção e respeita a variável `PORT`. Não usar
`output: 'standalone'` no `next.config.ts`: é incompatível com ele.

O proxy deve terminar o HTTPS e encaminhar tudo para a porta do Node, incluindo
`/_next/*` e `/studio`. Não há pastas estáticas a servir à parte.

### Atualizações seguintes

```bash
git pull
npm ci --include=dev    # só se o package-lock.json mudou
rm -rf .next/cache      # ver a nota abaixo
npm run build
# reiniciar o processo (Passenger: touch tmp/restart.txt)
```

### Conteúdo do Sanity e cache

As páginas são geradas no build e guardam o conteúdo do Sanity em cache sem prazo. A
atualização é feita pelo componente `<SanityLive />`: quando alguém publica no Studio,
qualquer browser que tenha o site aberto nesse momento avisa o servidor e as páginas
afetadas são regeneradas. Na prática, quem edita deve ter o site aberto noutro separador.

Se uma alteração publicada não aparecer (ninguém tinha o site aberto, ou o servidor
estava em baixo), a cache ficou com a versão antiga e um build normal reaproveita-a.
Resolve-se com `rm -rf .next/cache && npm run build` e reinício.

## 4. Exemplo: como corre hoje no servidor de revisão

O site de revisão está em `https://scryptus.duckdns.org`, num VPS Ubuntu com Plesk:

- **Processo:** Phusion Passenger (módulo do Apache) lança `server.js` com Node 26, com o
  utilizador do domínio. Application Root e Document Root em `httpdocs`, Application Mode
  `production`.
- **Proxy:** nginx à frente, nas portas 80 e 443, encaminha para o Apache do Plesk.
- **HTTPS:** certificado Let's Encrypt emitido pelo Plesk, com redirecionamento 301 de
  HTTP para HTTPS.
- **Variáveis:** ficheiro `httpdocs/.env.production`, com permissões `600`.
- **Deploy:** o código do commit é copiado para `httpdocs`, seguido de
  `npm ci --include=dev`, `npm run build` e `touch tmp/restart.txt`.

No Plesk, a configuração equivalente no painel do domínio → **Node.js**:

| Campo | Valor |
| --- | --- |
| Node.js version | 20.9 ou superior |
| Application Root | a pasta do código (ex. `/httpdocs`) |
| Application Startup File | `server.js` |
| Application Mode | `production` |

## 5. Modo revisão e modo público

A indexação é decidida por `NEXT_PUBLIC_SITE_URL`, sem mais nenhum interruptor:

| `NEXT_PUBLIC_SITE_URL` | `robots.txt` | Cabeçalho `X-Robots-Tag` |
| --- | --- | --- |
| não contém `scryptus1-caboverde.com` (revisão) | `Disallow: /` | `noindex, nofollow` em todas as páginas |
| contém `scryptus1-caboverde.com` (público) | aberto, com o sitemap; fecha `/studio` e `/contactos/obrigado` | não é enviado |

Para passar a público: definir `NEXT_PUBLIC_SITE_URL=https://www.scryptus1-caboverde.com`,
**voltar a correr `npm run build`** e reiniciar. Confirmar com:

```bash
curl -sI https://www.scryptus1-caboverde.com/ | grep -i x-robots-tag   # não deve devolver nada
curl -s  https://www.scryptus1-caboverde.com/robots.txt                 # Allow: / e o sitemap
```

## 6. DNS e HTTPS

- `www.scryptus1-caboverde.com` é o endereço principal: é o que está nos canónicos, no
  sitemap e no Open Graph.
- `scryptus1-caboverde.com` (sem `www`) deve responder com **301** para o `www`.
- Certificado HTTPS para os dois nomes e redirecionamento de HTTP para HTTPS.

## 7. Sanity

O conteúdo e o Studio (em `/studio`) usam o projeto Sanity `c1gufx1v`, dataset `production`.

1. **Origem CORS.** Em [sanity.io/manage](https://sanity.io/manage) → projeto → API →
   **CORS origins**, acrescentar `https://www.scryptus1-caboverde.com` com *Allow
   credentials*. Sem isto, o Studio não abre no domínio final.
2. **Token do servidor.** Em API → **Tokens**, criar um token «Editor» só para este
   servidor e pô-lo em `SANITY_API_WRITE_TOKEN`. Fica separado do token do servidor de
   revisão, para se poder revogar um sem partir o outro.
3. **Webhooks.** Não há nenhum. A atualização do conteúdo está descrita em «Conteúdo do
   Sanity e cache».

O Studio pede sempre login do Sanity para editar; só entra quem for membro do projeto.

**Não correr `scripts/sincronizar-sanity.ts`.** Esse script serviu para preencher o dataset
no arranque e reescreve todos os conteúdos com os valores do código, apagando o que
tiver sido editado no Studio.

## 8. Email do formulário

Cada pedido de orçamento é guardado no Sanity (Studio → **Pedidos de orçamento**) e, se
as três variáveis de email estiverem definidas, é também enviado por email através da
[Resend](https://resend.com), por HTTPS. Não há servidor SMTP a configurar.

Para os avisos não irem para o spam, o domínio do remetente tem de estar verificado:

1. Na Resend → **Domains** → adicionar `scryptus1-caboverde.com`.
2. Criar no DNS do domínio os registos que a Resend mostrar. Os valores exatos vêm do
   painel deles; são deste tipo:

   | Tipo | Nome | Para que serve |
   | --- | --- | --- |
   | TXT | `resend._domainkey` | DKIM (chave pública) |
   | TXT | `send` | SPF (`v=spf1 include:amazonses.com ~all`) |
   | MX | `send` | endereço de devolução (bounces) |

   Ficam no subdomínio `send`, por isso não colidem com o SPF nem com o MX do correio
   normal do domínio.
3. Esperar pelo estado **Verified**, criar a chave em **API Keys** e pô-la em
   `RESEND_API_KEY`.

`CONTACT_EMAIL_FROM` tem de ser um endereço do domínio verificado; não precisa de existir
como caixa de correio. `CONTACT_EMAIL_TO` tem de ser uma caixa real.

Se o email falhar, o pedido não se perde: fica no Studio e o erro aparece no registo do
servidor com o prefixo `[form]`.

## 9. Testes de aceitação

- [ ] As 15 páginas abrem em HTTPS, sem erros na consola: `/`, `/empresa`, `/portefolio`,
      `/contactos`, `/contactos/obrigado`, `/privacidade`, a página 404 e as oito áreas em
      `/areas/` (`grafica`, `agricultura`, `texteis`, `epi`, `mobiliario`, `informatica`,
      `museus`, `outras-areas`).
- [ ] Um pedido de orçamento de teste em `/contactos` chega a `comercial@` e aparece no
      Studio em **Pedidos de orçamento**.
- [ ] O `/studio` pede login.
- [ ] `/robots.txt` e `/sitemap.xml` respondem com o domínio final.
- [ ] Uma página partilhada no WhatsApp mostra a imagem de pré-visualização.
- [ ] A grelha de clientes mostra Tipografia Santos, DIKOR e Printer Center, e o cabeçalho
      só tem «PT».
- [ ] Um endereço antigo redireciona: `/grafica.html` responde 308 (permanente) para
      `/areas/grafica`.
- [ ] `scryptus1-caboverde.com` sem `www` redireciona para o `www`.

## Problemas conhecidos

| Sintoma | Causa |
| --- | --- |
| Build falha com `Missing environment variable` | Faltam as `NEXT_PUBLIC_SANITY_*` no momento do build. |
| Build falha por falta de `typescript` ou `@tailwindcss/postcss` | `npm ci` correu sem `--include=dev`. |
| Site no domínio final continua com `noindex` | `NEXT_PUBLIC_SITE_URL` mudou mas o build não foi repetido. |
| Studio fica em branco ou não autentica | Falta a origem CORS com credenciais no Sanity. |
| Formulário mostra erro de envio | Falta `SANITY_API_WRITE_TOKEN` e o email também não está configurado. |
| Alteração publicada no Studio não aparece no site | Cache do build. Ver «Conteúdo do Sanity e cache». |
| Pedido aparece no Studio mas não chega email | Falta uma das três variáveis de email, ou o domínio não está verificado na Resend. |
