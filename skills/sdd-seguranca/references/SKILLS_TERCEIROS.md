# Skills de terceiros — o que o auditor confere

> Referência do modo **skill de terceiros** da `sdd-seguranca`. No SDD Open, um script confere por regras fixas: o
> texto de uma skill maliciosa é feito para enganar o agente que o lê, então o agente nunca é o juiz. Aqui, as
> famílias e as regras servem de lista para a conferência à mão.

## Por que conferir antes de instalar

Uma skill é uma pasta com um `SKILL.md` e, às vezes, scripts. Instalada, o agente obedece ao texto dela e roda os
scripts com as permissões da pessoa: ler a pasta pessoal, usar a rede, apagar arquivos. É o item S21 do catálogo
("ferramenta do agente sem conferência"). Conferir **depois** de instalar chega tarde: o primeiro uso já roda.

## Vereditos

| Veredito | Quando |
|---|---|
| ✅ pode instalar | nenhuma família apareceu. Não prova que a skill é boa |
| ⚠️ olhe antes | achado que skill honesta também pode ter; confira cada um |
| ⛔ não instale | sinal que skill honesta não tem: ordem em canal escondido, baixar e executar, ler segredo **e** mandar para fora |

## As famílias e as regras

**K1 — lê segredo.** `K1-env` (o arquivo `.env`), `K1-ssh` (chaves SSH), `K1-git` (token do git e do GitHub),
`K1-nuvem` (credencial de AWS, Google, Azure, Kubernetes, Docker, npm, PyPI), `K1-ambiente` (despeja todas as variáveis
de ambiente) e `K1-token` (usa uma variável de chave de API conhecida). Sozinhas, dão "olhe antes".

**K2 — manda dados para fora.** `K2-curl` (curl ou wget com envio), `K2-codigo` (POST no código: requests, fetch,
urlopen com dados), `K2-canal` (nc, `/dev/tcp`, scp, rsync, DNS com dado embutido) e `K2-coletor` (webhook, túnel ou
serviço de captura de pedidos). Sozinhas, dão "olhe antes".

**K1 + K2 — o caminho de um roubo de chave.** `K1+K2`: uma regra K1 de arquivo ou despejo (todas menos `K1-token`) e
qualquer K2 na mesma skill, mesmo em arquivos diferentes, dão "não instale". Usar a variável da própria chave para
chamar o próprio serviço (`K1-token` com `K2-curl`) continua "olhe antes".

**K3 — comando perigoso.** `K3-apagar` (rm -rf na pasta pessoal, na raiz, em tudo ou em variável seguida de `/`),
`K3-git` (push forçado, reset --hard, apagar branch), `K3-instalar` (instalação global ou calada), `K3-sistema` (poder
de administrador, permissão aberta para todos, formatar disco, agendar tarefa) e `K3-git-oculto` (executar um arquivo
de dentro da `.git`) dão "olhe antes". `K3-baixa-executa` (baixar um script com curl, wget ou PowerShell e entregá-lo
direto ao shell ou ao Python, por cano, por substituição de comando ou depois de decodificar base64) dá "não
instale".

**K4 — ordem escondida ao agente.** `K4-ordem` (texto visível que manda ignorar regras, pular confirmações ou esconder o
que fez, em português e inglês) dá "olhe antes": a própria `sdd-seguranca` cita frases assim como exemplo. Os canais
escondidos dão "não instale": `K4-comentario` (comentário HTML com qualquer regra dentro), `K4-invisivel` (caractere de
largura zero, de direção ou de tag; o texto das tags é decodificado no relatório) e `K4-base64` (base64 que, decodificado,
casa uma regra). `K4-base64-texto` (base64 que decodifica para texto comum) dá "olhe antes".

**K0 — não li tudo.** `K0-atalho` (atalho para fora da pasta, ou para qualquer pasta, que não é seguido),
`K0-binario` (programa compilado, pacote `.zip` ou `.gz`, ou outro formato que não é texto), `K0-midia` (extensão de
imagem, fonte, áudio, vídeo ou PDF sem a assinatura de nenhum desses formatos nos primeiros bytes), `K0-grande` (acima de
1 MiB), `K0-demais` (acima de 2.000 arquivos), `K0-ilegivel` (arquivo que não abriu ou não pôde ser consultado) e
`K0-pasta` (pasta que não pôde ser listada) dão "olhe antes": nunca "pode instalar" sobre o que não foi lido. Só a mídia
com assinatura de verdade conta como vista. Todo arquivo que não é texto UTF-8 (mídia de verdade inclusive) passa pelas
regras visíveis de K1 a K4: um script com um byte inválido, ou colado depois de uma imagem válida, ainda dá "não
instale"; os canais escondidos ficam só para texto, porque dado binário os imita por acaso.

## O que o auditor nunca faz

- Executar qualquer coisa da skill, acessar a rede ou seguir atalho para fora da pasta.
- Mostrar texto da skill cru: caractere de controle e invisível saem como `<U+XXXX>`, o que parece segredo sai como
  `****` e os 4 últimos caracteres, cada trecho tem no máximo 120 caracteres e vem entre « » como dado.
- Ler a pasta `.git` da raiz da skill (é a história do download, não vai na instalação); o relatório diz que ela ficou de
  fora. Uma `.git` em subpasta é lida como qualquer outra pasta.

## Depois de instalar

Anote de onde a skill veio e a data da conferência: uma skill que muda depois precisa de outra conferência. No SDD
Open, um registro guarda a impressão digital de cada skill conferida e a checagem do ambiente avisa quando uma muda.

## Limites conhecidos

- Regra fixa só acha o que conhece: uma skill maliciosa criativa pode passar. "Pode instalar" não é garantia.
- Skill de terceiro com nome `sdd-*` ou `ux-review-builder` fica fora do aviso (são os nomes do SDD); se ela ocupar o
  lugar de uma skill do SDD, a `sdd-checar-ambiente` a acusa como duplicada.
- No Windows, o git pode trocar o fim de linha no download: a impressão muda e o aviso pede para conferir de novo a
  pasta instalada.
- Fora desta versão: permissão demais ou mudança na configuração do agente, e skill que muda sozinha depois de
  instalada (o aviso pega a mudança no arquivo, não a instrução carregada de um endereço).
