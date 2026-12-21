---
name: analizza-new-project
description: >-
  Cria do zero um monorepo de cinco módulos: pergunta Java ou Kotlin para o
  backend, separado em {project-name}-api (Spring Boot, presenter/: rotas e
  configuração de entrada) e {project-name}-core (application/domain/infrastructure
  — o core admite Spring), mais buildingBlocks (contratos base de Command,
  Query e domínio, sem Spring), {project-name}-web em Next.js e
  {project-name}-mobile em Expo. O backend vem da API do Spring Initializr e é
  refatorado para multi-módulo Gradle, com Postgres em docker-compose e
  migrations Flyway no core. As convenções de arquitetura (camadas,
  buildingBlocks, exceção de opacidade) são gravadas no arquivo do framework
  de Spec-Driven Development em uso, não como código de exemplo. Use quando o
  usuário pedir "novo projeto", "criar monorepo de quatro módulos", "criar
  monorepo de cinco módulos", "projeto Java com core e api", "projeto Kotlin
  com core e api", "monorepo com web e mobile", ou invocar
  /analizza-new-project. Para Kotlin multi-módulo com Oracle e CQRS, sem
  buildingBlocks/web/mobile, use setup-kotlin-gradle.
argument-hint: "Sem argumentos — o nome vem da pasta raiz; linguagem, group, pacote, versão do Java e dependências são perguntados com defaults"
---

# Novo projeto: monorepo de cinco módulos

```
{project-name}/
├── settings.gradle{dsl-ext}     rootProject.name + os tres include
├── gradlew, gradle/             wrapper do Initializr, na raiz
├── buildingBlocks/              {language} puro: contratos base de Command, Query e domínio
├── {project-name}-api/          Spring Boot: presenter/ (rotas e configuração de entrada)
├── {project-name}-core/         application/, domain/, infrastructure/ — pode usar Spring
├── {project-name}-web/          Next.js
├── {project-name}-mobile/       Expo (app.config.ts; ios/ e android/ gerados, fora do git)
├── docs/domain/                 guia de domínio (gerado depois, pela domain-context-map)
├── docker-compose.yml           Postgres
├── Makefile
├── .gitignore
├── <arquivo do SDD>             convenções de arquitetura
└── CLAUDE.md                    regras que todo agente lê (nome dos handlers)
```

## Quando usar

- Projeto novo, do zero, com backend Java ou Kotlin separado em api e core
- Precisa de web e mobile no mesmo repositório
- **Não** use para o monorepo simples de dois módulos
- **Não** use para Kotlin multi-módulo com Oracle e CQRS sem buildingBlocks/web/mobile — essa é a `setup-kotlin-gradle`

## Entradas

| Entrada | Origem | Default |
|---|---|---|
| `project-name` | Nome da pasta raiz do workspace | — |
| `language` | Perguntar: `java` ou `kotlin` | `kotlin` |
| `group` | Perguntar | `br.com.analizza` |
| `package` | Perguntar | `{group}.{project-name}` |
| `java-version` | Perguntar | `25` |
| `dependencies` | Perguntar | `web,actuator,postgresql,data-jpa,flyway` |
| `boot-version` | Do metadata do Initializr | `default` do metadata |
| `db-name` | Derivado | `{project-name}` com `-` trocado por `_` |
| `app-id` | Derivado | `{package}` sem `-` nem `_`, mais `.mobile` (bundle id do iOS e package do Android) |
| `initializr-type` | Derivado de `language` | `gradle-project-kotlin` se `kotlin`, `gradle-project` se `java` |
| `dsl-ext` | Derivado de `language` | `.kts` se `kotlin`, vazio se `java` |

Não invente a `boot-version`: leia do metadata (passo 3).

A DSL do Gradle segue a linguagem: Kotlin gera `build.gradle.kts` e
`settings.gradle.kts`; Java gera `build.gradle` e `settings.gradle`. Todo
template Gradle desta skill existe nas duas formas — `<nome>.gradle.template`
(Groovy, só Java) e `<nome>.gradle.kts.template` (Kotlin DSL, só Kotlin) — e
só o da linguagem escolhida entra no projeto. Nunca misture DSL no mesmo build.

Se `language` for `java`, `java-version` tem um piso: **16**. Os templates do
`buildingBlocks` usam `record` (`ErrorMessage`) e `Stream.toList()`
(`RuleChecker`), os dois exigem Java 16+. Peça pelo menos `17` — a primeira
LTS que os suporta — e, se o usuário pedir uma versão menor, avise que o
módulo gerado não vai compilar e use o default (`25`) em vez de seguir com o
valor pedido.

