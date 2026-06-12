# CONTROLES

- **A**: movimenta o jogador para a esquerda.
- **D**: movimenta o jogador para a direita.
- **Botão esquerdo do mouse**: ativa o Raycast do mouse.
- **Barra de espaço**: ativa o Raycast central.
- **R**: reinicia o jogo em caso de vitória ou derrota.

---

# HUD

- No canto superior esquerdo estará a barra de vida do jogador. Caso a vida chegue a **0**, o jogador perde a partida.
- No canto superior direito estará o cronômetro. O objetivo é sobreviver até o tempo chegar a **0**. Quando isso acontecer, o jogador vence a partida.

---

# RAYCASTS

O jogo possui três tipos de Raycast:

## Raycast Tipo 1

- Sai diretamente do jogador.
- Ao atingir um inimigo do Tipo 1, ele é destruído.

## Raycast Tipo 2

- É disparado na direção do clique do mouse.
- Ao detectar um inimigo, ele o destrói.

## Raycast Tipo 3

- É um raio centralizado na tela.
- É ativado ao pressionar a barra de espaço.
- Tem a função de destruir os inimigos do Tipo 3.

---

# INIMIGOS

## Inimigo Tipo 1

- Aparece com maior frequência.
- Pode ser destruído pelo Raycast disparado pelo jogador.
- Caso não seja destruído, causa **1 ponto de dano** ao jogador.

## Inimigo Tipo 2

- Aparece com menor frequência.
- Possui a função de conceder uma possível vida extra ao ser destruído.
- Deve ser destruído utilizando o Raycast do mouse.
- Caso não seja destruído, causa **1 ponto de dano** ao jogador.

## Inimigo Tipo 3

- Aparece no centro da tela em intervalos maiores.
- Deve ser destruído utilizando o Raycast central.
- Ao ser destruído, reduz **5 segundos** do cronômetro.
- Caso não seja destruído, causa **2 pontos de dano** ao jogador.

---

# CONDIÇÕES DE VITÓRIA E DERROTA

## Vitória

O jogador vence quando o cronômetro chega a **0 segundos**.

## Derrota

O jogador perde quando sua vida chega a **0**.

## Reinício

Após a vitória ou derrota, pressione **R** para reiniciar o jogo.

## Sumário
* Repositório de apoio : https://github.com/alinefbrito/Raycast_Unity

## Repositório

https://github.com/EnzoMB41/raycast

# Criadores

**-Enzo Miranda Bezerra**

**-Gustavo Teixeira Marques**



