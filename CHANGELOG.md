# Patch Notes — Habit Tracker

> **Como a versão é numerada (X.Y.Z)**
> - 🟣 **GRANDE** (função nova, mudança de estrutura) → sobe o número do **meio** (ex.: 1.3.0 → 1.4.0)
> - 🔹 **PEQUENA** (ajuste, correção, detalhe visual) → sobe o **último** número (ex.: 1.3.0 → 1.3.1)
>
> Cada item das notas vem marcado como 🟣 GRANDE ou 🔹 PEQUENA.

## Próxima versão — em andamento

### 📱 Android
- 🟣 **GRANDE — ⚠️ Chave nova do app: desta vez é preciso reinstalar.** A chave antiga estava pública no repositório, e com ela alguém poderia fazer um app falso que instalasse por cima do verdadeiro. A nova fica guardada só com o dono e nos Secrets do GitHub.
  - **Antes de desinstalar:** no app antigo, **⋮ › Exportar backup** e envie o arquivo para o Drive ou WhatsApp. Desinstalar apaga os dados do celular.
  - Depois: desinstale, instale esta versão e toque em **⋮ › Importar backup**. As próximas voltam a instalar por cima.
  - Quem usa pelo site não precisa fazer nada.

### 🛠 Só para quem mexe no código (o app não muda)
- 🔹 **PEQUENA — Segredos protegidos:** o Claude não abre o `.env` nem o segredo de login, nem pelo terminal, e o Git ignora esses arquivos.
- 🔹 **PEQUENA — Trava contra golpe em issue:** o Claude só lê do GitHub o que o dono escreveu e pede o seu sim antes de mandar para a `main`, também quando o comando diz o repositório antes (`gh -R dono/repo ...`). O robô que gera o APK não roda código enviado por estranhos e não deixa a chave guardada na máquina.
- 🔹 **PEQUENA — Robôs do GitHub mais seguros:** quem compila o APK só lê o código, e outro trabalho separado publica. As peças que os robôs usam ficam travadas numa versão exata, e uma vez por mês o Dependabot avisa se tiver versão nova delas.

---

## v1.10.0 — 16/12/2026 · "Aviso de versão nova" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — O app Android avisa quando sai versão nova:** ao abrir o app (e ao voltar para ele), ele pergunta ao GitHub qual é a última Release. Se for mais nova, aparece o aviso **"Nova versão X disponível"** com o botão **Baixar**, que abre o APK no navegador. Depois é só abrir o arquivo e tocar em **Instalar** (instala por cima, sem perder os dados).
  - Também aparece em **Configurar › Versão**, como **Baixar vX.Y.Z**, enquanto não atualizar.
  - Funciona com os dados só no celular: não precisa de conta nem do servidor do PC, só de internet. **Nenhum dado seu sai do aparelho**, o app só lê o número da versão.
  - Sem internet, não aparece nada e o app funciona normal. Confere no máximo a cada 6 horas.
  - Precisa do repositório **público** (o mesmo que o link direto do APK já exige).
  - O site não precisa disso: ele já pega a versão nova sozinho.
- ⚠️ Quem está na 1.9.1 ou anterior ainda precisa baixar a 1.10.0 à mão uma vez. Dela em diante, o aviso aparece.

### 📖 README
- 🔹 **PEQUENA — "Como instalar no Android":** explica o aviso de versão nova.

### 🛠 Só para quem mexe no código (o app não muda)
- 🔹 **PEQUENA — Juntar mudanças e lançar de uma vez:** agora cada mudança entra na `main` sem subir a versão e fica anotada aqui. O site e o APK só são publicados quando a versão muda: o `site.yml` confere se a versão do `package.json` mudou, e o `android.yml` não substitui mais o APK de uma versão que já tem Release. Para lançar, use o comando **`/lancar-versao`** (novo, em `.claude/skills/lancar-versao/SKILL.md`), que fecha esta seção, sobe a versão nos 4 lugares e espera o seu OK. Rodar à mão em **Actions › Run workflow** continua publicando na hora.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.10.0` (versionCode 12).

---

## v1.9.1 — 08/12/2026 · "Dia certo ao voltar pro app" (🔹 PEQUENA)

### 🐛 Correções
- 🔹 **PEQUENA — O app ficava preso no dia anterior:** se o app ficasse aberto (ou minimizado) de um dia para o outro, a Início continuava mostrando o dia de ontem (ex.: "Segunda, 7 de dezembro" numa terça), e marcar um hábito marcava o dia errado. Agora o "hoje" é atualizado ao voltar para o app e a cada minuto, então a tela vira sozinha à meia-noite. Se você estava vendo o mês atual, a grade também acompanha a virada do mês.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.9.1` (versionCode 11).

---