## Procedimento

### Passo 1 — Verificar o ambiente

```bash
java -version; node -v; npx -v; docker info > /dev/null 2>&1 && echo "docker OK"
curl -s -o /dev/null -w "%{http_code}" --max-time 5 https://start.spring.io/metadata/client
```

Precisa de JDK compatível com a `java-version`, Node com npx, Docker rodando, e
a API respondendo `200`. **Sem rede, pare e avise** — não escreva `build.gradle`
à mão (ver [referência do Initializr](./references/initializr-api.md)).

Se a pasta não estiver vazia, mostre o conteúdo e confirme com o usuário antes
de escrever qualquer coisa.

### Passo 2 — Coletar as entradas

Pergunte **primeiro `language`** (`java` ou `kotlin`), depois `group`,
`package`, `java-version` e `dependencies`, com os defaults da tabela. O
`project-name` vem da pasta; o `db-name` é derivado.

A `language` escolhida decide qual bloco condicional do template de
convenções entra no projeto gerado e qual arquivo de cada template Gradle é
usado. O `architecture-conventions.md.template` marca trechos que divergem
entre as duas linguagens com `<!-- se kotlin -->` / `<!-- fim se kotlin -->` e
`<!-- se java -->` / `<!-- fim se java -->`: grave sempre **só um dos dois**
blocos e remova os marcadores e o bloco do idioma não escolhido — nunca os
dois juntos, nunca os marcadores sobrando no arquivo final. Os templates
Gradle não usam marcador: a escolha é pelo arquivo (`{dsl-ext}`).

### Passo 3 — Validar o metadata

Siga [referência do Initializr](./references/initializr-api.md), seção "Validar
o metadata". Confirme que a `language`, a `java-version` e a `boot-version`
pretendidas existem em `values` (o metadata traz `language.values` com `java`
e `kotlin`, do mesmo jeito que traz `javaVersion.values`). Se não existirem,
use o `default` do metadata e informe a mudança ao usuário.

Aplique aqui o piso de `java-version` do Passo 2 quando `language=java`: se o
valor pedido for menor que `16`, não gere com ele — use o default e avise.

### Passo 4 — Gerar e reorganizar o backend

Baixe o `starter.zip` com `artifactId={project-name}-api`,
`type={initializr-type}` e `language={language}` — os dois substituem os
literais `type=gradle-project` e `language=java` do exemplo de curl da
[referência do Initializr](./references/initializr-api.md).
**Inspecione antes de extrair**, e siga
[gradle-multi-module.md](./references/gradle-multi-module.md) para promover o
wrapper à raiz, empurrar o resto para `{project-name}-api/` e escrever o
`settings.gradle{dsl-ext}`.

> **Por que `type` muda com `language`:** na API do Initializr, `type` escolhe
> a **DSL** do build (`gradle-project` = Groovy, `gradle-project-kotlin` =
> Kotlin DSL) e `language` escolhe a linguagem do **código-fonte**. São eixos
> independentes na API, mas esta skill os amarra: o `build.gradle{dsl-ext}`
> que o Initializr gera para o `-api` precisa estar na mesma DSL dos templates
> que a skill grava para a raiz, o `-core` e o `buildingBlocks`, senão o build
> sai com DSL misturada. Ver tabela de `type` na
> [referência do Initializr](./references/initializr-api.md).

Em seguida, escreva o `build.gradle{dsl-ext}` da **raiz** — sem ele, os
subprojetos (`buildingBlocks`, `{project-name}-core`) não têm de onde herdar a
versão dos plugins que aplicam sem versão, e o build inteiro morre com "plugin
dependency must include a version number". Siga a seção "build.gradle{dsl-ext}
da raiz" de [gradle-multi-module.md](./references/gradle-multi-module.md): leia
as versões que o Initializr já resolveu no `plugins {}` de
`{project-name}-api/build.gradle{dsl-ext}`, grave-as em
[root-build.gradle.template](./templates/root-build.gradle.template) (java) ou
[root-build.gradle.kts.template](./templates/root-build.gradle.kts.template)
(kotlin) como `build.gradle{dsl-ext}` da raiz, e só depois remova essas mesmas
versões do `plugins {}` de `{project-name}-api/build.gradle{dsl-ext}` (os
plugins continuam aplicados ali, só sem o número da versão, que agora vem da
raiz).

