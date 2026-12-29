# Backup e restauração da Central Agêntica MPV

Este documento é o roteiro que o Admin segue quando o dono pede "faz um backup" ou "volta ao que era
ontem". O dono não é programador: ele vê só o chat. Os comandos rodam como root, no terminal do servidor.

Resumo: **`ybcentral backup`** guarda tudo o que é do dono numa pasta datada e conferida. **`ybcentral restaurar`**
devolve o conteúdo de um backup, depois de guardar o estado de agora, então restaurar nunca perde dado:
sempre dá para voltar.

## Fazer um backup

```bash
sudo ybcentral backup                  # backup completo
sudo ybcentral backup --sem-casas      # sem as casas dos agentes (só se o disco estiver curto)
sudo ybcentral backup --simular        # mostra o que faria, sem criar nada
```

Cada backup vira uma pasta `/var/backups/ybcentral/<AAAAMMDD-HHMMSS>-manual/` (permissão 700, só root). No
fim o comando imprime a pasta, o tamanho e o comando para restaurar. Todo arquivo é aberto (`tar -tzf`)
antes de seguir: se algum não abrir, o comando para e diz o motivo.

### O que entra

| Arquivo da pasta | O que leva |
|---|---|
| `config.tar.gz` | `/etc/ybcentral` inteiro: `web.env`, `ybcentral.env`, `agentes.json`, tokens, segredos, hash da senha do painel |
| `dados.tar.gz` | `/var/lib/ybcentral`: as casas dos agentes (memória, conversas, uploads, rotinas), os cofres e os dados do painel |
| `admin.tar.gz` | `/opt/ybcentral/admin`: `CLAUDE.md`, `AGENTS.md`, uploads e skills do Admin |
| `transcricoes-admin.tar.gz` | a conversa do próprio Admin |
| `extras.tar.gz` | só existe se uma edição que estende a Central Agêntica MPV pedir caminhos a mais (ver "Para quem estende") |
| `MANIFESTO.txt` | quando foi feito, o motivo, a **versão e o commit instalados**, os agentes, se as casas entraram e o sha256 dos arquivos de configuração |

Com `--sem-casas`, `dados.tar.gz` leva tudo de `/var/lib/ybcentral` **menos** `agentes/*/home` (a memória e as
conversas dos agentes). Os cofres entram do mesmo jeito.

### O que não entra

- O código da Central Agêntica MPV (`/opt/ybcentral/app`) e o clone: vêm do GitHub e o instalador regrava.
- A imagem dos agentes e os containers: o `ybcentral imagem construir` e o `ybcentral agente recriar` refazem.
- Programas que alguém instalou dentro do container, fora da casa do agente.

### Os motivos que aparecem na lista

| Motivo | Quem fez |
|---|---|
| `manual` | você, com `ybcentral backup` |
| `atualizar` | o `ybcentral atualizar`, antes de mexer em qualquer coisa |
| `antes-de-restaurar` | o `ybcentral restaurar`, para você poder desfazer a restauração |
| `antes-de-voltar` | o `ybcentral atualizar --voltar` (ou a volta automática), pelo mesmo motivo |

## Ver os backups

```bash
sudo ybcentral backup listar
```

Mostra, para cada pasta: a data, o motivo, a versão, o tamanho e se as casas dos agentes entraram. Uma pasta
sem `MANIFESTO.txt` aparece como "incompleto": o backup foi interrompido (disco cheio, por exemplo) e não
serve para restaurar.

## Restaurar

```bash
sudo ybcentral restaurar /var/backups/ybcentral/<pasta> --simular   # primeiro, só olhar
sudo ybcentral restaurar /var/backups/ybcentral/<pasta>
```

Na ordem:

1. Confere que o backup abre (todos os `.tar.gz`) e que tem `MANIFESTO.txt`.
2. Recusa se a **versão** do backup for diferente da instalada. O motivo: devolver configuração e dados de
   uma versão para o código de outra pode deixar o sistema inconsistente. Para voltar código e dados juntos,
   use `sudo ybcentral atualizar --voltar <pasta>`. Para restaurar só os dados e a configuração mesmo assim,
   `--mesmo-assim`.
