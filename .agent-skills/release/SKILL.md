---
name: release
description: Solta uma versão nova do Lecionário Anglicano no iOS e no Android. Pergunta se o build roda no Bitrise ou no Mac local, sobe a versão e o número de build no pubspec.yaml da main (tool/version.sh) e, no Bitrise, cria a tag que dispara os builds. Também prepara as versões nas lojas (App Store Connect e Google Play) com as notas em português, inglês e espanhol, sempre como rascunho. Use sempre que pedirem para gerar, publicar ou subir uma versão ("nova versão", "gerar build", "manda pro TestFlight", "release 1.2", "prepara a versão", "notas da versão"), e antes de mexer em `version:` no pubspec.yaml ou criar uma tag `v*`.
---

# Release do Lecionário Anglicano

Os builds de release rodam no **Bitrise** (`bitrise.yml`, configuração em
`docs/BITRISE.md`). Os scripts locais (`tool/build_release.sh`,
`tool/build_ios_release.sh`, `tool/build_android_release.sh`) continuam
funcionando como alternativa no Mac.

A regra que muda tudo: **no Bitrise, quem dispara o build é a tag `v*`**.
Só fazer o commit da versão não gera build nenhum; a tag é obrigatória.

## Política

- **Tudo fica como rascunho por padrão.** Enviar um IPA ou AAB, criar uma
  versão na loja ou preparar os textos não autoriza mandar para revisão nem
  começar um rollout.
- Só envie para revisão, publique ou promova para produção quando a pessoa
  pedir isso na tarefa atual, para o público e as faixas que ela disser. Se ela
  pedir para publicar direto, não peça outra confirmação.
- Exceção já combinada: o Bitrise publica na faixa **interna** do Play com
  status `completed`, então os testadores internos recebem o build assim que o
  envio termina. Qualquer outra faixa segue a regra do rascunho.
- Preserve o que já está configurado nas lojas: países, grupos de teste,
  porcentagem de rollout e textos. Mude só o que for pedido.
- Antes de qualquer envio ou mudança, confira o app pela identidade e não só
  pelo nome:
  - iOS e Android: `br.com.caminhoanglicano.lecionarioanglicano`.
  - Google Play: **Lecionário Anglicano**, nunca **Ordo: Ofício Diário e
    Orações**. A mesma conta tem os dois apps.
  - App Store Connect: o registro com esse Bundle ID, nunca o do Ordo
    (`br.com.caminhoanglicano.ordo`).
- Se já existe um rascunho, revise e reaproveite. Não descarte um rascunho de
  outra coisa para passar por um bloqueio da tela; explique o conflito e deixe
  como está.
- Atraso de processamento ou de revisão nas lojas é relatado como tal. Nunca
  diga que a versão está no ar quando ela está na fila ou em rascunho.

## 0. Pergunte antes de começar

1. **Onde compilar?**
   - **Bitrise** (padrão, recomendado): não precisa do Mac e envia o build
     sozinho ao TestFlight e à faixa interna do Play.
   - **Local**: `tool/build_release.sh` no Mac do mantenedor, com envio
     manual pelo Xcode Organizer ou Transporter e pelo Play Console.
2. **Qual a versão nova?** Deduza das mudanças desde a última versão e
   proponha (ex.: `1.2.0`); não invente nem some duas vezes. O número de build
   não se pergunta: é sempre o atual **+1**.
3. **Até onde ir nas lojas?** Rascunho (padrão), revisão, ou quais faixas.

Não siga sem a resposta das duas primeiras.

## 1. Verificações comuns

- Leia o `README.md`, o `docs/release-checklist.md`, o `docs/versioning.md` e
  o `git status`. Não mexa em mudanças que não são da versão.
- Partir da `main` atualizada (`git pull`).
- `./tool/version.sh` mostra a versão atual (`X.Y.Z+N`). **Nunca reutilize um
  número de build**: as lojas recusam número repetido. Bitrise e build local
  compartilham a mesma sequência.
- Confirmar que não existe a tag (`git ls-remote --tags origin "v<versão>"`).
- O que entra na versão deve ter passado por `flutter analyze` e
  `flutter test`, ou pelo escopo de testes que a pessoa pedir. Não rode um
  release em cima de uma `main` vermelha.

## 2. Versão na `main`

Toda subida de versão fica registrada na `main`, e essa é uma autorização
permanente para este commit:

1. Mova a versão só pelo script, que também sobe o build:
   ```bash
   ./tool/version.sh bump patch   # ou minor, major, build
   ./tool/version.sh set 1.2.0    # versão exata, build +1
   ```
2. Faça o commit só do `pubspec.yaml`:
   ```bash
   git add pubspec.yaml
   git commit -m "chore(release): prepare version <versão> build <build>"
   ```
3. Envie para a `origin/main`. Se o push for recusado ou a `main` estiver
   protegida, **não force**: explique o bloqueio e siga só com o que ainda
   for possível.

## 3a. Build no Bitrise

1. Com o commit da versão já na `main`, crie e envie a tag:
   ```bash
   git tag v<versão> && git push origin v<versão>
   ```
   Se for um segundo build da mesma versão (`./tool/version.sh bump build`),
   use `v<versão>-<build>` (ex.: `v1.2.0-12`): a tag precisa ser única e
   continuar começando com `v`.

   **Numa sessão na nuvem** (Claude Code na web ou no app), o push da tag
   cai no proxy e a API do GitHub não cria a tag. Não insista: envie o
   commit da versão e peça à pessoa para criar a tag nesse commit (passe o
   SHA):
   - no Mac: `git fetch origin && git tag <tag> <sha> && git push origin <tag>`;
   - no GitHub: **Releases → Draft a new release**, digite a tag nova em
     *Choose a tag*, target `main`, **Publish release**.
