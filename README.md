# TRILHO — app mobile

Este é o projeto **Capacitor** do TRILHO (sequenciador de bateria + sintetizador de 8 instrumentos). O app já está pronto dentro de `www/` — funciona como site, como PWA instalável, e como app nativo Android (.apk) / iOS através do Capacitor.

## O que já está pronto aqui
- `www/index.html` — o app completo, já adaptado para mobile:
  - Navegação por **3 abas** (Bateria / Synth / Gravações) com barra fixa embaixo
  - Barra de transporte (Play, Gravar, BPM) sempre visível no topo
  - Sequenciador de 16 passos em grade 8×2 em telas pequenas (vira 1×16 em telas maiores)
  - Vibração tátil leve ao tocar nos passos e nas teclas (via Capacitor Haptics, com fallback para `navigator.vibrate`)
  - Respeita áreas seguras de notch/ilha dinâmica/home indicator (`env(safe-area-inset-*)`)
  - Sem dependência de internet — fontes do sistema, nenhum recurso externo
- `www/manifest.json` — manifesto do PWA (nome, ícones, cor de tema)
- `www/service-worker.js` — cache offline básico (ativo só quando rodando como site/PWA, desligado dentro do app nativo)
- `www/icons/` — ícones do app (192px, 512px e versão "maskable" para Android)
- `icon-source.svg` — fonte vetorial do ícone
- `capacitor.config.json` — configuração do Capacitor (appId, splash screen, cores, status bar)
- `package.json` — dependências do Capacitor
- **`.github/workflows/build-android.yml`** — workflow pronto que **compila o APK automaticamente na nuvem**, sem precisar instalar Android Studio nem nada na sua máquina

---

## 🚀 Caminho mais fácil: gerar o APK de graça com GitHub Actions

Este é o jeito recomendado — **não precisa instalar nada**, é gratuito, e o GitHub compila o app pra você em um servidor na nuvem.

### Passo a passo

1. **Crie uma conta no GitHub** (gratuita) em [github.com](https://github.com), se ainda não tiver.

2. **Crie um repositório novo**:
   - Clique em "New repository"
   - Dê um nome, por exemplo `trilho-app`
   - Pode deixar como **público** (assim os minutos de build são ilimitados e grátis) ou privado (também tem cota grátis generosa)
   - Clique em "Create repository"

3. **Suba os arquivos deste projeto** para o repositório. Duas formas:
   - **Pelo site do GitHub** (mais simples, sem usar terminal): na página do repositório recém-criado, clique em "uploading an existing file" e arraste todos os arquivos e pastas deste projeto (incluindo a pasta `.github` — ela é essencial)
   - **Pelo terminal** (se preferir):
     ```bash
     cd trilho-app
     git init
     git add .
     git commit -m "primeiro commit"
     git branch -M main
     git remote add origin https://github.com/SEU-USUARIO/trilho-app.git
     git push -u origin main
     ```

4. **O build começa sozinho.** Assim que os arquivos chegam na branch `main`, o GitHub já dispara o workflow automaticamente. Pra acompanhar:
   - Vá na aba **"Actions"** do seu repositório
   - Clique no workflow em execução ("Build Android APK")
   - Leva entre 5 e 10 minutos na primeira vez

5. **Baixe o APK pronto.** Quando o build terminar (ícone verde ✅), tem duas formas de pegar o arquivo:
   - Na própria página do workflow, role até **"Artifacts"** e baixe `trilho-debug-apk` (vem um `.zip` com o `.apk` dentro)
   - Ou vá na aba **"Releases"** do repositório — o workflow já cria uma release automática com o `.apk` anexado direto, pronto pra compartilhar o link de download

6. **Instale no celular.** Transfira o `.apk` pro Android (por cabo, Drive, WhatsApp, etc.), abra o arquivo e toque em instalar. Na primeira vez, o Android vai pedir pra liberar "instalar de fontes desconhecidas" — é normal para apps fora da Play Store.

### Sempre que você editar o app
Edite `www/index.html` (ou qualquer outro arquivo), suba a mudança de novo (`git push` ou novo upload pelo site) e o GitHub Actions compila um novo APK automaticamente.

> **Nota:** esse workflow gera um APK de **debug** — perfeito para instalar e testar direto no celular, mas não é assinado para publicação na Google Play. Para publicar na Play Store, é preciso gerar uma build assinada (release) com uma keystore própria — posso te ajudar a adaptar o workflow para isso se chegar a essa etapa.

---

## Caminho alternativo: gerar localmente com Android Studio

Se preferir compilar na sua própria máquina:

### 1. Pré-requisitos
- [Node.js](https://nodejs.org) 18 ou mais recente
- [Android Studio](https://developer.android.com/studio) instalado

### 2. Instalar e compilar
```bash
npm install
npx cap add android
npx @capacitor/assets generate
npx cap sync
npm run android
```
Isso abre o Android Studio. Clique em "Run" (▶) com um emulador ou celular conectado por USB, ou vá em `Build > Generate Signed Bundle / APK` para exportar o instalável.

### Para iOS
Só funciona em um Mac com Xcode instalado (exigência da Apple):
```bash
npx cap add ios
npx cap sync
npm run ios
```

---

## Permissões que o app pede

| Permissão | Por quê |
|---|---|
| Microfone | **Não é usada.** A gravação captura apenas o áudio gerado pelo próprio app (bateria + sintetizador) via `MediaStreamDestination`, não o microfone do aparelho. |
| Vibração | Feedback tátil ao tocar nos passos do sequenciador e nas teclas do piano. |

Nenhuma permissão de câmera, localização, contatos ou internet é necessária — o app funciona inteiramente offline.

## Alternativa ainda mais rápida, sem gerar nenhum app
Enquanto não compila o APK, o arquivo `www/index.html` já funciona sozinho, sem servidor:
- Abra ele direto no navegador do celular
- No Chrome/Android: menu (⋮) → "Adicionar à tela inicial" → vira um atalho com ícone próprio, tela cheia, sem barra do navegador
- No Safari/iOS: botão de compartilhar → "Adicionar à Tela de Início" → mesmo efeito

Isso dá a maior parte da experiência de app nativo (PWA) sem precisar compilar nada.