Crie o `{project-name}-core` a partir de
[core-build.gradle.template](./templates/core-build.gradle.template) (java) ou
[core-build.gradle.kts.template](./templates/core-build.gradle.kts.template)
(kotlin), gravado como `{project-name}-core/build.gradle{dsl-ext}` — que
aplica `io.spring.dependency-management` com o BOM do Boot, as
dependências de saída (`data-jpa`, `flyway`, `mail`, driver do Postgres) e
a dependência `api` sobre `:buildingBlocks` — e acrescentar a dependência de
projeto no api.

Confirme com `./gradlew projects` que os dois subprojetos aparecem.

### Passo 5 — Gerar o `buildingBlocks`

Copie `templates/buildingBlocks/{language}/` para
`buildingBlocks/src/main/{src-dir}/{package-path}/`, onde `{src-dir}` é
`kotlin` quando `language=kotlin` ou `java` quando `language=java` — o
diretório-fonte que os plugins `java-library`/`org.jetbrains.kotlin.jvm`
compilam por padrão — e `{package-path}` é `{package}` com os pontos
trocados por `/` (mesmo vocabulário do Passo 8). Mantenha a árvore de
pacotes do template (`application/`, `domain/`, `presenter/exception/`)
abaixo desse caminho, e substitua `{package}` e `{group}` em cada arquivo
copiado.

Por exemplo, para `{package}=br.com.exemplo.projeto`: em Kotlin,
`application/Command.kt.template` vai para
`buildingBlocks/src/main/kotlin/br/com/exemplo/projeto/application/Command.kt`;
em Java, para
`buildingBlocks/src/main/java/br/com/exemplo/projeto/application/Command.java`.
**Não copie para `buildingBlocks/application/...`** (fora de `src/main/...`)
— o build deste módulo não declara `sourceSets`, então valem os
diretórios-padrão dos plugins, e nada fora deles é compilado.

Copie também
[templates/buildingBlocks/build.gradle.template](./templates/buildingBlocks/build.gradle.template)
(java) ou
[templates/buildingBlocks/build.gradle.kts.template](./templates/buildingBlocks/build.gradle.kts.template)
(kotlin) para `buildingBlocks/build.gradle{dsl-ext}`.

Acrescente ao `settings.gradle{dsl-ext}`, junto dos dois `include` já escritos
no Passo 4:

```gradle
include ':buildingBlocks'        // java   (settings.gradle)
include(":buildingBlocks")       // kotlin (settings.gradle.kts)
```

Verificação — obrigatória antes de seguir para o Passo 6:

```bash
./gradlew :buildingBlocks:test --console=plain > /tmp/buildingblocks-test.log 2>&1; gradle_exit=$?; echo "EXIT=$gradle_exit"
compile=$([ "{language}" = kotlin ] && echo compileKotlin || echo compileJava)
classes=$(find buildingBlocks/build/classes -name '*.class' 2>/dev/null | wc -l)
if [ "$gradle_exit" -ne 0 ]; then
  echo "FALHOU: o Gradle falhou — leia /tmp/buildingblocks-test.log"
elif grep -q ":buildingBlocks:$compile NO-SOURCE" /tmp/buildingblocks-test.log || [ "$classes" -eq 0 ]; then
  echo "FALHOU: $compile sem fonte — as fontes ficaram fora de src/main, nada foi compilado"
else
  echo "OK: $classes classes compiladas"
fi
```

Redirect em vez de `| tee`, porque num pipe o `$?` é o do `tee`, não o do
Gradle (ver [armadilhas](./references/pitfalls.md), seção "Verificação").

Precisam sair `EXIT=0` **e** `OK`. `:buildingBlocks:test NO-SOURCE` é
esperado — o módulo só entrega contratos, sem nenhum teste — e por si só não
indica problema. O sinal real de falha é a tarefa de compilação da linguagem
escolhida (`compileKotlin` ou `compileJava`) saindo `NO-SOURCE`, o que também
sai com `exit 0`, ou a contagem de classes chegando a zero: se os arquivos
foram copiados para fora de `src/main/{src-dir}/`, o
`./gradlew :buildingBlocks:test` "passa" sem compilar nem testar nada. É o
primeiro módulo Gradle do monorepo que compila código de verdade — se ele
falhar (por exemplo, pela armadilha do piso de Java do Passo 2) ou a
compilação sair `NO-SOURCE`, nada depois dele vale a pena tentar.