3. Recusa se existirem agentes criados **depois** do backup (restaurar o `agentes.json` os tiraria do painel;
   as pastas deles ficariam, mas sumiriam da lista). `--mesmo-assim` também libera isso.
4. Faz um backup do estado de agora, com o motivo `antes-de-restaurar` (com as casas dos agentes).
5. Para os agentes que estavam ligados.
6. Devolve `/etc/ybcentral`, `/var/lib/ybcentral` (as casas, se o backup as tiver) e a pasta do Admin, por cima,
   sem apagar arquivo novo que o backup não conhecia. A conversa do Admin não é tocada, para o chat em que
   você está não voltar no tempo.
7. Confere por sha256 que configuração, Admin e cofres ficaram idênticos aos do backup.
8. Religa os agentes que estavam ligados.
9. Agenda o reinício do Admin para o fim, solto do chat (o mesmo roteiro do `ybcentral atualizar`), porque o
   comando pode estar rodando dentro do próprio Admin. Ele nunca reinicia o Admin no meio.

O painel (`ybcentral-web`) só lê o `web.env` quando sobe. Se ele ainda mostrar valores antigos depois de
restaurar, reinicie-o de fora do chat: `sudo systemctl restart ybcentral-web`.

Para desfazer uma restauração: `sudo ybcentral restaurar /var/backups/ybcentral/<pasta antes-de-restaurar>`. O
comando imprime essa pasta no fim.

## Quando usar `restaurar` e quando usar `atualizar --voltar`

| Situação | Comando |
|---|---|
| O dono apagou ou estragou dados, e a versão instalada é a mesma do backup | `ybcentral restaurar <pasta>` |
| A atualização deu problema e o dono quer o código de antes | `ybcentral atualizar --voltar <pasta>` |

O `--voltar` faz o que o `restaurar` faz com a configuração e o Admin e também volta o clone ao commit do
backup, reinstala, reconstrói a imagem e recria os agentes. Ele não restaura as casas dos agentes.

## Copiar o backup para fora do servidor

Há um jeito automático: `sudo ybcentral backup-fora configurar` manda uma cópia cifrada toda madrugada para uma conta sua
(Backblaze B2 ou Hetzner Storage Box) e prova que ela volta. Ele chega desligado, e você liga junto com o suporte do MPV. O passo a passo está em
`extensoes/backup-fora/BACKUP-FORA.md`. O jeito manual vem a seguir.

Um backup que mora só na VPS some junto com ela. Copie de vez em quando para outro lugar. Ele guarda chaves e
o hash da senha, então só por canal seguro (SSH) e para um lugar que só o dono acessa.

```bash
# do seu computador, puxando a pasta inteira
scp -r root@seu-servidor:/var/backups/ybcentral/20261018-093000-manual ./backups-ybcentral/

# ou com rsync, que só envia o que mudou
rsync -a root@seu-servidor:/var/backups/ybcentral/ ./backups-ybcentral/
```

Para restaurar a partir de uma cópia, devolva a pasta ao servidor (`rsync -a ./backups-ybcentral/<pasta> root@seu-servidor:/var/backups/ybcentral/`)
e rode `sudo ybcentral restaurar` apontando para ela.

## Regras que valem sempre

- **Nenhum comando da Central Agêntica MPV apaga backup.** Só o dono pede para apagar um, e o Admin nunca apaga o mais
  recente nem um `antes-de-restaurar` ou `antes-de-voltar`.
- Se o disco encher, o `tar` falha e o comando diz isso sem seguir. Libere espaço (`du -sh /var/backups/ybcentral/*`,
  `podman image prune`) e rode de novo.
- Backup tem segredos. Nunca cole o conteúdo de `config.tar.gz` ou `cofre.env` no chat.

## Para quem estende a Central Agêntica MPV

O `lib/backup.sh` tem quatro funções pequenas, com um padrão que não faz nada. Uma edição que estende a Central
Agêntica MPV (a enterprise, por exemplo) carrega o arquivo e **redefine** as que precisar:

| Função | Para que serve |
|---|---|
| `backup_caminhos_extras` | imprime, um por linha, caminhos absolutos que também entram no backup (viram o `extras.tar.gz` e voltam no `restaurar`) |
| `backup_aplicar_retencao <pasta-dos-backups>` | roda depois de cada backup criado. O padrão não apaga nada |
| `depois_de_restaurar <pasta>` | roda no fim de um `ybcentral restaurar` que deu certo |
| `depois_de_atualizar <resultado>` | roda no fim de um `ybcentral atualizar`; o resultado é `concluida`, `incompleta` ou `voltou-sozinho` |

Tanto `ybcentral restaurar` quanto `ybcentral atualizar --voltar` conferem o manifesto antes de alterar a instalação. Backups novos incluem o SHA-256 de cada pacote. Se um backup antigo registrou a memória enquanto o agente a escrevia, os hashes individuais podem divergir do arquivo compactado. Nesse caso, preserve a cópia original e use um backup conferido para a restauração.

Se o Web usa uma pasta de dados externa, mantenha o mesmo `YBCENTRAL_WEB_DATA` no serviço e no `web.env`. A cópia confere se poderá localizar os dados ao restaurar. A cópia, a restauração e a retomada conferem a origem das montagens declaradas no fstab para os dados, o Admin, a configuração e a pasta física do Web. A conferência inclui a raiz, o volume dos backups e do diário, o programa e as conversas do Admin, os volumes internos dos agentes, as origens de bind e os dois destinos registrados quando o Web mudou de pasta. O verificador confere a montagem visível pelo caminho aberto e as submontagens de binds recursivos. Montagens noauto e automount precisam estar ativas. Para Btrfs, declare o subvolume utilizado se ele diferir da raiz do sistema de arquivos. Montagens administradas fora do fstab precisam ser conferidas pelo administrador e mantidas estáveis durante a operação. Se faltar um desses volumes, ou se a pasta principal tiver desaparecido enquanto há recursos empresariais, ele pede que a montagem seja recuperada antes de concluir o backup.

### Recuperar uma restauração interrompida

Antes de extrair, a CLI mostra o comando para recuperar o estado anterior. Rode `sudo ybcentral restaurar /var/backups/ybcentral/<pasta-antes-de-restaurar>` se houver interrupção, inclusive após reiniciar a VPS. Use a pasta original criada nessa VPS. A CLI guarda em quarentena os arquivos introduzidos pela tentativa e restaura o conteúdo anterior. Arquivos alheios criados depois são preservados. A CLI registra quais agentes e se o painel estavam ativos antes da primeira parada. Se a interrupção ocorrer durante a preparação, o mesmo comando religa os serviços. Depois da extração, os serviços voltam após a conferência. Para uma origem compartilhada, reserve espaço para uma cópia privada dos pacotes.

O registro local associa os caminhos originais aos índices dos arquivos em quarentena. A quarentena fica na pasta do backup anterior ou, para outro volume, na raiz protegida desse volume, em `.ybcentral-recuperacao-<id>`. O nome `recolhido-N` corresponde ao campo `slot` de cada caminho em `itens`. Uma referência privada ao arquivo distingue o objeto publicado pela restauração de outro criado depois com o mesmo nome. Ao concluir, o registro fica em `restauracao-concluida.json` na pasta do backup anterior.

Na restauração empresarial, a CLI confere as concessões com os agentes parados. Para uma retomada, ela registra a identidade da casa, do cofre, do diretório do runner e do container que recebiam cada concessão. Se uma casa ou um container tiver sido substituído, os serviços ficam parados até que o administrador confira o destino. O cadastro pode estar incompleto depois da interrupção. O diário e a cópia anterior permitem conferir a identidade sem depender desse cadastro parcial. Um diário de desenvolvimento que não registrou o cofre e o runner, ou uma mudança de numeração do dispositivo após reiniciar, exige conferência administrativa antes de retomar as concessões. Em volumes distintos, as reservas de arquivos permanecem nas pastas privadas indicadas em `originais-locais`.

Os pacotes nativos ficam em diretório privado do root. Durante a restauração, mantenha esses pacotes sem alterações por outros processos administrativos. Uma restauração já concluída segue a regra normal de sobreposição: restaurar o backup anterior recupera seu conteúdo e preserva arquivos adicionais. A quarentena automática de adições se aplica à retomada de uma tentativa interrompida.