## v1.9.0 — 30/11/2026 · "APK para baixar" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — APK com link direto para baixar no celular:** o build do GitHub (`android.yml`) agora publica uma **Release** `vX.Y.Z` com o `HabitTracker.apk`. É só abrir o link no celular, sem login e sem `.zip`:
  `https://github.com/MatheusLarrubiaLemos/habit-tracker/releases/latest/download/HabitTracker.apk`
  - Publica a cada mudança na `main` ou rodando à mão (**Actions › Android (APK) › Run workflow**). Em PRs, o APK continua só em *Artifacts*.
- 🟣 **GRANDE — Exportar backup funciona no app Android:** antes, dentro do app, o botão não baixava nada. Agora o backup é salvo em **Documentos › HabitTracker**, e o aviso tem o botão **Enviar** (Drive, WhatsApp, e-mail…). Em Android 12 ou mais antigo, abre direto a janela de compartilhar.
- 🟣 **GRANDE — Botão "voltar" do celular:** antes ele fechava o app de qualquer tela. Agora fecha o menu ⋮ ou a janela aberta, depois volta para a **Início** e, na Início, minimiza o app.

### 🔄 Mudanças
- 🔹 **PEQUENA — "Conta e servidor" no app:** explica que o app funciona sem conta (dados salvos no celular) e que o servidor do PC é opcional. O teclado não abre mais sozinho ao abrir a janela.

### 🧱 Estrutura do código
- 🔹 **PEQUENA — Plugins novos do Capacitor:** `@capacitor/app` (botão voltar), `@capacitor/filesystem` (gravar o backup) e `@capacitor/share` (enviar o backup).

### 📖 README
- 🔹 **PEQUENA — "Como instalar no Android":** o jeito 1 passa a ser o link direto da Release.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.9.0` (versionCode 10).

---

## v1.8.0 — 16/11/2026 · "Site para qualquer celular" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — O app agora é um site que funciona sozinho:** basta abrir o endereço, sem PC ligado, sem conta e sem instalar nada. **Os dados ficam salvos no próprio navegador.** É o jeito de usar no iPhone.
- 🟣 **GRANDE — Funciona sem internet:** depois de aberto uma vez, o site abre mesmo offline (`www/sw.js`). Com internet, sempre pega a versão mais nova.
- 🔹 **PEQUENA — Dados mais protegidos:** o site pede ao navegador para não apagar os dados sozinho quando faltar espaço (`navigator.storage.persist`).
- 🟣 **GRANDE — Publicação automática no GitHub Pages** (`.github/workflows/site.yml`): a cada mudança na `main`, a pasta `www/` vai para o ar. Só roda com o repositório público. O README explica como ligar, ou como usar o Cloudflare Pages / Netlify para manter o repositório privado.

### 🔄 Mudanças
- 🔹 **PEQUENA — Barra de status no site:** mostra "Salvo neste navegador · fazer backup em ⋮ › Exportar".
- 🔹 **PEQUENA — "Conta e servidor" no site:** explica que os dados ficam no navegador e que o servidor do PC (`http`) não pode ser usado de um site `https`. O "Testar" e o "Entrar" avisam isso em vez de dar um erro sem explicação.

### 🐛 Correções
- 🔹 **PEQUENA — Endereço do servidor:** só vem preenchido sozinho quando o app é aberto pelo próprio servidor do PC (`http`). Antes, num site publicado, ele preenchia o endereço do próprio site.

### 🗑️ Removido
- 🟣 **GRANDE — App nativo do iPhone:** saíram a pasta `ios/`, o pacote `@capacitor/ios`, o build `ios.yml` (TestFlight) e as instruções da Apple. No iPhone, usa-se o site.
- 🔹 **PEQUENA — Regra de versão:** volta a ter **4 lugares** no `CLAUDE.md` (sem o Xcode).
- Ficam, porque também servem ao site no iPhone: as áreas seguras, os campos com 16px, os botões de 44px e o ícone na Tela de Início.

### 📖 README
- 🔹 **PEQUENA — Nova seção "Usar pelo site":**
  - como abrir e pôr na tela inicial no iPhone e no Android;
  - os cuidados com os dados (usar pelo ícone no iPhone, fazer backup);
  - como publicar o site.
- 🔹 **PEQUENA — Saiu a seção "Como instalar no iPhone"** (TestFlight).

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.8.0` (versionCode 9).

---

## v1.7.0 — 16/11/2026 · "iPhone e Android" (🟣 GRANDE)

### 🧱 Estrutura do código
- 🔹 **PEQUENA — Capacitor atualizado para 8.6.2** (`cli`, `core`, `android`). O plugin de notificações foi para 8.3.1.
- 🔹 **PEQUENA — Node.js 22 ou mais novo** passa a ser obrigatório (era 20). Está no `package.json`, no `backend/package.json` e no README.
- 🔹 **PEQUENA — `package-lock.json` limpo:** saíram as dependências antigas do servidor que tinham ficado na raiz.
- 🔹 **PEQUENA — `android/gradlew` executável:** o arquivo foi criado no Windows e não rodava no Linux nem no Mac (necessário para o build automático).

