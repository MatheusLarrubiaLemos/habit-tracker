# Habit Tracker

App de rotina e registro de hábitos: site (funciona em qualquer celular, inclusive iPhone) e app Android (Capacitor), com servidor próprio opcional (Node + SQLite).

## Ligar o servidor (no PC)
1. Instale o **Node.js 22 LTS ou mais novo**: https://nodejs.org (versões antigas não funcionam)
2. Dê dois cliques em **`iniciar-servidor.bat`** (ou no atalho da Área de Trabalho).
3. Se o Windows perguntar sobre o firewall, marque **Redes privadas** e clique em **Permitir**.
4. A janela mostra os endereços. Exemplo:
   ```
   Neste PC:     http://localhost:3000
   No celular:   http://192.168.0.10:3000
   ```
   Deixe a janela aberta enquanto usa o app.

## Como instalar no Android
O app funciona **sozinho, sem PC e sem conta**: os dados ficam salvos no celular. O servidor do PC é opcional (para sincronizar com outros aparelhos).

**Jeito 1: link direto (o mais fácil)**
1. No celular, abra: **https://github.com/MatheusLarrubiaLemos/habit-tracker/releases/latest/download/HabitTracker.apk**
   (ou, no GitHub do projeto, **Releases** → a mais nova → **HabitTracker.apk**).
2. Abra o arquivo baixado. Se pedir, permita **instalar apps desconhecidos** para o Chrome (ou Meus Arquivos, no Galaxy).
3. Toque em **Instalar**. Se o Play Protect avisar, toque em **Mais detalhes › Instalar mesmo assim** (o app não está na Play Store, por isso o aviso).

O link é sempre da versão mais nova. Ela é publicada sozinha a cada mudança na `main`; para publicar na hora: **Actions › Android (APK) › Run workflow**.

**Jeito 2: gerar no PC.** Dê dois cliques em **`gerar-apk.bat`**. Ele cria `HabitTracker.apk` na Área de Trabalho (precisa do Android Studio instalado). Esse APK sai com a chave de teste do seu PC: **não instala por cima** do app baixado do GitHub.

As versões novas instalam **por cima** da antiga, sem perder os dados.

> ⚠️ **Vindo da 1.10.0 ou mais antiga (só uma vez):** o app trocou de chave, então o Android não deixa instalar por cima. **Antes de desinstalar**, no app antigo toque em **⋮ › Exportar backup** e envie o arquivo para o Drive ou WhatsApp. Confira se ele chegou, desinstale, instale a versão nova e toque em **⋮ › Importar backup**. Se usa o servidor do PC, entre na conta de novo.

**Atualizar:** o APK não se atualiza sozinho, mas **avisa**. Quando sai versão nova, ao abrir o app (com internet) aparece **"Nova versão disponível › Baixar"**; o botão também fica em **Configurar › Versão**. Toque em **Baixar**, abra o arquivo e toque em **Instalar**. Só funciona com o repositório público.

**Backup no app:** **⋮ › Exportar backup** salva em **Documentos › HabitTracker** e oferece **Enviar** (Drive, WhatsApp…). Para restaurar, **⋮ › Importar backup**.

**Sincronizar com o servidor do PC (opcional):** o PC e o celular precisam estar no **mesmo Wi-Fi** (para usar fora de casa, veja abaixo). No app, abra **⋮ › Conta e servidor**, digite o endereço "No celular" e crie a conta ou entre.

> ⚠️ **Vindo da versão 1.6 ou anterior:** o app mudou de identidade (`com.matheuslemos.habittracker`), então o Android vê como outro app. No app antigo, entre na conta e sincronize; depois desinstale e instale o novo. Os dados do servidor voltam no login.

## Usar pelo site (iPhone, Android ou PC — sem instalar nada)
O app também funciona como **site**. Não precisa do PC ligado nem de conta: **os dados ficam salvos no próprio navegador** de cada aparelho.

**Abrir:** acesse o endereço do site (ex.: `https://matheuslarrubialemos.github.io/habit-tracker/`). Depois de aberto uma vez, ele **funciona até sem internet**.

**Pôr na tela inicial (recomendado):**
- **iPhone:** abra no **Safari** → **Compartilhar** (quadrado com a seta) → **Adicionar à Tela de Início** → **Adicionar**.
- **Android:** abra no **Chrome** → **⋮** → **Adicionar à tela inicial** (ou **Instalar app**).

