# TypeAway

Jogo de digitação espacial em WebGL, no estilo ZType: cada letra certa é um disparo da sua nave contra os inimigos que descem pela tela.

**Jogar:** https://rsaesm-byte.github.io/TypeAway/

## Modos

- **A · Padrão**: começa com uma intro cinematográfica em 3D (WebGL). O piloto sai do hangar, sobe na nave e decola; a nave atravessa as nuvens e se afasta da Terra até a órbita, onde o piloto faz um joinha e diz "Vamos lá!". A intro termina com o salto para a velocidade de dobra e pode ser pulada com Esc.
- **B · Bahia**: a versão zoeira, sem intro e com a tela de derrota especial.

## Recursos

- Palavras em **português, inglês e espanhol** (escolha antes de começar)
- **Acentos opcionais**: ligados, á, ã, ç, é, ñ contam como letras diferentes; desligados, as palavras aparecem sem acento (recorde separado por modo)
- **Ritmo estilo jogo de dança**: cada tecla recebe PERFEITO, ÓTIMO, BOM ou LENTO, e a velocidade enche o multiplicador até **x8 FEVER**
- Música sintetizada que acelera com o multiplicador
- Teclado mecânico 3D na tela que acende a tecla pressionada e mostra a próxima
- Nave que ganha velocidade conforme você digita
- Inimigos variados: rápidos, atiradores de mísseis, porta-naves e chefão a cada 5 ondas
- Discos voadores com bônus: disparo duplo, corrente elétrica, câmera lenta, pontos x2, escudo e EMP extra
- Fundo com planetas, galáxia, cometas e asteroides, com bloom e shader psicodélico
- Três dificuldades e recorde salvo por idioma

## Controles

| Tecla | Ação |
|---|---|
| Letras | mira e atira na nave cuja palavra começa com a letra |
| Enter | EMP (destrói tudo perto da nave, 1 por onda) |
| Backspace | solta o alvo atual |
| Esc | pausa |

## Tecnologia

HTML, CSS e JavaScript puro em um único `index.html`, com [Three.js r128](https://threejs.org/) (WebGL) e pós-processamento (UnrealBloom). Sem build, sem dependências locais e sem propaganda.

Para rodar localmente, sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server
```