### Passo 6 — Gerar web e mobile

**Antes de gerar, garanta que a raiz já é um repositório Git** — rode `git init`
se ainda não for (o Passo 9 repete essa checagem, então rodar aqui de novo não
tem custo). Sem um repositório na raiz, o `create-next-app` e o
`create-expo-app` criam um `.git` **próprio** dentro de cada pasta; um `git add
-A` posterior grava esses módulos como referência de submódulo (gitlink, modo
`160000`) em vez do conteúdo real, e o `grep` de auditoria do Passo 9 não
detecta isso — os dois módulos inteiros somem do repositório em silêncio (ver
[armadilhas](./references/pitfalls.md)).

```bash
git rev-parse --is-inside-work-tree > /dev/null 2>&1 || git init

npx --yes create-next-app@latest {project-name}-web \
  --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --yes

npx --yes create-expo-app@latest {project-name}-mobile
```

Depois confirme que nenhum dos dois nasceu com repositório Git aninhado e que o
mobile veio com o template certo (ver [armadilhas](./references/pitfalls.md)):

```bash
for d in {project-name}-web {project-name}-mobile; do
  [ -d "$d/.git" ] && echo "ATENÇÃO: .git aninhado em $d"
done
[ -f {project-name}-mobile/package.json ] && { [ -d {project-name}-mobile/app ] || [ -d {project-name}-mobile/src/app ]; } \
  && echo "mobile OK" || echo "mobile FALHOU"
```

Prepare o mobile para rodar no simulador, no emulador e no aparelho sem loja
(o caminho e o porquê de cada item estão em
[mobile-device.md](./references/mobile-device.md)):

1. Copie [mobile/app.config.ts.template](./templates/mobile/app.config.ts.template)
   para `{project-name}-mobile/app.config.ts`. Ele estende o `app.json` gerado
   (que continua sendo a configuração do app) com o `ios.appleTeamId` lido de
   `APPLE_TEAM_ID` — o Team ID do Apple ID gratuito nunca entra no repositório.
2. Grave já os scripts que o primeiro `expo prebuild` escreveria, para que um
   `make mobile-*` não deixe o `package.json` modificado:

   ```bash
   cd {project-name}-mobile && npm pkg set scripts.ios="expo run:ios" scripts.android="expo run:android"
   ```

3. Grave os identificadores nativos no `app.json`: sem eles o `expo prebuild`
   pergunta (e falha sem terminal), e o `mobile-ios-device` precisa do bundle
   para achar o perfil de provisionamento. Use `{app-id}` = `{package}` sem
   `-` nem `_`, mais `.mobile` (o `android.package` não aceita hífen):

   ```bash
   cd {project-name}-mobile && node -e '
     const fs = require("fs"), f = "app.json", j = JSON.parse(fs.readFileSync(f));
     j.expo.ios = { ...j.expo.ios, bundleIdentifier: "{app-id}" };
     j.expo.android = { ...j.expo.android, package: "{app-id}" };
     fs.writeFileSync(f, JSON.stringify(j, null, 2) + "\n");'
   ```

4. Confirme que as versões dos pacotes do Expo casam com o SDK — um patch
   descasado faz o app instalar e fechar ao abrir, sem erro de build:

   ```bash
   cd {project-name}-mobile && npx expo install --check; echo "EXIT=$?"
   ```

   `EXIT` diferente de zero: rode `npx expo install --fix` e confira de novo.

`ios/` e `android/` **não** são gerados aqui: quem os gera é o `expo prebuild`
dos alvos `mobile-*`, e eles ficam fora do git (Passo 7).

### Passo 7 — Arquivos da raiz

Copie [Makefile.template](./templates/Makefile.template) para `Makefile` e
[docker-compose.template](./templates/docker-compose.template) para
`docker-compose.yml`, substituindo `{project-name}` e `{db-name}`. Acrescente
[gitignore-extra.template](./templates/gitignore-extra.template) ao fim do
`.gitignore` que veio do Initializr, substituindo `{project-name}` — não o
substitua. Ele ignora o `ios/` e o `android/` que o `expo prebuild` gera.

