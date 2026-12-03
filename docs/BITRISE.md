# Builds na nuvem (Bitrise)

O `bitrise.yml` na raiz gera e publica as duas versões sem precisar de um Mac
local. É a mesma configuração do Ordo, adaptada a este app:

| Workflow | Máquina | Saída | Destino |
|----------|---------|-------|---------|
| `ios-testflight` | macOS, Xcode 27.2 | `.ipa` | App Store Connect → TestFlight |
| `android-play-internal` | Linux (Ubuntu 24.04) | `.aab` | Play Console → faixa **interna** |

Os dois compilam pelos scripts do próprio repositório:

- iOS: `IOS_CONFIG_ONLY=1 ./tool/build_ios_release.sh`, que roda o
  `verify_ios_release.sh` e grava a versão e os `--dart-define`; o Bitrise
  faz o archive e a assinatura;
- Android: `./tool/build_android_release.sh`, que roda o
  `verify_android_release.sh` exigindo a chave de upload.

Um `--dart-define` novo entra nesses dois scripts e passa a valer no Bitrise
e no build local ao mesmo tempo.

Plano: o mesmo **Hobby** do Ordo (grátis, Pay-As-You-Go desligado). A cota de
builds do mês é **da conta**, dividida entre todos os apps.

## Repositório público

Este repositório é público. No Bitrise:

- deixe o projeto **privado** (sem a opção de app público), para os logs não
  ficarem abertos;
- nos Secrets, deixe **Expose for Pull Requests** desligado em todos.

## Como soltar uma versão

O passo a passo completo, com as lojas, está na skill `release`
(`.agent-skills/release/SKILL.md`). Em resumo:

1. Suba a versão e o build com o `tool/version.sh` e faça commit em `main`:
   ```bash
   ./tool/version.sh bump minor
   git commit -am "chore(release): prepare version 1.2.0 build 11"
   ```
2. Crie e envie a tag:
   ```bash
   git tag v1.2.0 && git push origin v1.2.0
   ```
3. A tag dispara o pipeline `release`, que roda os dois workflows.

Para rodar um só à mão: **Start build**, escolha a branch e, em **Target**, o
workflow. Com **"Based on trigger map"**, um build sem tag não casa com nada e
o Bitrise recusa.

O número de build vem do `pubspec.yaml` e vale para as duas lojas no mesmo
pipeline. Cada loja conta os seus números à parte, então o mesmo número no
iOS e no Android não é problema; repetir um número que a loja já recebeu é.

## Assinatura

- **iOS:** automática pela chave da App Store Connect. O passo de archive cria
  ou renova o perfil App Store do app. Só o certificado `.p12` precisa estar
  no Bitrise.
- **Android:** o keystore de upload cadastrado no Bitrise vira o
  `android/key.properties` durante o build.

## Configuração (uma vez só)

Nada disto vai para o repositório. Tudo fica na interface do Bitrise.

### 1. Projeto
1. Em bitrise.io, clique em **New project → Start with Bitrise CI** e conecte
   `dodopok/lecionario-anglicano-app`.
2. Em **CI configuration**, deixe o `bitrise.yml` guardado no repositório
   (**Store in app repository**).
3. Em **Project settings → Repository**, confira a chave SSH, se o projeto
   clonar por SSH: a chave pública precisa estar nas *Deploy keys* do GitHub.

### 2. Project settings → Code signing → Apple
O time é o mesmo do Ordo (`R573HPN65Q`), então dá para reaproveitar:

- **App Store connection:** a mesma chave API da App Store Connect do Ordo
  (Issuer ID, Key ID e `.p8`).
- **Certificates:** em **Add .p12 file**, o mesmo `.p12` Apple Distribution
  do Ordo, com a senha dele. Não é preciso enviar perfis.

### 3. Project settings → Code signing → Android
O keystore de upload **deste app** (não o do Ordo), com a senha do keystore,
o alias e a senha da chave: os mesmos do `android/key.properties` local.

### 4. Project settings → Files
O JSON de uma service account do Play com o id
**`SERVICE_ACCOUNT_JSON_KEY`**. Pode ser a mesma do Ordo, desde que ela
tenha acesso a este app em Play Console → **Usuários e permissões**, com
permissão para lançar na faixa de teste.

### 5. CI configuration → Secrets
- `APP_INTERNAL_IDENTIFIER` (**obrigatório**): o identificador do app na
  Estêvão API. Sem ele o build para logo no começo, porque o app não falaria
  com a API.
- `API_BASE_URL` (opcional): só se não for o endereço de produção, que já é o
  padrão do código.
- `API_KEY` (opcional): a chave do beta do LOC `external_only`, enquanto ele
  existir. Para desligar o beta, apague o secret.

## Se algo falhar
- **"APP_INTERNAL_IDENTIFIER is not set":** cadastre o secret (item 5).
- **`Permission denied (publickey)` no clone:** a chave SSH do projeto não
  está configurada ou não está nas Deploy keys do GitHub.
- **"trigger pattern did not match":** o Target está em "Based on trigger
  map" num build sem tag. Escolha o workflow no Target.
- **"pipelines" não aceito no plano:** troque o `trigger_map` para disparar
  um workflow (`workflow: ios-testflight`) em vez do pipeline.
- **`verify_ios_release.sh` ou `verify_android_release.sh` falha:** é a
  mesma checagem do build local; corrija no repositório.
- **Archive falha na assinatura:** confira a App Store connection e se o
  `.p12` é um Apple Distribution válido.
- **Play recusa o envio:** confira se a service account tem acesso a este
  app e se o id do arquivo é exatamente `SERVICE_ACCOUNT_JSON_KEY`. Enquanto
  o app nunca tiver sido publicado em nenhuma faixa, o Play só aceita
  releases em rascunho: troque `status: completed` por `status: draft` no
  `bitrise.yml` até a primeira publicação.
