# Survivus Website

Site institucional da Survivus — Infraestrutura e tecnologia para pessoas, empresas e comunidades.

**Deploy:** Cloudflare Pages (static site)  
**Framework:** Astro v7.4.12 (build output)  
**Domínio:** https://survivus.com.br

---

## 📁 Estrutura do Projeto

```
├── index.html              # Home (navegação por anchors: #inicio, #servicos, #sobre, #clientes, #atendimento)
├── 404.html                # Página 404
├── privacidade/index.html  # Política de Privacidade (LGPD)
├── termos/index.html       # Termos de Uso
├── _redirects              # Redirects HTTP 301 para redes sociais
├── _headers                # Headers de cache, segurança, SEO
├── _routes.json            # Config de rotas/precedência (Cloudflare Pages)
├── robots.txt              # Robots + sitemap
├── sitemap-index.xml       # Sitemap index
├── sitemap-0.xml           # URLs do site
├── site.webmanifest        # PWA manifest
├── .well-known/security.txt # Security.txt (RFC 9116)
├── favicon.ico             # Favicon 32x32
├── favicon/                # Favicons PWA (192, 512, maskable)
├── images/logo-survivus.png # Logo para schema.org
├── og-image.jpg            # Open Graph image (1200x630)
└── _astro/                 # Assets compilados (CSS + imagens com hash)
```

---

## 🚀 Deploy no Cloudflare Pages

### Opção A: Upload direto (zip/pasta) — Para uso manual

1. Acesse [dash.cloudflare.com → Pages](https://dash.cloudflare.com/pages)
2. "Create a project" → "Upload assets"
3. Faça upload de **todo o conteúdo desta pasta** (zip ou arraste a pasta)
4. Configure:
   - **Project name:** `survivus-website`
   - **Build command:** (deixe vazio / `echo "prebuilt"`)
   - **Build output directory:** `/` (raiz)
5. Deploy!

### Opção B: Conexão com GitHub (deploy automático)

1. Suba esta pasta para um repo GitHub (ex: `survivus-website`)
2. No Cloudflare Pages: "Create a project" → "Connect to Git"
3. Selecione o repo
4. Configure:
   - **Build command:** `echo "using prebuilt output"`
   - **Build output directory:** `/`
   - **Root directory:** `/` (se o repo for só o site)
5. Save and Deploy

> **Importante:** Este repositório **não tem `package.json` nem source code**. É o output final do `astro build`. Não rode `npm install` nem `npm run build`.

---

## 🔧 Configurações Importantes

### Redirects (301)
- `/discord` → `https://discord.com/invite/hJGN3HQkmb`
- `/youtube` → `https://www.youtube.com/@Survivus`
- `/instagram` → `https://www.instagram.com/survivus`
- `/tiktok` → `https://www.tiktok.com/@Survivus`

Definidos em `_redirects` e `_routes.json`. **Não crie pastas `discord/`, `youtube/`, etc.** — o redirect acontece no edge.

### Headers
- `_astro/*`, imagens, favicons: `Cache-Control: public, max-age=31536000, immutable` (1 ano)
- HTMLs: `Cache-Control: public, max-age=600, must-revalidate` (10 min com revalidação)
- Security headers: `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`

### Security.txt
- Local: `/.well-known/security.txt`
- Expira: **2027-11-21**
- Regere o build antes disso (o Astro pode gerar automaticamente no build).

---

## 🌐 Variáveis de Ambiente / Secrets

**Nenhuma necessária.** O site é 100% estático, sem backend, sem API, sem build no Cloudflare.

Se no futuro adicionar formulário/backend:
- `CONTACT_EMAIL` / `SUPPORT_EMAIL` → Cloudflare Pages Functions secrets
- `TURNSTILE_SECRET_KEY` (se usar Cloudflare Turnstile) → secret

---

## ✅ Checklist de Validação Pós-Deploy

- [ ] `https://survivus.com.br/` → 200, carrega home, tema dark/light funciona
- [ ] `https://survivus.com.br/#servicos` → scroll suave para seção
- [ ] `https://survivus.com.br/discord` → 301 → discord.com/invite/hJGN3HQkmb
- [ ] `https://survivus.com.br/youtube` → 301 → youtube.com/@Survivus
- [ ] `https://survivus.com.br/instagram` → 301 → instagram.com/survivus
- [ ] `https://survivus.com.br/tiktok` → 301 → tiktok.com/@Survivus
- [ ] `https://survivus.com.br/privacidade/` → 200, Política de Privacidade
- [ ] `https://survivus.com.br/termos/` → 200, Termos de Uso
- [ ] `https://survivus.com.br/404.html` → 404, página customizada, noindex
- [ ] `https://survivus.com.br/robots.txt` → 200, permite tudo + sitemap
- [ ] `https://survivus.com.br/sitemap-index.xml` → 200, XML válido
- [ ] `https://survivus.com.br/.well-known/security.txt` → 200, expira 2027-11-21
- [ ] Headers: `Cache-Control` em `_astro/*` = 1 ano + immutable
- [ ] Headers: `X-Robots-Tag` nas páginas = `index, follow, max-image-preview:large`
- [ ] Headers: `X-Robots-Tag` nos redirects = `noindex`
- [ ] HTTPS forçado (Cloudflare: SSL/TLS → Always Use HTTPS)
- [ ] www → apex redirect (Cloudflare: Redirect Rule 301 `www.survivus.com.br/*` → `https://survivus.com.br/$1`)

---

## ⚠️ Riscos e Limitações

| Risco | Mitigação |
|-------|-----------|
| **Security.txt expira 2027-11-21** | Regere build antes da data; ou use Cloudflare Workers para servir security.txt dinâmico |
| **Meta-refresh nas pastas sociais** | Remova as pastas `discord/`, `youtube/`, `instagram/`, `tiktok/` — use só `_redirects` |
| **Cache de HTMLs (10 min)** | Aceitável para site institucional; se precisar purga instantânea, use Cloudflare Cache Purge API |
| **Sem código-fonte no repo** | Se quiser versionar o source (Astro), crie repo separado com `src/`, `package.json`, etc. e configure build no Pages |
| **Imagens não otimizadas no repo** | As imagens em `_astro/` já vêm otimizadas (WebP/AVIF, múltiplos tamanhos) pelo Astro |

---

## 📄 Licença

Este projeto está licenciado sob a **GNU Affero General Public License v3.0 (AGPL-3.0)**.
Veja o arquivo [LICENSE](./LICENSE) para o texto completo.