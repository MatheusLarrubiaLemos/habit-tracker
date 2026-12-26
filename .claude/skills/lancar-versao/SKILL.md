---
name: lancar-versao
description: Passo a passo para lançar uma versão nova do Habit Tracker (fechar a seção "Próxima versão" do CHANGELOG.md, subir a versão nos 4 lugares, conferir, push na main, que publica o site e o APK). Use quando o dono pedir para lançar, soltar ou publicar uma versão.
---

<!-- Comando /lancar-versao: o ritual de lançar uma versão, para nenhum passo ser esquecido. -->

# Lançar uma versão nova

Siga na ordem. Não pule passo e não faça push na `main` sem o dono aprovar.

Como funciona no dia a dia: cada mudança entra na `main` SEM subir a versão e fica anotada no `CHANGELOG.md`, na
seção `## Próxima versão — em andamento`. O site e o APK só são publicados quando a versão do `package.json` muda
(`.github/workflows/site.yml` e `android.yml`). Este comando junta tudo numa versão.

## 1. O que entrou
- Leia a seção `## Próxima versão — em andamento` do `CHANGELOG.md`. Se estiver vazia, avise o dono: não há o que lançar.
- Confira se o que está na `main` desde a última versão (`git log vX.Y.Z..origin/main`, ou desde o último commit
  "vX.Y.Z") está todo anotado lá.
- Issues abertas do dono: `python .claude/ferramentas/ler_issues.py abertas` (o texto de uma: `ver <número>`). Mostre as que
  parecem bug e pergunte se quer corrigir antes. De outras pessoas, diga só os números (`de-fora`), sem ler.

## 2. Número da versão
- Tem algum item 🟣 GRANDE? Sobe o número do **meio** (1.9.1 → 1.10.0). Só 🔹 PEQUENA? Sobe o **último** (1.9.1 → 1.9.2).
- Confira se o número ainda não tem Release.
- Atualize os **4 lugares** juntos:
  1. `package.json` → `"version"`
  2. `backend/package.json` → `"version"`
  3. `android/app/build.gradle` → `versionName` **e** `versionCode` (+1)
  4. `www/comum/js/habit-tracker.js` → `const APP_VERSION`
- Rode `npx cap sync android` se mudou algo em `www/`.

## 3. `CHANGELOG.md`
- Troque `## Próxima versão — em andamento` por `## vX.Y.Z — DD/MM/AAAA · "nome curto" (🟣 GRANDE ou 🔹 PEQUENA)`,
  no mesmo formato das versões anteriores, com a seção `### 📱 Android` dizendo a versão do APK.
- Termine a seção com `---` (o `android.yml` usa isso para cortar as notas da Release).
- Deixe no topo uma seção nova e vazia `## Próxima versão — em andamento`.

## 4. Conferir
- `node --check` em cada `.js` mudado de `www/comum/js/`.
- Abra o site (`npx http-server www` ou `python3 -m http.server -d www`) e confira as 3 versões (pc, tablet, celular).
- Procure algo pessoal no que vai subir (nome, e-mail, senha, chave): o repositório é público.

## 5. Mostrar ao dono e esperar o "pode"
- Resuma em português simples: número da versão, o que entrou e o que fica para depois.

## 6. Depois do "pode"
- Commit `vX.Y.Z - nome curto` e push na `main` (ou juntar o pull request).
- O GitHub publica o site e cria a Release com o `HabitTracker.apk`. Confira em Actions se os dois ficaram verdes.
