---
name: documentario-html-cinematografico
description: Cria um documentário animado em um único index.html, com SVG, Ken Burns, narração PT-BR (Web Speech), trilha com ducking (Web Audio) e modo gravação limpo. Use para documentário em HTML puro.
---

# Documentário HTML cinematográfico (arquivo único)

Gera um documentário completo em um único `index.html`, usando só HTML5, CSS3 e JavaScript puro. Nada de bibliotecas, CDNs, imagens ou áudios externos. Tudo é desenhado em SVG inline, animado em CSS/Canvas e narrado/sonorizado pelo próprio navegador.

## Quando usar

- Pedidos de documentário, minidocumentário ou vídeo cinematográfico em HTML.
- Quando o usuário quer um player com narração automática, legendas e gravação de tela limpa.
- Não use para editar um vídeo enviado pelo usuário nem para gerar MP4 (para isso, use as skills de vídeo animado).

## Entradas

- **Tema** (ex.: Natal, Carnaval, história de uma cidade).
- **Formato**: 16:9 (YouTube) ou 9:16 em 1080x1920 (Reels/Shorts).
- **Estilo e tom** (ex.: cinematográfico, dramático, luz quente e sombria).
- **Duração**: padrão de aproximadamente 90 segundos em 6 cenas.

Se algo faltar, assuma valores padrão e diga quais foram escolhidos.

## Regras não negociáveis

- Entregar **um único arquivo** `index.html` completo, pronto para salvar e abrir.
- Zero bibliotecas, zero CDN, zero imagem ou áudio externo.
- Código completo, sem abreviar trechos e sem comentários do tipo "insira o restante aqui".
- Nenhum áudio começa antes do clique do usuário em Play (o `AudioContext` nasce dentro desse clique).

## Estrutura do arquivo

### 1. CSS
- Variáveis de cor e tipografia com `clamp()` para legendas legíveis.
- Palco com `aspect-ratio` correto (16:9 ou 9:16) e `overflow: hidden`.
- Camadas por profundidade: fundo distante, meio, primeiro plano, partículas e legenda.
- Legenda na parte inferior com `text-shadow` forte e fundo semitransparente.
- Fade entre cenas com `opacity` e transição de 1,2 s.
- Classe `.clean-mode` que oculta todos os controles e menus.

### 2. HTML
- Palco com as cenas (`<section>` por cena, cada uma com seu SVG).
- `<canvas>` de partículas (poeira, estrelas, neve ou brasas, conforme o tema).
- Legenda sincronizada.
- Barra de controles: Play/Pause, Reiniciar, Cena anterior, Próxima, barra de progresso clicável, seletor de voz, controle de velocidade e botão "Modo Gravação Limpo".
- Overlay de contagem regressiva (3, 2, 1) para o modo gravação.

### 3. JavaScript (ordem interna)
1. **ROTEIRO em JSON no topo do `<script>`**: array de 6 cenas, cada uma com `titulo`, `narracao`, `legenda` (curta) e `duracao` em segundos. A soma deve ficar perto de 90.
2. **Motor de tempo**: use `performance.now()` com tempo acumulado, não `setTimeout` encadeado. Assim pausa, seek e velocidade funcionam sem bugs.
3. **Cenas**: cada cena tem Ken Burns por CSS (`scale` e `translate` animados durante `duracao`), camadas de paralaxe e silhuetas. Um SVG por cena, com `linearGradient`/`radialGradient`, `filter` de brilho (`feGaussianBlur` + `feMerge`) e formas em pelo menos três planos.
4. **Partículas**: canvas com 80 a 150 partículas, `requestAnimationFrame`, pausado junto com o documentário.
5. **Narração (Web Speech API)**: `SpeechSynthesisUtterance` com `lang = 'pt-BR'` e `rate` vindo do controle de velocidade. Carregue as vozes com `getVoices()` e `onvoiceschanged`, filtre `pt-BR` e preencha o seletor. Ao trocar de cena, faça `speechSynthesis.cancel()` antes de falar. A cena avança pelo maior valor entre `duracao` e o fim da fala.
6. **Trilha (Web Audio API)**: pad suave com osciladores, filtro passa-baixa e LFO leve, tudo em um `GainNode` mestre. **Ducking**: no `onstart` da fala, leve o ganho da música para cerca de 0,12 em 0,5 s; no `onend`, suba para cerca de 0,5 em 0,8 s. Nas pausas entre falas, a música sobe sozinha.
7. **Controles**: Play/Pause (também pausa a fala com `pause()`/`resume()`), Reiniciar, anterior e próxima (recalculam o tempo), progresso clicável (seek) e teclas de atalho opcionais.
8. **Modo Gravação Limpo**: adiciona `.clean-mode`, mostra a contagem de 3 segundos, reinicia o documentário e registra `keydown` para ESC, que devolve os controles.

## Checklist antes de entregar

- JSON do roteiro válido: 6 cenas, cada uma com título, narração, legenda e duração.
- Soma das durações próxima de 90 segundos.
- Nenhuma ocorrência de `http://`, `https://` ou `<script src=` externo.
- Nenhum áudio tocando antes do clique em Play.
- Código completo, sem trechos omitidos, do `<!DOCTYPE html>` até o `</html>`.

## Se o código cortar

Nunca peça para refazer tudo do zero. Peça para continuar a partir da última linha recebida, até o `</html>`.

## Polimento depois do primeiro teste

Mudanças pequenas e focadas, uma cena por vez, por exemplo: "deixe o SVG da cena 2 mais detalhado, com raios de luz e nuvens em movimento" ou "deixe a trilha mais grave e emocionante".