### 🛠️ Conexão com o servidor do PC
- 🟣 **GRANDE — Chamadas pelo lado nativo (CapacitorHttp):** no iPhone e no Android, o app fala com o servidor pelo sistema, e não pelo navegador interno. Assim o iPhone não bloqueia o servidor `http://192.168…` do PC.
- 🔹 **PEQUENA — Android em `https://localhost`:** o app passa a abrir no endereço interno padrão do Capacitor. As regras de HTTP ficam num arquivo próprio, `network_security_config.xml`, que explica quando dá para fechar o HTTP de vez.
- 🔹 **PEQUENA — Tempo limite que funciona no celular:** se o servidor não responde, o app desiste depois de 8 segundos e mostra "Servidor fora do ar". Antes, no app nativo, a espera podia não ter fim.
- 🔹 **PEQUENA — "Testar" mais claro:** diz se o endereço responde mas não é o Habit Tracker (porta errada). Se não achar o servidor, lista o que conferir: janela aberta, mesmo Wi-Fi, endereço "No celular", Firewall do Windows.
- 🔹 **PEQUENA — CORS:** o servidor já aceitava o app do iPhone e do Android. Ficou um comentário explicando isso no `server.js`.

### 📱 Tela no iPhone 15 e no Galaxy S26 Ultra
- 🔹 **PEQUENA — Altura real da tela (`100dvh`):** a página e as janelas não ficam mais cortadas pela barra do navegador. Vale para as 3 versões.
- 🔹 **PEQUENA — Áreas seguras dos 4 lados:** o conteúdo e as janelas respeitam a Dynamic Island, a barra de status e a barra de gestos, também com a tela deitada. Vale para as 3 versões.
- 🔹 **PEQUENA — Tela ponta a ponta no Android 15+:** o Capacitor passa a informar as áreas seguras certas (`SystemBars`, modo `css`). No iPhone, o app desenha atrás da barra de status e as áreas seguras cuidam do espaço.
- 🔹 **PEQUENA — Barra de status acompanha o tema:** ícones claros no modo escuro e escuros no claro. Usa o `SystemBars`, que já vem no Capacitor 8, sem plugin extra.
- 🔹 **PEQUENA — Teclado não esconde o campo:** ao tocar numa caixa de texto, a tela rola até ela.
- 🔹 **PEQUENA — Sem zoom ao tocar num campo no iPhone:** caixas de texto com 16px no celular e no tablet.
- 🔹 **PEQUENA — Botões maiores para o dedo (44px):** botões do topo, setas, "+", abas, "Hoje", tema e links "Ver ›" no celular e no tablet.
- 🔹 **PEQUENA — Texto não aumenta sozinho** ao deitar o iPhone (`text-size-adjust`).

### 🍎 iPhone
- 🟣 **GRANDE — Plataforma iOS adicionada** (pasta `ios/`, Capacitor 8.6.2). Já vem com UIScene, que o Xcode 27 exige, e funciona a partir do iOS 15.
- 🔹 **PEQUENA — Info.plist:**
  - nome "Habit Tracker" e região pt-BR;
  - só retrato no iPhone (no iPad, todas as posições);
  - acesso à rede local (`NSAllowsLocalNetworking`), com o aviso "Para sincronizar com o servidor no seu computador.".
- 🔹 **PEQUENA — Versão do iOS** (`MARKETING_VERSION` / `CURRENT_PROJECT_VERSION`) entra na regra de versionamento do `CLAUDE.md`, que agora tem 5 lugares.

### 🎨 Ícone e abertura
- 🟣 **GRANDE — Ícone do app:** o quadrado roxo com o check, igual ao logo. A fonte única é `assets/icone.svg`, e dela saem os ícones e a tela de abertura (clara e escura) do iPhone e do Android.
- 🔹 **PEQUENA — "Adicionar à Tela de Início":** abrindo o endereço do servidor no Safari (ou no Chrome), dá para pôr o app na tela inicial com ícone e sem a barra do navegador. Serve para testar no iPhone sem a conta paga da Apple.

### 🔄 Mudanças
- 🟣 **GRANDE — appId definitivo: `com.matheuslemos.habittracker`** (era o provisório `com.seuname.habittracker`). ⚠️ No Android vira **outro app**. Antes de instalar o novo, entre na conta e sincronize no app antigo, depois desinstale. Os dados que estão no servidor voltam no login.

