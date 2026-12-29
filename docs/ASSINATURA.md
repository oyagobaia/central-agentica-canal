# Assinatura das versões da Central Agêntica MPV

O `ybcentral atualizar` baixa código do GitHub e roda o `install.sh` dele como root. Sem conferência, quem
controlasse o repositório (ou o clone) executaria código como root em todos os servidores. Por isso a
atualização só instala uma **versão assinada**: uma tag `vX.Y.Z` com assinatura SSH feita pela chave do
projeto.

## Como a conferência funciona

- A chave pública do projeto viaja em `seguranca/assinatura/allowed_signers`, mas **a chave que vale fica
  fora do clone**, em `/etc/ybcentral/assinatura/allowed_signers` (só o root grava). Ao lado dela ficam dois
  marcadores: `ativada` (a proteção já foi ligada nesta máquina) e `instalado` (o commit que foi instalado
  depois de conferido). O marcador adicional `/etc/ybcentral/assinatura-ativada` preserva a exigência de assinatura se a pasta inteira se perder. Quem altera o clone não altera a chave que vale.
- A versão nova só é aceita se for assinada pela chave que **já estava gravada**. A chave do repositório só
  entra na máquina depois que a versão que a traz foi aceita e o instalador dela terminou com sucesso. Troca
  de chave: a versão que traz a chave nova vem assinada pela chave antiga.
- Só vale assinatura **SSH**. Tag assinada em outro formato (OpenPGP, X.509) é recusada, e um arquivo de chaves
  vazio, ilegível ou com linha `cert-authority` também.
- A atualização instala a **tag assinada mais nova** (e não mais a ponta da `main`). Tag sem assinatura, tag
  leve e tag assinada por outra chave são recusadas, com a mensagem dizendo o que fazer. Não existe opção
  para pular a conferência.
- Sem versão assinada mais nova, o que está no clone só é aceito se já tiver sido autenticado: é o commit
  gravado em `instalado`, ou o commit de uma tag assinada válida. Um clone com commit que ninguém assinou é
  recusado.
- Uma vez ativada, a proteção não volta para a adoção: se a chave gravada sumir ou ficar vazia, o comando
  recusa e pede a chave de fora.
- Personalizações (`ybcentral personalizar`): os commits do próprio dono ficam por cima da versão oficial. A
  conferência vale para a versão oficial; o clone precisa conter a versão assinada no histórico.
- O `git` roda neutralizado na conferência (sem configuração global ou de sistema, sem hooks, sem
  `gpg` e com o `ssh-keygen` e o arquivo de chaves fixados na linha de comando). Antes de rodar o instalador, o
  comando confere de novo que a tag não mudou, que o clone está exatamente no commit assinado e que nenhum
  arquivo rastreado difere dele (inclusive os escondidos com `skip-worktree`).
- A volta (`--voltar` e a volta automática) devolve o commit e o estado de assinatura do backup, e por isso
  não repete a conferência da atualização.
- `--sem-baixar` não baixa nem confere nada: roda o instalador com o clone como está. É para quem atualizou o
  clone à mão e sabe o que fez.

### O que esta proteção não cobre

- Quem já escreve como root na máquina (o clone fica na pasta do root) pode trocar a chave gravada ou usar
  `--sem-baixar`. A defesa é contra o repositório e o GitHub, não contra o root.
- O `install.sh` roda a partir do próprio clone (ele registra onde a Central Agêntica MPV está instalada), e não de uma
  extração separada. A conferência de que o clone está exatamente no commit assinado cobre a troca de arquivo,
  mas arquivo novo não rastreado dentro do clone não é examinado.

## A chave da MPV

A chave que assina as versões da Central Agêntica MPV é da MPV. A parte pública vem em `seguranca/assinatura/allowed_signers`, e a
impressão digital é `SHA256:4OcDift0d8xyO5Q2DUHMKBLyVZSBSx7mtuFvkjhd+X4`. A parte privada fica só no computador da MPV que publica as versões,
protegida por senha, e nunca entra no repositório.

### Onde conferir a chave

Não há site para baixar a chave: quem instala e atualiza cada Central Agêntica MPV é a MPV, e a chave chega à máquina pelo
terminal, a partir do computador que assina. Para conferir a chave gravada numa máquina, rode como root:

```bash
awk '{print $3" "$4}' /etc/ybcentral/assinatura/allowed_signers | ssh-keygen -lf -
```

A impressão digital tem de ser a de cima. Se for diferente, não atualize e fale com o suporte da MPV.

## Primeira adoção (máquina que ainda não tem a chave)

- **Instalação nova:** o `install.sh` grava a chave que vem na distribuição em `/etc/ybcentral/assinatura/` e mostra a
  impressão digital. A MPV confere na hora com a de cima.
- **Instalação anterior à chave:** a MPV grava a chave antes de atualizar, copiando o arquivo do computador que
  assina para o servidor (por exemplo para `/root/allowed_signers-mpv`) e, como root:

  ```bash
  install -d -m 755 -o root -g root /etc/ybcentral/assinatura
  install -m 644 -o root -g root /root/allowed_signers-mpv /etc/ybcentral/assinatura/allowed_signers
  ```

  Daí em diante o `ybcentral atualizar` só aceita tag assinada com essa chave. Se o comando da máquina ainda não
  conhece assinatura (versão anterior à 1.2.2), a MPV confere a tag no próprio computador antes de atualizar (é a
  tag que ela acabou de publicar), e o instalador novo encontra a chave gravada e passa a exigir assinatura nas
  próximas.

## Publicar uma versão (MPV)

Na pasta do projeto, no computador que assina, com a chave privada carregada no agente SSH (o Yago abre
por 1 hora, com a senha da chave):

1. `node marca/aplicar-marca.mjs` gera o produto.
2. `node marca/distribuir.mjs "mensagem"` faz o commit, cria a tag assinada e confere a tag com esta chave pública
   antes de terminar. O número da tag é a versão da base de código com o número do build: a 1.2.2, build 1, vira
   `v1.2.201`; o build seguinte, `v1.2.202`; a 1.2.3 da base começa em `v1.2.301`.
3. `git -C distribuicao/ybcentral push --follow-tags` e depois `git -C distribuicao/canal push`.

Uma tag publicada nunca é trocada nem apagada: os clientes recusam tag que mudou.

## Perda ou vazamento da chave privada

Gere uma chave nova, troque `marca/assinatura/allowed_signers` no projeto e grave a chave nova em cada cliente pelo
terminal, como na instalação anterior à chave (a MPV tem acesso root a todos). Só depois publique a primeira versão
assinada com ela. Vazamento é incidente: quem tem a chave antiga consegue assinar código que roda como root nos
clientes, então a troca é no mesmo dia, antes de qualquer outra publicação.
