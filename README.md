# podcast-em-shorts

[![Sua live vira shorts](guia/assets/banner.jpg)](https://inematds.github.io/podcast-em-shorts/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O podcast-em-shorts é um kit gratuito, em Python, que transforma uma gravação longa (podcast, live, entrevista ou aula) em vídeos curtos verticais. Ele lê a transcrição, aponta os trechos que se entendem sozinhos, corta em 9:16 com o rosto ampliado e a tela embaixo, escreve a legenda palavra a palavra e confere cada quadro. Serve para quem grava muito e não tem tempo de editar. Você precisa de um computador com Python e ffmpeg; nenhuma conta, chave ou serviço pago.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/podcast-em-shorts/guia/**

## Começo rápido

```bash
git clone https://github.com/inematds/podcast-em-shorts
cd podcast-em-shorts
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt faster-whisper
.venv/bin/python pes.py doutor
.venv/bin/python pes.py novo minha-live --video /caminho/da/live.mp4
.venv/bin/python pes.py tudo minha-live --modelo small --idioma pt
.venv/bin/python pes.py revisao minha-live      # aprove na página que abrir
.venv/bin/python pes.py exportar minha-live     # copia só os aprovados
```

## Quanto custa

O guia e o kit são gratuitos e não há cobrança por uso. Tudo roda no seu computador, sem conta nem chave. Você só precisa de assinatura se quiser que o Claude Code ou o Codex conduza os passos: isso é opcional e gasta o limite do seu plano. Confira o preço no site oficial.

- **🧠 IA:** Opcional: o Claude Code ou o Codex lê a skill do kit, roda os comandos e ajuda a escolher trechos e títulos. Isso gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** Transcrição, busca de trechos, corte vertical, legenda, checagens e página de revisão rodam no seu computador, sem gastar assinatura.

## O que vem no kit

Este kit serve para transformar uma gravação longa em vídeos curtos verticais, com legenda e checagem, para você só revisar e aprovar em vez de editar tudo à mão. Para isso, você recebe:

**As peças principais**

- **[Programa que faz tudo em sequência](pes/tudo.py)**: transcreve, escolhe trechos sem alertas, corta, confere os vídeos e mostra o comando para abrir a revisão.
- **[Transcrição e correção de palavras](pes/transcrever.py)**: anota o tempo de cada palavra falada, ou lê uma transcrição pronta, e troca os nomes errados que você indicar.
- **[Buscador de bons trechos](pes/candidatos.py)**: lista trechos de frases inteiras com nota e alertas, como começo no meio da ideia. A nota não prevê audiência.
- **[Avaliador de gancho e título](pes/gancho.py)**: dá nota de 0 a 10 à frase de abertura e ao título e aponta o que rever em cada um.
- **[Montagem do vídeo vertical](pes/render.py)**: acha o rosto, corta em 9:16 e põe título e legenda, com a palavra falada em destaque. Se houver webcam, a tela vai embaixo.
- **[Checagem de imagem, som e texto](pes/quadros.py)**: confere amostras do vídeo: tela preta, som baixo, legenda no rosto e cabeça cortada. No texto, vê início, fim e duração.
- **[Página de revisão e exportação](pes/revisao.py)**: abre os cortes no navegador para você aprovar ou pedir para refazer, e depois copia só os aprovados, com o texto falado.

**O que vem junto**

- **[Ficha da sua marca](marca/marca.json)**: guarda num lugar só as cores, a fonte, o tamanho da legenda, a duração e a quantidade de vídeos.
- **[Regras de corte](regras/REGRAS.md)**: explica 32 critérios de um bom corte e quem confere cada um, com um espaço separado para as suas próprias regras.
- **[Instruções para a sua IA](skill/podcast-em-shorts/SKILL.md)**: ensina o Claude Code ou o Codex a seguir a ordem do trabalho e a parar quando algo falha.
- **[Exemplos prontos](exemplos)**: mostra três vídeos curtos tirados de uma live de 57 minutos, com os dados das legendas e imagens da página de revisão.
- **[Testes do programa](tests)**: verifica se o kit funciona no seu computador, com 36 testes e pequenos vídeos de amostra.

## Comandos

`doutor`, `novo`, `transcrever`, `corrigir`, `palavras`, `candidatos`, `escolher`, `gancho`, `layout`, `render`, `checar-quadros`, `checar-conteudo`, `revisao`, `regra`, `exportar`, `tudo`. Cada um tem `--help`.

Para encontrar os índices usados na escolha manual:

```bash
.venv/bin/python pes.py palavras minha-live --de 540 --ate 600 --busca "liberdade"
.venv/bin/python pes.py escolher minha-live manual --ajustar s1=1239:1255
```

`palavras <ep> [--de <segundos>] [--ate <segundos>] [--busca <texto>]`
mostra frases inteiras que cruzam o intervalo (limites inclusivos). A busca
ignora maiúsculas e acentos e combina com os filtros de tempo; todos são opcionais.
Cada linha traz o índice inicial, o tempo inicial e o índice final:
`[1239] 09:27.7  A IA constrói um paraíso material.[1246]`.
Os índices começam em zero e os extremos de `--ajustar` são inclusivos.
`candidatos` também mostra `ini` e `fim` na tabela legível.

`tudo` imprime o comando de revisão usando o mesmo interpretador em execução
(inclusive o da venv), com `pes.py` relativo quando executado na raiz do kit.
`revisao` imprime o endereço e a dica para acesso pelo celular: rode com
`--host 0.0.0.0` e use o IP deste computador na mesma rede, mantendo a porta exibida.

- **Nada é publicado pelo kit.** Ele gera, checa e organiza; você aprova.
- Marca (cores, fonte, legenda, duração, quantidade) em `marca/marca.json`.
- Regras do kit em `regras/REGRAS.md`; as suas, a partir da R200, em `regras/MINHAS-REGRAS.md`.
- Skill para Claude Code / Codex em `skill/podcast-em-shorts/`.
- Exemplos reais em `exemplos/` (3 shorts de uma live de 57 min).
- Testes: `python3 -m unittest discover -s tests -v`.

Detalhes técnicos: [docs/SPEC.md](docs/SPEC.md) e [docs/IMPLEMENTACAO.md](docs/IMPLEMENTACAO.md).

Fonte Montserrat sob a SIL Open Font License (`marca/fontes/OFL.txt`). Detector de rosto YuNet (OpenCV Zoo), baixado na primeira execução.

---

Feito pelo [INEMA.CLUB](https://inema.club) — IA na prática, de graça.