### 🤖 Builds automáticos (GitHub Actions)
- 🟣 **GRANDE — `android.yml`:** a cada mudança na `main` (e em PRs, ou rodando à mão), o GitHub gera o APK e deixa para baixar em *Artifacts* (`HabitTracker-X.Y.Z.apk`). Não precisa mais compilar no PC.
- 🟣 **GRANDE — `ios.yml`:** compila o app do iPhone num Mac do GitHub (Xcode 26 ou mais novo, escolhido sozinho).
  - **Etapa A, sempre:** build para o simulador, que prova que o app compila.
  - **Etapa B, só com os 4 secrets da Apple:** assina, gera o `.ipa` e manda para o **TestFlight**. O número do build é o versionCode mais o número da execução (ex.: `8.12`), porque o TestFlight não aceita repetir.
- 🔹 **PEQUENA — Chave de debug fixa do Android** (`android/app/debug.keystore`): o APK do GitHub e o do PC têm a mesma assinatura, então a versão nova instala por cima da antiga sem perder dados.

### 📖 README
- 🔹 **PEQUENA — "Como instalar no Android":** baixando o APK do GitHub ou gerando no PC, com o aviso sobre a troca de appId.
- 🔹 **PEQUENA — "Como instalar no iPhone":**
  - pela Tela de Início do Safari (grátis);
  - pelo TestFlight, passo a passo: conta Apple, app no App Store Connect, chave da API e os 4 secrets no GitHub;
  - a permissão de **Rede Local**.
- 🔹 **PEQUENA — Estrutura:** entram `ios/`, `assets/` e `.github/workflows/`.

### 📱 Versão
- 🔹 **PEQUENA — `1.7.0`** em todos os lugares: Android versionCode 8, iOS build 8.

---

## v1.6.1 — 12/11/2026 · "Arrumação" (🔹 PEQUENA)

### 🧱 Estrutura do código
- 🔹 **PEQUENA — Novo `CLAUDE.md` na raiz:** junta as regras do projeto num lugar só. Ele explica:
  - como registrar mudanças no CHANGELOG (🟣 GRANDE ou 🔹 PEQUENA);
  - os 4 lugares onde fica a versão;
  - as classes `Habit`, `Routine` e `Appointment`;
  - as 3 versões por aparelho e os `id`s que não podem ser apagados;
  - que os textos do app ficam em português.
- 🔹 **PEQUENA — Arquivos antigos conferidos:** `www/css/`, `www/habit-tracker.css`, `www/models.js`, `www/habit-tracker.js`, `www/routines.js`, `www/home.js` e `railway.json` já não estão no repositório, e nada aponta para eles. Se ainda existirem na sua pasta, pode apagar.

### 🛠️ Servidor
- 🔹 **PEQUENA — Teste do servidor:** o backend liga sem erro e responde em `/api/health`.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.6.1` (versionCode 7).

---

## v1.6.0 — 11/11/2026 · "Agenda e compromissos" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — Compromissos (acontecem uma vez só):** algo com data marcada que **não se repete** e não fica na lista de rotinas para sempre. Exemplos: um casamento, o dentista, uma prova.
  - **Campos:** nome, data, horário (opcional), observação (opcional, ex.: "levar o presente") e cor.
  - **Marcar como feito:** funciona igual às rotinas. Dias futuros só podem ser marcados quando chegarem.
  - **Mudar a data:** dá para editar a data depois. Se mudar de dia, ele volta a ficar como não feito.
- 🟣 **GRANDE — Criar compromisso tocando num dia:** a janela do dia (na semana, no calendário ou na Início) tem o botão **"+ Compromisso neste dia"**, que já vem com a data preenchida. Na mesma janela:
  - o compromisso aparece com **★**;
  - tocar no nome abre a edição;
  - o botão **Excluir** apaga só ele.
- 🟣 **GRANDE — Botões "+ Compromisso" e "+ Rotina" na Agenda:** dois botões grandes logo abaixo do "Hoje", cada um explicando a diferença:
  - **Compromisso** acontece uma vez só.
  - **Rotina** se repete nos dias escolhidos.
- 🟣 **GRANDE — Próximos compromissos na Início:** novo painel com os 5 compromissos mais próximos. Cada um mostra a data em destaque e quanto falta ("hoje", "amanhã", "em 10 dias").
- 🟣 **GRANDE — Compromissos no Configurar:** nova seção com os compromissos que ainda vão acontecer, o botão *Novo compromisso* e **"Limpar os que já passaram"**. Os que já passaram continuam no calendário como histórico, até você limpar.

### 🔄 Mudanças
- 🟣 **GRANDE — "Rotinas" agora se chama "Agenda":** a tela junta **rotinas e compromissos** no cartão de hoje, na semana e no calendário.
- 🔹 **PEQUENA — Jeito de diferenciar na tela:** ★ estrela e check **redondo** = compromisso. Check **quadrado** = rotina. No calendário, o compromisso aparece primeiro no dia, com contorno. No celular, vira uma estrelinha no lugar da bolinha.
- 🔹 **PEQUENA — Início:**
  - "Rotinas de hoje" virou **"Agenda de hoje"**, com etiquetas *Rotina* e *Compromisso*. Tocar no nome abre a edição.
  - O cartão "Rotinas hoje" virou **"Agenda hoje"**.
  - Na "Sua semana", dia com compromisso ganha uma ★.
  - "Amanhã" agora também mostra os compromissos.
- 🔹 **PEQUENA — Janela do dia:** "Adicionar só neste dia" virou **"Pôr uma rotina só neste dia"**, para não confundir com compromisso.
- 🔹 **PEQUENA — Rodapé:** mostra quantos compromissos ainda estão pela frente.
- 🔹 **PEQUENA — Backup:** exportar/importar JSON agora inclui os compromissos.

### 🐛 Correções
- 🔹 **PEQUENA — Atalhos de teclado:** as setas ← → e a tecla H não trocam mais de mês enquanto você digita numa caixa de texto ou com uma janela aberta.

### 🧱 Estrutura do código
- 🟣 **GRANDE — Nova classe `Appointment` (compromisso)** em `comum/js/models.js`. Ela tem os mesmos métodos da `Routine` (`isScheduledOn`, `isDoneOn`, `setDone`), então a Agenda trata os dois do mesmo jeito.
- 🔹 **PEQUENA — Funções novas:** `agendaOn(data)` (rotinas + compromissos de um dia) e `upcomingAppointments()` (próximos compromissos).
- 🔹 **PEQUENA — Novos tokens de cor** `--appt` e `--appt-soft` (âmbar), em `tokens.css` e `tokens.json`.
- 🔹 **PEQUENA — HTML das 3 versões:** pc, tablet e celular ganharam a janela do compromisso, os botões novos e a seção no Configurar. O README tem a lista de `id`s atualizada.

### 🛠️ Servidor
- 🟣 **GRANDE — Tabela `appointments` e rotas `/api/appointments`:** listar, criar, editar (inclusive marcar feito) e excluir.
- 🟣 **GRANDE — Sincronização dos compromissos:** igual a hábitos e rotinas, funcionando offline com fila. No primeiro login, os compromissos do aparelho também são enviados.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.6.0` (versionCode 6).

