# DESCRIÇÃO DO CÓDIGO

## Script do Jogador (raycast)

---

## Bibliotecas e Variáveis


```csharp
using Unity.VisualScripting;
using UnityEngine;
using UnityEngine.SceneManagement;

public class raycast : MonoBehaviour
{
    LineRenderer lr;
    public float velocidade = 5f;
    public float vida = 3f;
    public float tempoRestante = 65f;
    public GameObject telaGameOver;
    public GameObject telaVitoria;
```

### Descrição

Este bloco contém as bibliotecas necessárias para o funcionamento do script e as variáveis utilizadas durante a partida.

* A biblioteca `UnityEngine` fornece acesso aos recursos principais da Unity.
* A biblioteca `UnityEngine.SceneManagement` permite reiniciar a cena após uma vitória ou derrota.
* A variável `lr` armazena o componente `LineRenderer`, utilizado para desenhar visualmente o Raycast principal.
* A variável `velocidade` define a velocidade de movimentação do jogador.
* A variável `vida` controla a quantidade de vidas disponíveis.
* A variável `tempoRestante` controla o cronômetro da partida.
* Os objetos `telaGameOver` e `telaVitoria` armazenam as interfaces exibidas ao final do jogo.

---

## Método Start()


```csharp
void Start()
{
    lr = GetComponent<LineRenderer>();
}
```

### Descrição

O método `Start()` é executado automaticamente quando a cena é iniciada.

Sua função é localizar o componente `LineRenderer` presente no objeto do jogador e armazená-lo na variável `lr`.

Esse componente será utilizado posteriormente para desenhar visualmente o Raycast principal na cena.

---

## Controle de Tempo, Vida e Reinício


```csharp
if(tempoRestante < 0)
{
    tempoRestante = 0;
}

if(vida == 3f)
{
    Time.timeScale = 1f;
}

if (vida <= 0 || tempoRestante <= 0)
{
    if (Input.GetKeyDown(KeyCode.R))
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene(0);
    }
}

if (vida >= 4)
{
    vida = 3;
}
```

### Descrição

Este bloco é responsável por controlar o tempo da partida, limitar a quantidade máxima de vida e permitir o reinício do jogo.

* Impede que o cronômetro apresente valores negativos.
* Garante que o tempo volte ao normal quando a cena for reiniciada.
* Permite reiniciar a partida pressionando a tecla **R** após uma vitória ou derrota.
* Limita a vida máxima do jogador em três pontos.

---
