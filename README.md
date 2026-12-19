# Aether Ballistics 4 (AB4)

Um *top-down shooter* tático feito em **arquivo único (HTML5 Canvas + JavaScript)**, sem necessidade de build, engine ou instalação. É só abrir no navegador e jogar — tanto no **PC** quanto no **celular**.

> **Status:** Protótipo jogável em evolução. Aberto a feedbacks e recomendações de balanceamento, UX e performance para **Desktop e Mobile**.

---

## O que já tem no jogo

- **3 Personagens (habilidade na tecla `Espaço` / botão mobile):**
  - **Smoker:** Dash de Fumaça.
  - **Ghost:** Furtividade por 5s (inimigos perdem o alvo).
  - **Tank:** Escudo Cinético quebrável por 10s.
- **3 Modos de jogo:**
  - **Estande de Tiro (`Training`):** alvos táticos e ondas leves para teste.
  - **Sobrevivência (`Survival`):** ondas progressivas, inimigos com **Escopeta 12G** após a onda 5, **Boss** a cada 5 ondas e recrutamento de aliados.
  - **Sandbox:** criação livre de alvos, barris explosivos, caixas, curas e munição.
- **Arsenal com 6 armas** (munição limitada e reserva): `M4`, `12G`, `Sniper .338`, `SMG 9mm`, `DMR 7.62` e `Pulso Tático`.
- **Granadas (`G` / botão mobile):** física com colisão, fusível dinâmico e recarga automática.
- **Progressão por Níveis e Tiers:** `TIER 1`, `TIER 2`, `TIER 3` e `TIER ULTIMATE` com pool de 10 melhorias únicas entre ondas.
- **Áudio procedural (Web Audio API):** trilha arcade por cena (`menu`, `gameplay`, `sandbox` e `death`) e efeitos sonoros sem arquivos externos.
- **Suporte a Mobile / Touch:** joystick virtual, botões de ação e `AIM LOCK` automático em dispositivos *coarse pointer*.

---

## Controles

### PC
- `WASD` / Setas — Mover
- `Shift` — Correr (consome stamina)
- `Mouse` — Mirar
- `Botão Esquerdo (LMB)` — Atirar
- `Botão Direito (RMB)` — Mirar / aumentar precisão
- `R` — Recarregar
- `G` — Lançar granada
- `Espaço` — Habilidade do personagem
- `1`–`6` ou `Scroll` — Trocar de arma
- `ESC` — Menu / Pausa

### Celular (Touch)
- **Joystick virtual (esquerda):** mover
- **Botões (direita):** Atirar, Correr, Recarga, Habilidade e Granada
- **Mira:** `AIM LOCK` automático no inimigo mais próximo dentro do alcance

---

## Como rodar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` (ou `AB 4_2.html`) diretamente no Chrome, Edge, Firefox ou navegador mobile.

> **Nota:** o visual usa Tailwind CSS e Google Fonts via CDN. Offline, o jogo continua funcionando com fontes/estilos de fallback.

---

##  Feedbacks e recomendações que estou procurando

Se você testou o jogo (no **PC** ou no **celular**), qualquer comentário ajuda muito — principalmente nestes pontos:

###  PC
- O *feeling* de recuo, espalhamento e precisão dinâmica (parado vs. andando vs. `RMB`) está bom, especialmente na `.338` e na `12G`?
- O ritmo das ondas, a curva dos *tiers* e a dificuldade dos *Bosses* estão equilibrados?
- A colisão das granadas e o posicionamento dos muros na Arena Tática fazem sentido?

### 📱 Celular
- O tamanho e a posição do **joystick virtual** e dos botões atrapalham a visão ou a área de jogo?
- O **`AIM LOCK`** ajuda ou briga com o movimento (principalmente usando o *dash* do Smoker)?
- A leitura do HUD (vida, stamina, munição e botões de arma) fica confortável na sua tela?

###  Recomendações gerais (PC + Celular)
- O que você adicionaria, simplificaria ou cortaria para deixar o jogo mais divertido **nas duas plataformas ao mesmo tempo**?
- Alguma ideia de melhoria de performance, UX, acessibilidade ou novas mecânicas que funcionem bem tanto com teclado/mouse quanto no toque?

---

##  Arquitetura

Todo o jogo está contido em um único arquivo `.html` com HTML5 Canvas, CSS e JavaScript puro (sem dependências de build). Se quiser abrir uma *Issue* com sugestão de código ou bug, informe **se testou no PC ou no celular** e qual navegador usou.