Fica com o ícone **Hábitos** e abre em tela cheia, como um app.

**Cuidados com os dados:**
- Os dados ficam **só naquele navegador, naquele aparelho**. Outro celular ou outro navegador começa vazio.
- No iPhone, use **sempre pelo ícone da Tela de Início**. Se usar só pelo Safari, o iPhone pode apagar os dados de sites que ficam mais de 7 dias sem ser abertos.
- Apagar os dados de navegação/histórico do site apaga os hábitos.
- Faça backup de vez em quando: **⋮ › Exportar backup (JSON)**. Para levar para outro aparelho, use **Importar backup** lá.
- No site, a sincronização com o servidor do PC **não funciona**: o site é `https` e o servidor do PC é `http`, e o navegador bloqueia. Para sincronizar, use o app Android ou abra pelo endereço do servidor.

### Publicar o site (uma vez só)
O GitHub publica a pasta `www/` sozinho a cada mudança na `main` (`.github/workflows/site.yml`). Para ligar:
1. O repositório precisa ser **público** (o GitHub Pages grátis exige). Settings → General → lá embaixo, **Change visibility** → **Public**. Não há senhas no repositório: o `.env` e o banco (`backend/data`) não sobem.
2. Settings → **Pages** → em **Source**, escolha **GitHub Actions**.
3. Aba **Actions** → **Site (GitHub Pages)** → **Run workflow**. O endereço aparece no fim do build.

Quer manter o repositório privado? Use o **Cloudflare Pages** ou o **Netlify** (grátis): crie a conta, conecte ao GitHub, escolha este repositório e configure **pasta de publicação = `www`**, sem comando de build.

## Usar fora de casa
Instale o **Tailscale** (gratuito) no PC e no celular, entrando com a mesma conta. No app, use o endereço Tailscale do PC (ex.: `100.x.x.x:3000`).

## Migrar para outro PC ou mini computador (ex.: Raspberry Pi)
1. Na máquina nova, instale Node.js 22 ou superior e clone este repositório.
2. Copie a pasta **`backend/data`** da máquina antiga para a nova. Ela tem o banco e o segredo do login.
3. Ligue o servidor (`npm --prefix backend install` e depois `npm --prefix backend start`).
4. No app, troque o endereço do servidor em **Conta e servidor**.

## Versões por aparelho (PC, tablet e celular)
Cada aparelho tem **o seu próprio HTML e CSS**, para poder desenhar e mexer em cada um separado (Figma etc.). A **lógica** (JS) é uma só, compartilhada.

```
www/
  index.html          página de entrada: abre a versão certa pela largura da tela
  pc/                 PC (1025px ou mais)      → index.html + estilo.css
  tablet/             tablet (721px a 1024px)  → index.html + estilo.css
  celular/            celular (até 720px)      → index.html + estilo.css
  comum/
    tokens.css        cores, sombras e raios (claro e escuro), iguais nos 3
    tokens.json       os mesmos tokens para importar no Figma (plugin Tokens Studio)
    js/               lógica compartilhada: models, hábitos, rotinas, início, sincronização
      aparelho.js     decide qual versão abrir
```

- **Mudar o visual só do celular:** edite `celular/estilo.css` (e `celular/index.html`, se precisar). O PC e o tablet não mudam.
- **Mudar as cores de tudo:** edite `comum/tokens.css` e, se usar o Figma, o `tokens.json`.
- **Troca automática:** se a janela muda de tamanho, o app troca de versão sozinho. Para forçar uma versão, abra com `?aparelho=pc`, `?aparelho=tablet` ou `?aparelho=celular`. Para voltar ao automático, use `?aparelho=auto`.
- **Para testar:** use o **Visualizador** da Área de Trabalho, com os botões Celular, Tablet e PC.

### Regras para editar o HTML
O JS procura os elementos pelo `id`. Pode mudar à vontade a ordem, o texto, as classes e o CSS. Mas **não apague nem renomeie** estes `id`s, em nenhuma das 3 versões:

`accountBtn`, `accountEmail`, `accountLast`, `accountLoggedIn`, `accountLoggedOut`, `accountModal`, `accountMsg`, `accountServer`, `apptDateInput`, `apptList`, `apptModal`, `apptNameInput`, `apptNoteInput`, `apptSwatches`, `apptTimeInput`, `apptTitle`, `brandBtn`, `calendar`, `calNextBtn`, `calPrevBtn`, `calTitle`, `calTodayBtn`, `cancelApptBtn`, `cancelEditBtn`, `cancelRoutineBtn`, `clearDaysBtn`, `clearPastApptsBtn`, `closeAccountBtn`, `closeDayBtn`, `darkToggle`, `dayAddBtn`, `dayAddRow`, `dayAddSelect`, `dayApptBtn`, `dayChips`, `dayList`, `dayModal`, `dayNewBtn`, `dayTitle`, `deleteApptBtn`, `deleteHabitBtn`, `deleteRoutineBtn`, `editModal`, `editNameInput`, `editStats`, `editSwatches`, `editTitle`, `emailInput`, `emptyState`, `everyDayBtn`, `exportBtn`, `greeting`, `habitsView`, `habitTable`, `homeAppts`, `homeBtn`, `homeHabits`, `homeHero`, `homeRoutines`, `homeStats`, `homeTomorrow`, `homeView`, `homeWeek`, `importFileInput`, `loginForm`, `logoutBtn`, `manageAccount`, `manageAccountBtn`, `manageExportBtn`, `manageHabits`, `manageNewAppt`, `manageNewHabit`, `manageNewRoutine`, `manageVersion`, `manageView`, `monthName`, `newApptBtn`, `newHabitBtn`, `newRoutineBtn`, `nextMonthBtn`, `nextWeekBtn`, `optionsBtn`, `optionsPanel`, `pageTitle`, `passwordInput`, `pastApptRow`, `pastApptText`, `prevMonthBtn`, `prevWeekBtn`, `registerBtn`, `routineHint`, `routineList`, `routineModal`, `routineNameInput`, `routineStats`, `routinesView`, `routineSwatches`, `routineTimeInput`, `routineTitle`, `saveApptBtn`, `saveEditBtn`, `saveRoutineBtn`, `serverInput`, `stats`, `summary`, `syncNowBtn`, `syncStatus`, `tableWrap`, `tabs`, `testServerBtn`, `thisWeekBtn`, `toast`, `todayBtn`, `todayCard`, `weekdaysBtn`, `weekGrid`, `weekLabel`, `yearName`

Também use os atributos `data-nav="home|habits|routines|manage"` nos botões de menu (`routines` é a tela **Agenda**), `data-go="…"` nos links que levam a outra tela e `data-new-appt` em links que abrem "Novo compromisso".

Quando uma tela nova for criada, ela precisa entrar nas 3 versões (`pc/`, `tablet/` e `celular/`).

### Do Figma para o código
- Crie 3 frames: **Desktop** (1366×800), **Tablet** (1024×768 ou 768×1024) e **Celular** (390×844).
- Importe `comum/tokens.json` no plugin **Tokens Studio**. Ele traz as cores com os mesmos nomes do código (`accent`, `surface`, `text`…).
- Na hora de passar para o código, cada frame vira o `estilo.css` (e o `index.html`, se mudar a estrutura) da pasta correspondente.

## Estrutura
- `www/`: o app. É usado pelo navegador e pelo APK. Veja "Versões por aparelho" acima.
  - `comum/js/models.js`: as classes `Habit` (hábitos), `Routine` (rotinas, que se repetem) e `Appointment` (compromissos, que acontecem uma vez só)
  - `comum/js/habit-tracker.js`: a tela Hábitos, a sincronização e a conta
  - `comum/js/routines.js`: a tela **Agenda** (rotinas + compromissos: hoje, semana, calendário e as janelas do dia, da rotina e do compromisso)
  - `comum/js/home.js`: a tela Início (resumão) e a tela Configurar
- `backend/`: o servidor (Express + SQLite). O banco fica em `backend/data/habits.db`.
- `android/`: o projeto Android gerado pelo Capacitor.
- `assets/`: o ícone do app (`icone.svg`) e as imagens de onde saem os ícones e a tela de abertura. Para gerar de novo depois de mudar: `npx @capacitor/assets generate --iconBackgroundColor '#4f46e5' --splashBackgroundColor '#f4f5fb' --splashBackgroundColorDark '#0b0c12'`.
- `.github/workflows/`: os builds automáticos (`android.yml` gera o APK; `site.yml` publica o site no GitHub Pages).
- `www/sw.js`: faz o site abrir sem internet (guarda uma cópia dos arquivos do app; os dados ficam no `localStorage`).
- `CHANGELOG.md`: as patch notes. 🟣 Mudança grande sobe o número do meio da versão; 🔹 pequena sobe o último.