---

## v1.5.0 — 11/11/2026 · "Uma versão para cada aparelho" (🟣 GRANDE)

### 🧱 Estrutura do código
- 🟣 **GRANDE — Três versões separadas: PC, tablet e celular.** Cada uma tem o **próprio HTML e CSS**, numa pasta só dela. Assim dá para desenhar e mexer em cada uma separado (Figma etc.).
  - `www/pc/` → `index.html` + `estilo.css` (telas de 1025px ou mais)
  - `www/tablet/` → `index.html` + `estilo.css` (721px a 1024px)
  - `www/celular/` → `index.html` + `estilo.css` (até 720px)
- 🟣 **GRANDE — Lógica compartilhada:** o JS fica num lugar só, `www/comum/js/`. Corrigir um bug ou criar uma função vale para as 3 versões de uma vez. Os dados (hábitos, rotinas, conta) também são os mesmos.
- 🟣 **GRANDE — Página de entrada:** `www/index.html` abre sozinha a versão certa pela largura da tela.
  - Se a janela mudar de tamanho, troca de versão automaticamente.
  - Dá para forçar uma versão com `?aparelho=pc`, `tablet` ou `celular`, e voltar ao automático com `?aparelho=auto`.
- 🟣 **GRANDE — Tokens de design compartilhados:** `www/comum/tokens.css` tem as cores, sombras e raios, nos temas claro e escuro. O mesmo conteúdo está em `www/comum/tokens.json`, pronto para importar no Figma pelo plugin Tokens Studio.
- 🔹 **PEQUENA — Guia no README:** como editar cada versão, a lista de `id`s que o JS usa (não podem ser apagados) e o caminho do Figma para o código.
- 🔹 **PEQUENA — Menu enxuto no tablet e no celular:** o HTML deles não tem mais o logo nem o espaçador do menu lateral, que só o PC usa.

### 🐛 Correções
- 🔹 **PEQUENA — Botões da Semana e do Calendário:** os botões ‹ Hoje › e o + empilhavam um embaixo do outro. Agora ficam na mesma linha.

### 🔄 Mudanças
- 🔹 **PEQUENA — Tablet com barra embaixo:** o tablet deitado (até 1024px) agora usa a barra de menu embaixo. O menu lateral ficou só no PC.
- 🔹 **PEQUENA — Resumo da Início no tablet:** os cartões ficam em 3 em cima e 2 embaixo.

