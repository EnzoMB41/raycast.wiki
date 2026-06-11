# Script da Interface (Hud.cs)

## Atualização da HUD

### Trecho do Código

```csharp
using UnityEngine;
using TMPro;
using UnityEngine.SceneManagement;

public class Hud : MonoBehaviour
{
    public raycast player;
    public TextMeshProUGUI textoVida;
    public TextMeshProUGUI Tempo;

    void Start()
    {

    }

    void Update()
    {
        textoVida.text = "Vida: " + player.vida;
        Tempo.text = "Tempo: " + player.tempoRestante;
    }
}
```

### Descrição

Este script é responsável por atualizar as informações exibidas na interface do jogador (HUD).

As variáveis `textoVida` e `Tempo` armazenam referências aos componentes de texto criados com o TextMeshPro, permitindo alterar seu conteúdo durante a execução do jogo.

A variável `player` mantém uma referência ao script principal do jogador, possibilitando o acesso aos valores de vida e tempo restantes da partida.

No método `Update()`, executado a cada quadro, os textos da interface são atualizados constantemente para refletir os valores atuais do jogador.

Dessa forma, a HUD exibe em tempo real a quantidade de vida disponível e o tempo restante para alcançar a condição de vitória.

### Função no Projeto

Este script tem como objetivo fornecer informações importantes ao jogador durante a partida, permitindo acompanhar seu estado atual e o progresso do cronômetro sem a necessidade de acessar outros elementos da interface.
