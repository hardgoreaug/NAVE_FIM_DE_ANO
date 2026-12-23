# NAVE / THE OGs. / 2026

E-mail comemorativo de fim de ano para a tripulação da NAVE: **Founding Generation, Class of 2026**.

**OG** é abreviação de *Original Gangster*, gíria para quem estava lá desde o começo. O e-mail traz esse verbete logo abaixo do hero.

![Prévia desktop](previews/previa-desktop-claro.png)

## Estrutura

| Caminho | O que é |
|---|---|
| `index.html` | Mockup de apresentação: o e-mail dentro de uma caixa de entrada, com botões **Claro/Escuro** e **Desktop/Mobile**. |
| `email/nave-the-ogs-2026.html` | O e-mail de verdade, pronto para disparo (tabelas, CSS inline, sem JS). |
| `email/images/` | Assets @2x: logo (claro/escuro), hero com o lettering THE OGs., fluido de encerramento e textura de papel. |
| `previews/` | Capturas estáticas: desktop claro, desktop escuro e mobile. |

## Ver o mockup

Ative o GitHub Pages (Settings → Pages → *Deploy from a branch* → `main` / root). O mockup fica em `https://hardgoreaug.github.io/NAVE_FIM_DE_ANO/`.

Para ver localmente, sirva a pasta (`python3 -m http.server`) em vez de abrir o arquivo direto. A troca de tema mexe no e-mail dentro do iframe, e o navegador bloqueia isso em `file://`.

## Disparo

**Atalho:** `email/nave-the-ogs-2026-envio.html` já vem com as imagens apontando para URLs absolutas deste repositório (raw.githubusercontent.com). Para colar no Gmail: abra esse arquivo no navegador, selecione tudo (Ctrl/Cmd+A), copie e cole na janela de escrever. Não cole o código.

Para disparar por uma ferramenta de envio:

1. Suba `email/images/` para um CDN com HTTPS, ou para a biblioteca de arquivos da ferramenta de envio. Se o Pages estiver ativo, as próprias URLs dele servem: `https://hardgoreaug.github.io/NAVE_FIM_DE_ANO/email/images/...`.
2. Em `email/nave-the-ogs-2026.html`, troque `images/` pela URL absoluta com um localizar-e-substituir (são 9 ocorrências).
3. Teste em Gmail, Apple Mail e Outlook (ou no Litmus / Email on Acid) antes de enviar.

## Tipografia

Ordem das fontes: `Axiforma` (fonte da marca, se estiver instalada na máquina de quem lê), depois `Outfit` (Google Fonts), Helvetica Neue e Arial. O lettering do hero está em imagem, então aparece igual em qualquer cliente.

## Dark mode

- **Apple Mail, iOS Mail, Outlook macOS/iOS:** usam `prefers-color-scheme` e trocam o logo, o hero e o fluido pelas versões escuras.
- **Outlook.com:** troca textos e fundos via `[data-ogsc]` / `[data-ogsb]`.
- **Gmail (app):** inverte as cores sozinho. As imagens ficam claras, como uma folha impressa, e o logo tem um halo para continuar legível.
- **Outlook Windows:** sem a textura de papel (fica só a cor `#F7F5F0`), texto em Arial, layout fixo de 640 px.

Os elementos iridescentes vêm das artes originais da tag de fim de ano. O logotipo foi extraído do vetor original, sem redesenho.