### 🗑️ Arquivos antigos (podem ser excluídos)
- `www/habit-tracker.css`, `www/models.js`, `www/habit-tracker.js`, `www/routines.js`, `www/home.js`
- a pasta `www/css/`

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.5.0` (versionCode 5). O APK abre a versão celular, ou a tablet num tablet.

---

## v1.4.0 — 11/11/2026 · "Início" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — Tela Início (resumão unificado):** é a primeira tela do app e junta tudo num lugar só.
  - **Destaque do dia:** saudação, data e um anel com a % de tudo que foi feito hoje (hábitos + rotinas), além de quanto falta para fechar o dia.
  - **Resumão em cartões:** rotinas hoje, hábitos hoje, % da semana, % dos hábitos no mês e maior sequência 🔥. Tocar em *Rotinas hoje* ou *Hábitos hoje* abre a tela correspondente.
  - **Rotinas de hoje** (com horário) e **Hábitos de hoje** lado a lado, marcados com as etiquetas *Rotina* e *Hábito*. Dá para marcar como feito direto ali.
  - **Sua semana:** 7 dias com uma barrinha de progresso (hábitos + rotinas). O dia de hoje fica em destaque e tocar num dia abre a janela daquele dia.
  - **Amanhã:** as rotinas programadas para o dia seguinte.
- 🟣 **GRANDE — Menu principal:** no PC fica **na lateral esquerda**. No celular vira uma **barra fixa embaixo**, como nos apps de celular. Os itens são **Início, Hábitos, Rotinas e Configurar**, e o Configurar fica no canto (embaixo no PC, último à direita no celular).
- 🟣 **GRANDE — Tela Configurar:** um lugar só para gerenciar o app.
  - **Hábitos:** lista com sequência atual e melhor sequência, botão *Novo hábito* e editar.
  - **Rotinas:** lista com a programação e a % dos últimos 30 dias, botão *Nova rotina* e editar.
  - **Preferências:** tema (Claro / Escuro / Auto), conta e servidor, backup (exportar/importar) e versão do app.
- 🟣 **GRANDE — Voltar para o Início:**
  - O botão **‹ Início** aparece no topo em qualquer outra tela.
  - O item **Início** do menu também volta.
  - No celular, tocar no logo volta para o Início.

### 🔄 Mudanças
- 🔹 **PEQUENA — Criar hábito:** agora é pelo botão **+ Novo hábito**, que abre a mesma janela de edição com nome e cor. A barra de adicionar que ficava acima da grade saiu.
- 🔹 **PEQUENA — Lista de rotinas:** saiu da tela Rotinas e foi para o **Configurar**. Na tela Rotinas, o botão **+ Nova rotina** fica ao lado da Semana.
- 🔹 **PEQUENA — Título do topo:** mostra o nome da tela aberta (Hábitos, Rotinas, Configurar).
- 🔹 **PEQUENA — Lembra a última tela:** o app lembra a última tela aberta. Na primeira vez, abre no Início.
- 🔹 **PEQUENA — Rodapé:** mostra o total de hábitos e rotinas e a versão do app.
- 🔹 **PEQUENA — Avisos no celular:** os avisos rápidos (toasts) ficam acima da barra de baixo, sem cobrir o menu.
- 🔹 **PEQUENA — Meses dos hábitos:** ao abrir Hábitos no celular, a fileira de meses já rola até o mês atual.

### 🧱 Estrutura do código
- 🔹 **PEQUENA — Novo arquivo** `www/home.js`, com as telas Início e Configurar.
- 🔹 **PEQUENA — Telas sempre atualizadas:** qualquer mudança em hábito ou rotina atualiza a tela que estiver aberta.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.4.0` (versionCode 4).

---

## v1.3.0 — 11/11/2026 · "Rotinas" (🟣 GRANDE)

### ✨ Novidades
- 🟣 **GRANDE — Aba Rotinas:** o app agora tem duas abas no topo, **Hábitos** e **Rotinas**. Ele lembra qual aba você deixou aberta.
- 🟣 **GRANDE — Rotinas com programação:** cada rotina tem os próprios dias da semana. Exemplo: *Academia* todos os dias e *Estudar* só terça e quarta. O horário é opcional e as rotinas aparecem ordenadas por ele.
- 🟣 **GRANDE — Hoje em destaque:** um cartão grande no topo mostra a data de hoje, as rotinas do dia e um anel com a % concluída. Dá para marcar como feita ali mesmo.
- 🟣 **GRANDE — Semana em blocos:** sete blocos (Dom a Sáb), cada um com as rotinas do dia e um contador (ex.: 1/3).
  - O dia de hoje fica destacado.
  - As setas ‹ › trocam de semana.
  - No celular, os blocos rolam de lado e já abrem no dia de hoje.
- 🟣 **GRANDE — Calendário grande do mês:** cada dia mostra as rotinas com a cor delas. As feitas aparecem preenchidas.
  - Dia com tudo feito ganha um ✓ verde, e hoje fica destacado.
  - No celular, as rotinas viram bolinhas coloridas.