O Makefile traz, além de build, testes e execução, os alvos do mobile fora do
Expo Go: `mobile-ios-sim`, `mobile-android-emu`, `mobile-ios-device` e
`mobile-android-device`, com os `doctor-mobile-ios`/`doctor-mobile-android` que
eles chamam antes do prebuild. Não os simplifique: cada variável do bloco
(locale UTF-8, `EXPO_CUSTOM_BUILD_ROOT`, `adb reverse`, `ANDROID_SERIAL`)
contorna uma falha descrita em [mobile-device.md](./references/mobile-device.md).

Confirme que a indentação das receitas do Makefile ficou com TAB:

```bash
[ "$(grep -c $'^\t' Makefile)" -gt 30 ] && echo "TAB OK" || echo "TAB FALHOU"
```

Acrescente ao `{project-name}-api/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/{db-name}
spring.datasource.username={db-name}
spring.datasource.password={db-name}
spring.jpa.hibernate.ddl-auto=none
```

É a única configuração que a skill escreve, e existe porque sem ela o
`make run` não sobe. Ela precisa casar com o `docker-compose.yml`.

### Passo 8 — Gravar as convenções de arquitetura e criar a árvore de camadas

Siga [sdd-frameworks.md](./references/sdd-frameworks.md): detecte o framework,
escolha o destino e grave
[architecture-conventions.md.template](./templates/architecture-conventions.md.template)
com os placeholders substituídos — inclusive `{language}` e `{dsl-ext}`,
gravando só o bloco
`<!-- se {language} -->` correspondente à escolha do Passo 2 e removendo os
marcadores e o bloco do outro idioma.

Se o arquivo de destino já existir, **acrescente uma seção**, nunca sobrescreva.

Em seguida, acrescente ao `CLAUDE.md` da raiz a seção de
[claude-md-handlers.md.template](./templates/claude-md-handlers.md.template),
com `{conventions-file}` = o destino que acabou de gravar (crie o `CLAUDE.md`
com um título `# {project-name}` se ele não existir). Pule se
`grep -qE '^#{1,4} Nome dos handlers$' CLAUDE.md` já achar. O `CLAUDE.md` entra
em contexto sozinho; o arquivo de convenções pode não ser lido — por isso a
regra de nome mora nos dois.

**Crie a árvore de diretórios vazia das camadas descritas no documento**, com
um `.gitkeep` em cada pasta-folha. O diretório-fonte é `src/main/kotlin`
quando `language=kotlin` ou `src/main/java` quando `language=java`; o caminho
de pacote é `{package}` com os pontos trocados por `/`:

```bash
src={project-name}-core/src/main/{src-dir}/{package-path}
mkdir -p "$src/application" \
         "$src/domain/rules" "$src/domain/repositories" "$src/domain/services" \
         "$src/infrastructure/repositories" \
         "$src/infrastructure/data/anticorruptionLayer" \
         "$src/infrastructure/security" \
         "$src/infrastructure/utils" \
         "$src/infrastructure/configuration"

api={project-name}-api/src/main/{src-dir}/{package-path}
mkdir -p "$api/presenter/routes" "$api/presenter/jobs" \
         "$api/presenter/configuration/security" \
         "$api/presenter/configuration/exception"

find {project-name}-core {project-name}-api -type d -empty -exec touch {}/.gitkeep \;
```

Crie também a pasta do guia de domínio, vazia:

```bash
mkdir -p docs/domain && touch docs/domain/.gitkeep
```

É onde a skill `domain-context-map` grava `docs/domain/domain-guide.md`: o
mapa de onde ficam specs, rotas, casos de uso, regras e o glossário do
projeto. O scaffold **não** gera esse arquivo — num projeto sem domínio não há
o que mapear. Ele nasce depois da primeira fatia vertical (ver Passo 11).

Essa é a única metade da proibição antiga que ainda vale: **não escreva
código de domínio.** O documento é a especificação do que deve ser
construído; o scaffold entrega a estrutura de pastas vazia e a especificação,
nada além disso. O `buildingBlocks` do Passo 5 é a exceção deliberada a essa
regra — contratos são forma, não domínio — e continua sendo a única exceção.

### Passo 9 — Git

Se ainda não for repositório, `git init`. Antes de commitar, audite o que entrou:

```bash
git add -A
git diff --cached --name-only | grep -cE 'node_modules|\.next/|\.expo/|build/|-mobile/(ios|android)/'
git ls-files --stage | grep -c '^160000'
```