2. A tag dispara o pipeline `release`: `ios-testflight` e
   `android-play-internal`. Acompanhe em app.bitrise.io:
   - iOS: depois do envio, 10 a 30 min de processamento da Apple até o build
     aparecer no App Store Connect;
   - Android: a versão aparece em **Teste interno** no Play Console.
3. **Se a tag não disparar nada** (o plano Hobby aceita pipelines: a
   1.54.0 saiu assim), rode à mão: **Start build**, branch `main`, e em **Target**
   escolha o workflow.
4. Siga para a seção 4 quando os dois builds terminarem.

## 3b. Build local (Mac)

1. Faça a seção 2 antes: os scripts leem a versão do `pubspec.yaml` e não a
   mudam.
2. Na raiz do projeto, no Mac, com o `android/key.properties` preenchido e as
   variáveis do build (`APP_INTERNAL_IDENTIFIER` e, no beta, `API_KEY`):
   ```bash
   ./tool/build_release.sh
   ```
   O `.ipa` sai em `build/ios/ipa/` e o `.aab` em
   `build/app/outputs/bundle/release/`.
3. Envie o `.ipa` pelo Xcode Organizer ou pelo **Transporter** e espere o
   build terminar de processar no App Store Connect antes de anexar.
4. O `.aab` sobe no Play Console (seção 6).
5. **Não crie tag `v*` para um build feito localmente.** A tag dispararia o
   Bitrise com o mesmo número de build, e as lojas recusariam o envio.

## 4. Notas da versão

Escreva notas baseadas no que de fato mudou (commits e PRs desde a última
versão), curtas e iguais em conteúdo nos três idiomas das fichas:

- Português (Brasil): `pt-BR`
- Inglês (EUA): `en-US`
- Espanhol: o idioma que a ficha já usa. No Play pode ser **Español
  (Latinoamérica)** (`es-419`), **Español (España)** (`es-ES`) ou os dois
  (`docs/play-store-metadata.md`); preencha todos os que existirem.

Nunca anuncie algo que não está no build. O conteúdo litúrgico vem da API:
não descreva leituras ou livros que dependem dela como novidade do app.

## 5. App Store Connect

1. Abra o app com o Bundle ID `br.com.caminhoanglicano.lecionarioanglicano`
   e crie ou atualize a versão igual à do `pubspec.yaml`. Reaproveite o
   rascunho que existir; não crie versão duplicada nem anexe outro build.
2. Em cada idioma que já existe, copie o **Promotional Text** da última versão
   publicada, sem mudar o texto, a menos que peçam.
3. Preencha **What's New** com as notas de cada idioma.
4. Anexe o build processado com a mesma versão e o mesmo número de build.
5. Revise e salve como rascunho. Só envie para a revisão da Apple se pedirem.

## 6. Google Play

1. Abra **Lecionário Anglicano** e confira o pacote
   `br.com.caminhoanglicano.lecionarioanglicano`.
   - **Bitrise**: o AAB já está na biblioteca e na faixa interna.
   - **Local**: envie o AAB e confira o *version code* e o *version name*.
2. Crie ou atualize só as faixas pedidas. Para levar o mesmo build a outra
   faixa (teste fechado, produção), reaproveite o app bundle já enviado e
   preserve os países e os testadores de cada faixa.
3. Adicione as notas em todos os idiomas da ficha e confira que o Console
   mostra todos.
4. Salve como rascunho. Envie para revisão só se pedirem, e comece o rollout
   de produção só se produção foi pedida, mantendo a porcentagem configurada
   a menos que peçam outra.
5. Depois de enviar, confira a **Visão geral da publicação** e o status de
   cada faixa.

## 7. Relatório final

Diga:
- o app (identidade) e a versão/build;
- onde está o build: link do Bitrise ou pasta local;
- os idiomas salvos em cada loja;
- o status de cada plataforma e faixa, distinguindo rascunho, processamento,
  verificações automáticas, em revisão, disponível para testadores e rollout
  de produção.

Se algo mudou em assinatura, permissão ou `--dart-define`, a mudança entra em
`tool/build_ios_release.sh` e `tool/build_android_release.sh`, que o Bitrise
também usa. Um secret novo precisa ser cadastrado no Bitrise
(`docs/BITRISE.md`, item 5).

## Erros comuns

| Sintoma | Causa | O que fazer |
|---|---|---|
| Loja recusa "build already used" | número de build repetido | `./tool/version.sh bump build` e outra tag |
| Tag criada, nenhum build | tag fora do padrão `v*`, ou pipelines não aceitos | conferir o nome; rodar à mão com Target |
| Build para em "APP_INTERNAL_IDENTIFIER is not set" | secret faltando no Bitrise | `docs/BITRISE.md`, item 5 |
| Archive iOS falha na assinatura | certificado vencido ou ausente | `docs/BITRISE.md` |
| Play: "caller does not have permission" | service account sem acesso a este app | Play Console → Usuários e permissões |
| Play: "Only releases with status draft…" | app ainda nunca publicado | `status: draft` no `bitrise.yml` até a primeira publicação |