- 🟣 **GRANDE — Marcar rotina como feita:** em qualquer dia, pelo cartão de hoje, pela semana, pelo calendário ou pela janela do dia. Dias futuros não podem ser marcados.
- 🟣 **GRANDE — Janela do dia:** toque em qualquer dia da semana ou do calendário para:
  - ver e marcar as rotinas daquele dia;
  - **adicionar uma rotina só naquele dia** (ex.: estudar numa sexta);
  - **tirar uma rotina só daquele dia**, sem mudar a programação;
  - criar uma rotina nova a partir dali. Se você não escolher dias da semana, ela entra só naquele dia.
- 🟣 **GRANDE — Janela da rotina:**
  - Nome, dias da semana (com atalhos *Todos os dias*, *Dias úteis* e *Limpar*), horário e cor.
  - Estatísticas: feitas nos últimos 30 dias, % de conclusão e total feitas.
  - Excluir, com opção de desfazer.
- 🟣 **GRANDE — Lista "Minhas rotinas":** cada cartão mostra a programação (ex.: "Ter, Qua · 19:00") e a % de conclusão dos últimos 30 dias.
- 🔹 **PEQUENA — Rodapé por aba:** na aba Rotinas, o rodapé mostra quantas rotinas existem e quantas foram feitas hoje.

### 🧱 Estrutura do código
- 🟣 **GRANDE — Classes para separar rotinas de hábitos:** novo arquivo `www/models.js`.
  - `Registro` é a base comum (id, nome, cor).
  - `Habit` é o hábito: marcação diária, sequências e % do mês.
  - `Routine` é a rotina: dias da semana, horário, dias avulsos, dias pulados, data de início e dias feitos. Ela também sabe dizer se acontece numa data (`isScheduledOn`).
- 🟣 **GRANDE — Código da aba Rotinas separado** em `www/routines.js`.
- 🔹 **PEQUENA — Inicialização do app:** agora só acontece depois que todos os arquivos carregam.

### 🛠️ Servidor
- 🟣 **GRANDE — Novas tabelas** `routines` e `routine_done`, criadas sozinhas ao ligar o servidor.
- 🟣 **GRANDE — Novas rotas** `/api/routines`: listar, criar, editar, excluir e `PUT /api/routines/:id/done/:data` para marcar feita.
- 🟣 **GRANDE — Sincronização das rotinas:** funciona igual à dos hábitos, inclusive offline com fila. No primeiro login, as rotinas do aparelho também são enviadas.
- 🔹 **PEQUENA — Login organizado:** a verificação de login virou um arquivo só (`backend/requireAuth.js`), usado por hábitos e rotinas.
- 🔹 **PEQUENA — Backup completo:** o backup (exportar/importar JSON) agora inclui as rotinas.

### 📱 Android
- 🔹 **PEQUENA — Versão do APK:** `1.3.0` (versionCode 3).

---

## v1.2.0 — 11/11/2026 · "Nuvem em casa"

### ✨ Novidades
- **Conta e sincronização:** nova janela **Conta e servidor** (menu ⋮ ou o status no rodapé). Nela você cria a conta ou entra, informando o endereço do servidor.
- **Mesmos dados em todo lugar:** PC, celular e APK usam a mesma conta e os mesmos hábitos.
- **Funciona sem internet:** se o servidor estiver desligado ou fora do alcance, tudo continua sendo salvo no aparelho e entra numa fila. A fila é enviada sozinha quando o servidor volta.
- **Primeiro login:** os hábitos que já estavam no aparelho são enviados para a conta. Se a conta já tiver hábitos, o app pergunta se você quer juntar os dois.
- **Status no rodapé:** mostra se está *Sincronizado*, *Sincronizando…*, *Servidor fora do ar (N na fila)* ou *Salvo só neste aparelho*. Tocar no status tenta de novo.
- **Sincronização automática:** ao abrir o app, ao voltar para ele e a cada 1 minuto.
- **Botão Testar:** confere se o endereço do servidor está certo antes de entrar.
- **App pelo navegador:** o servidor também entrega o app. Abrindo `http://IP-DO-PC:3000`, o endereço do servidor já vem preenchido.

### 🛠️ Servidor
- **Roda no seu PC:** o banco agora é **SQLite**, um único arquivo em `backend/data/habits.db`. Não precisa instalar banco de dados nem contratar serviço.
- **Fácil de migrar:** para levar para outro PC ou mini computador, basta copiar a pasta `backend/data`.
- **Endereços na tela:** ao ligar, o servidor mostra o endereço para usar no PC e no celular.
- **Segredo de login automático:** é gerado e guardado sozinho (`data/jwt-secret.txt`). O `.env` agora é opcional.
- **Rotas novas:**
  - `PUT /api/habits/:id/marks/:data` marca ou desmarca um dia de forma explícita, evitando erros quando a mesma ação é enviada duas vezes.
  - `POST /api/habits/import` envia vários hábitos de uma vez.
  - `GET /api/health` serve para testar a conexão.