Os dois `grep` precisam devolver `0`. O segundo pega gitlinks (submódulo
implícito) — se `{project-name}-web` ou `{project-name}-mobile` aparecer como
gitlink em vez de conteúdo real, o `git init` do início do Passo 6 não rodou a
tempo; remova o `.git` aninhado da pasta afetada, rode `git rm -r --cached
<pasta>` e `git add -A` de novo antes de commitar. Faça um commit para o
scaffold.

### Passo 10 — Verificar

Obrigatório. Sem isso não há como afirmar que o scaffold funciona.

```bash
make build > /tmp/build.log 2>&1; echo "EXIT=$?"
```

`build-backend` e `test-backend` dependem de `up`: o teste padrão que o
Initializr gera sobe o contexto Spring inteiro, o que aciona o Flyway e falha
sem Postgres de pé. Por isso `make build` já sobe o banco sozinho — não é
preciso rodar `up` à parte antes.

Exija `EXIT=0` e confirme o resultado dos testes no XML, não pela ausência de
erro (ver [armadilhas](./references/pitfalls.md), seção "Verificação").

Smoke test com o banco de pé:

```bash
make run > /tmp/run.log 2>&1 &
# Até 60 tentativas de 2s (2min). Se estourar sem os dois healthchecks
# responderem, NÃO siga adiante: leia /tmp/run.log e reporte a falha.
for i in $(seq 60); do
  curl -sf http://localhost:8080/actuator/health >/dev/null 2>&1 \
    && curl -sf http://localhost:3000 >/dev/null 2>&1 && break
  sleep 2
done
curl -s http://localhost:8080/actuator/health   # espera status UP
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000   # espera 200
grep -iE 'flyway|hikari' /tmp/run.log | head
```

Se o loop estourar as 60 tentativas sem os dois healthchecks responderem, não
prossiga: leia `/tmp/run.log` (o `make run` está em background com log
redirecionado, então o erro não aparece em lugar nenhum além dele) e reporte a
falha ao usuário.

O log precisa mostrar o Flyway relatando zero migrations e o HikariPool
inicializando — é o que prova que o Postgres foi conectado de fato.

Encerre com SIGINT no grupo de processos do make, confirme que 8080 e 3000
ficaram livres e que não sobrou processo órfão. Depois `make doctor-mobile`
(que roda `expo install --check` e `expo-doctor`) e, por último, `make down`.

Os alvos `mobile-*` **não** entram nesta verificação: o build nativo leva de
10 minutos para cima e o de aparelho precisa de hardware no cabo. Confira só
que o make os lista:

```bash
[ "$(make help | grep -cE 'mobile-(ios|android)')" -eq 6 ] && echo "alvos mobile OK" || echo "alvos mobile FALHOU"
```

Não use `make -n` neles: o make executa de verdade, mesmo em dry-run, as linhas
que chamam `$(MAKE)`, e os alvos de iOS chamam.

### Passo 11 — Relatar

Informe ao usuário:

- A linguagem escolhida (`java` ou `kotlin`) e as versões reais geradas (Boot,
  Java, Next, React, Expo) — leia dos arquivos, não repita as desta skill
- Resultado da verificação com os códigos de saída observados, incluindo o
  `./gradlew :buildingBlocks:test` do Passo 5
- As vulnerabilidades do `npm audit` de web e mobile, deixando explícito que
  **não** foram corrigidas e por quê (ver armadilhas)
- Que o banco sobe sem schema: Flyway com zero migrations e nenhuma entidade é o
  esperado, não defeito
- Em qual arquivo as convenções de arquitetura foram gravadas
- Que o guia de domínio ainda não existe: depois da primeira fatia vertical,
  rodar `/domain-context-map` na raiz do projeto gera
  `docs/domain/domain-guide.md`, e rodar de novo mais tarde confere se ele
  ficou velho. A skill vem neste mesmo plugin, então não há o que instalar
- Como rodar o mobile fora do Expo Go: `make mobile-ios-sim` e
  `make mobile-android-emu` (Debug, contra api e web locais) e
  `make mobile-ios-device` / `make mobile-android-device` (Release, JS
  embutido, sem Metro). Para o iPhone com Apple ID gratuito: `APPLE_TEAM_ID`
  exportado, Modo Desenvolvedor, "Confiar neste computador", o iPhone
  destravado durante o build e o perfil confiado no aparelho depois da
  primeira instalação; o app vence em 7 dias e o mesmo `make` renova o perfil. Quando o mobile ganhar a
  primeira funcionalidade, o runbook dela em `docs/checkpoints/` leva esses
  passos de preparação (a fonte é [mobile-device.md](./references/mobile-device.md))
