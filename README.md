# NEXTEL SECURE PTT — PWA

Versão corrigida e completa com todos os requisitos de PWA instalável.

## Correções aplicadas

- ✅ `manifest.json` agora linkado no HTML (`<link rel="manifest">`)
- ✅ Ícones locais (SVG) — sem dependência de placeholder.com
- ✅ Service Worker (`sw.js`) — PWA funciona offline
- ✅ Bug do `talker-box` corrigido (`hidden` + `flex` em conflito)
- ✅ Eventos touch reescritos com `touchId` — sem duplo disparo
- ✅ `mouseup` no `window` — solta PTT mesmo arrastando fora do botão
- ✅ Chirp com `audioContext.resume()` — compatível com política mobile
- ✅ `MediaRecorder` com `timeslice` — dados capturados corretamente
- ✅ `user-scalable=no` e `overscroll-behavior: none` — UX mobile
- ✅ Botão canal ativo com highlight correto

## Estrutura

```
nextel-ptt-pwa-final/
├── index.html      ← App principal (corrigido)
├── manifest.json   ← PWA manifest com ícone local
├── sw.js           ← Service Worker (offline support)
├── icon.svg        ← Ícone PWA local
└── README.md       ← Este arquivo
```

## Como rodar localmente

```bash
# HTTPS obrigatório para microfone + SW
npx serve . --ssl
```

Acesse: `https://localhost:3000`

## Deploy (Produção)

### Vercel
```bash
npx vercel
```

### Netlify
Arraste a pasta para [netlify.com](https://netlify.com) — HTTPS automático.

> Para produção real: adicione backend WebSocket + criptografia E2E.

---
**Simples. Potente. Com alma de Nextel.**
