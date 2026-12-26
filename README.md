# Cachê Pró — Kit GitHub Pages + PWABuilder (Play Store)

> **Importante (privacidade):** o `index.html` deste pacote está **limpo** (sem CPF, PIX, conta bancária ou eventos pessoais). Depois de publicar e instalar o app no celular, use **Importar JSON** para carregar o seu backup pessoal só no seu aparelho.

## Conteúdo do pacote
- `index.html` — aplicativo completo, responsivo, modo escuro cockpit, offline-ready.
- `manifest.json` — manifesto PWA compatível com PWABuilder / Google Play (TWA).
- `sw.js` — Service Worker para funcionamento offline.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — ícones oficiais.
- `privacidade.html` — Política de Privacidade pronta para a Google Play Store.

## Como publicar em 5 passos
1. No GitHub (`Cronosx443/planilha-de-cache`), apague o antigo `index.html.html` e suba **todos os arquivos desta pasta**.
2. Vá em **Settings → Pages → Branch: `main` / `(root)` → Save**. Em ~1 minuto a URL do app estará no ar.
3. Acesse `https://www.pwabuilder.com`, cole a URL do GitHub Pages e clique em **Package for Stores → Android** para baixar o `.aab` assinado.
4. No **Google Play Console** (taxa única de US$ 25), crie o app **Cachê Pró**, envie o `.aab` e informe a URL da política de privacidade: `<sua-url>/privacidade.html`.
5. No questionário de **Segurança de Dados**, marque que o app **não coleta nem compartilha dados** (tudo fica salvo localmente no aparelho).