- **Mudança de endereço:** as rotas da API agora ficam em `/api/...`.
- **Login mais longo:** o login dura 1 ano.

### 📱 Android
- **Acesso ao servidor da sua rede:** o APK agora consegue falar com o servidor pela rede de casa (`http`). Para isso, foram ajustados `capacitor.config.json` e `AndroidManifest`.
- **Nova versão do APK:** `1.2.0` (versionCode 2).

### 🧰 Atalhos
- **`iniciar-servidor.bat`:** instala o que falta (só na primeira vez) e liga o servidor.
- **`gerar-apk.bat`:** atualiza o projeto Android, compila o APK e coloca `HabitTracker.apk` na Área de Trabalho.
- **`Habit Tracker - Servidor.bat` na Área de Trabalho:** liga o servidor com dois cliques.

### 🔄 Outras mudanças
- O `package.json` da raiz agora só tem o que o app Android usa. O servidor tem o próprio, em `backend/`.
- A pasta do banco (`backend/data/`) e os arquivos `.apk` não vão para o GitHub.

---

## v1.1.0 — 11/11/2026 · "Repaginada"

### ✨ Novidades
- **Visual novo:** layout moderno com cartões, cantos arredondados e ícones próprios.
- **Tema automático:** claro ou escuro, seguindo o do celular/PC. O botão ☀️/🌙 continua trocando manualmente.
- **Navegação por mês:** setas ‹ › passam de mês e também de ano. Novo botão **Hoje** volta para o mês atual.
- **Painel de resumo** no topo:
  - **Hoje:** quantos hábitos você já fez hoje.
  - **Conclusão do mês:** % de dias marcados até agora.
  - **Maior sequência atual:** 🔥 o hábito com mais dias seguidos.
- **Sequência por hábito:** cada hábito mostra quantos dias seguidos tem (🔥) e quantas marcações no mês.
- **Coluna %:** a taxa de conclusão de cada hábito no mês.
- **Grade melhorada:**
  - Mostra o dia da semana (D, S, T…), com o fim de semana destacado.
  - O dia de hoje fica marcado e a grade já abre rolada até ele.
  - Os dias futuros aparecem mais apagados.
  - O quadrado marcado ganha um ✓ e uma animação, e o celular vibra de leve.
- **Paleta de cores:** 8 cores prontas, além de uma cor personalizada. Cada hábito novo já sugere a próxima cor.
- **Janela de edição:** tocar no nome do hábito abre uma janela para mudar nome e cor. Ela mostra a sequência atual, a melhor sequência e o total de dias, e tem o botão de excluir.
- **Desfazer exclusão:** ao excluir um hábito, aparece um aviso com o botão **Desfazer**.
- **Avisos rápidos (toasts):** substituem os pop-ups de alerta do navegador.
- **Atalhos no PC:** ← → trocam o mês, **H** volta para hoje e **Esc** fecha a janela.
- **Backup:** o arquivo exportado agora leva a data no nome. O app checa se o arquivo é válido antes de importar.
- **Tela vazia** com instruções quando ainda não há hábitos.

### 🔄 Mudanças
- O app agora sempre abre no mês atual.
- O clique simples no nome **não troca mais a cor** sem querer. Tudo isso agora fica na janela de edição.
- O seletor de ano « » e o seletor de cor 🎨 foram substituídos pela navegação de mês e pela paleta.

### 🛠️ Backend (API)
- **Correção de segurança:** antes, um usuário logado conseguia marcar dias nos hábitos de outra pessoa. Agora a API confere se o hábito é seu.
- **Tabelas automáticas:** `users`, `habits` e `habit_marks` são criadas sozinhas quando o servidor liga.
- **Nova rota:** `PATCH /habits/:id` edita o nome e a cor de um hábito.
- **Validações:**
  - Email precisa ser válido e a senha precisa ter pelo menos 6 caracteres.
  - O nome do hábito é obrigatório e a cor precisa estar em hexadecimal.
  - A data precisa estar no formato `AAAA-MM-DD`.
- **Formato das datas:** as datas das marcações agora vêm sempre como `AAAA-MM-DD`.
- **Estabilidade:**
  - Um erro no banco de dados não derruba mais o servidor (ele responde com erro 500).
  - O servidor avisa se `JWT_SECRET` ou `DATABASE_URL` não estiverem configurados.
- **Banco local:** o SSL só é ativado para banco remoto, então agora funciona com um Postgres no próprio PC.
- **Novo arquivo** `.env.example` com as configurações que o servidor precisa.

### 💾 Compatibilidade
- Os dados salvos continuam na mesma chave (`habitTrackerData_v1`). Seus hábitos e marcações antigos aparecem normalmente.

---

## v1.0.0
- Versão inicial: grade de hábitos por mês, marcação de dias, cores por hábito, modo escuro, exportar/importar JSON, app Android via Capacitor e API com login.