- Que a skill vai acionar, a seguir, o guardrail de testes de integração (Passo 12)

### Passo 12 — Acionar o guardrail de testes de integração

Como última tarefa do scaffold, **invoque diretamente** — sem perguntar se o
usuário quer pular — a skill `analizza-integration-test`, passando como
padrões o que este scaffold já decidiu (ela confirma cada valor antes de
seguir, conforme o próprio contrato dela — os padrões só evitam repetir
perguntas cuja resposta já se sabe):

```
escopo=ambos linguagem={language} banco=postgres layout=dedicado
```

- `escopo=ambos` — o scaffold sempre cria `{project-name}-web` (Next.js) e
  `{project-name}-mobile` (Expo) além do backend, então os guardrails de
  frontend (typecheck, Vitest, jest-expo) fazem sentido junto com os de
  backend.
- `linguagem={language}` — a mesma escolhida no Passo 2.
- `banco=postgres` — o único banco que este scaffold sobe, via
  `docker-compose.yml`.
- `layout=dedicado` — o projeto já nasce multi-módulo
  (`{project-name}-api` + `{project-name}-core` + `buildingBlocks`), então o
  módulo dedicado `{base}-integration-tests` é o layout coerente, não o
  módulo existente.

A `analizza-integration-test` constrói a infraestrutura descrita (e ainda não
implementada) na seção "Testes" das convenções gravadas no Passo 8:
`BaseIntegrationTest`, Testcontainers, as tasks `test`/`integrationTest`, a
regra ArchUnit que exige IT para todo entrypoint, dublês de saída e cobertura
JaCoCo — e, no frontend, typecheck, Vitest e jest-expo.

O relatório dela fica separado do relatório do Passo 11 — não repita nem
resuma o checklist de conclusão dela aqui; cada skill responde pelo que fez.

## Fora de escopo

Endpoint ou entidade de exemplo, paginação, upload de arquivos, versionamento
da API, observabilidade além do Actuator, Dockerfile da aplicação, CI/CD,
publicação do app em loja (EAS, TestFlight, Play Console) e integração entre
os frontends e o backend — os alvos mobile passam `EXPO_PUBLIC_API_URL` e
`EXPO_PUBLIC_WEB_URL`, mas o código que as lê é da primeira fatia.

Teste de arquitetura executável (ArchUnit, Testcontainers, `BaseIntegrationTest`)
não é escrito por esta skill diretamente — o Passo 12 aciona a skill irmã
`analizza-integration-test`, que constrói essa infraestrutura como última
tarefa do scaffold.

Autenticação, CORS e o formato do corpo de erro têm a **forma** decidida e
documentada nas convenções de arquitetura (Passo 8) — onde o código de cada
coisa mora, como uma falha que precisa ser opaca se comunica. Mas a skill não
escreve esse código: nenhum endpoint de login, nenhum
`GlobalExceptionHandler`, nenhuma configuração de segurança sai do scaffold.
Isso, como o resto da primeira fatia vertical, é trabalho de quem for
implementar, seguindo o arquivo do SDD.

O guia de domínio (`docs/domain/domain-guide.md`) também não sai do scaffold:
quem o gera é a skill irmã `domain-context-map`, quando já houver domínio para
mapear.

A skill entrega a forma. A primeira fatia vertical é escrita por quem for
implementar, seguindo o arquivo do SDD.

## Notas

- Sem Turborepo, Nx ou workspaces npm/pnpm. `-web` e `-mobile` compilam
  independentes, e workspaces não abrangeriam os módulos do backend (Java ou
  Kotlin) de qualquer forma.
- O `create-next-app` também gera `AGENTS.md` e `CLAUDE.md` dentro do `-web`.
- `test-web` roda lint, não testes: o scaffold do Next não traz framework de
  teste. Troque quando houver um.
- `make run` não sobe o mobile. O Metro fica em `run-mobile`; o app nativo,
  nos alvos `mobile-*` (ver [mobile-device.md](./references/mobile-device.md)).
- Os alvos `mobile-ios-*` assumem macOS com Xcode. Os `mobile-android-*` rodam
  em qualquer sistema com Android SDK, mas o bloco foi provado só no Mac.
