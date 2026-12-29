# Lançar uma versão da Central Agêntica MPV

Este documento é para a MPV, que publica a Central Agêntica MPV. Quem só usa não precisa dele: o roteiro da atualização está
em [ATUALIZAR.md](ATUALIZAR.md).

## Número da versão

O arquivo `VERSION` traz a versão da base de código sobre a qual a Central Agêntica MPV foi montada. A tag de cada publicação soma o
número do build: `vX.Y.(Z*100+build)`. A 1.2.2, build 1, vira `v1.2.201`; o build seguinte, `v1.2.202`; a 1.2.3
começa em `v1.2.301`. O `ybcentral atualizar` instala sempre a tag assinada mais nova, então o número só sobe.

## Passo a passo

Na pasta do projeto, no computador que assina:

1. `node marca/aplicar-marca.mjs`: gera e confere o produto.
2. `node marca/distribuir.mjs "mensagem"`: faz o commit, monta o canal, cria a tag assinada com a chave da MPV e
   confere a tag com a chave pública que vai junto (`seguranca/assinatura/allowed_signers`). Se a assinatura
   falhar (chave fora do agente SSH, por exemplo), ele para e diz o que fazer; rodar de novo cria só a tag.
3. `git -C distribuicao/ybcentral push --follow-tags` e depois `git -C distribuicao/canal push`.

Uma tag publicada nunca é trocada nem apagada. Detalhes da chave: [ASSINATURA.md](ASSINATURA.md).

## Por que o aviso às vezes mostra o commit

O aviso de versão nova (terminal, recado ao Admin e faixa do painel) compara a versão instalada com a publicada.
Se os números são diferentes, mostra só eles ("1.2.2 -> 1.2.3"). Se são iguais, o aviso mostra o commit curto
dos dois lados ("1.2.2 (abc1234) -> 1.2.2 (def5678)"), o que acontece em cada build novo sobre a mesma versão da
base.
