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

## Sistema de Vitória


```csharp
tempoRestante -= Time.deltaTime;

if (tempoRestante <= 0)
{
    telaVitoria.SetActive(true);

    Time.timeScale = 0f;

    Debug.Log("ganhou");
}
```

### Descrição

Este bloco é responsável pelo cronômetro principal da partida e pela condição de vitória do jogador.

A variável `tempoRestante` é reduzida continuamente utilizando `Time.deltaTime`, garantindo que a contagem regressiva ocorra corretamente independentemente da quantidade de quadros por segundo (FPS).

Quando o tempo chega a zero, a tela de vitória é exibida através do objeto `telaVitoria`. Em seguida, o valor de `Time.timeScale` é alterado para zero, pausando completamente o jogo.

Por fim, uma mensagem é enviada para o Console da Unity para auxiliar durante os testes e verificações do sistema.

---

## Raycast do Mouse



```csharp
if (Input.GetMouseButtonDown(0))
{
    Ray rayMouse = Camera.main.ScreenPointToRay(Input.mousePosition);

    RaycastHit hitDataMouse;

    if (Physics.Raycast(rayMouse, out hitDataMouse, 200f))
    {
        if (hitDataMouse.collider.CompareTag("inimigoTipo2"))
        {
            Debug.Log("Acertou um inimigo tipo vida");

            Destroy(hitDataMouse.collider.gameObject);

            float chanceCura = Random.Range(1, 5);

            Debug.Log("rodou " + chanceCura);

            if (chanceCura >= 4)
            {
                vida += 1;
                Debug.Log("curou");
            }
        }
    }
}
```

### Descrição

Este bloco implementa o Raycast acionado pelo clique do mouse.

Ao pressionar o botão esquerdo, um raio é criado a partir da posição atual do cursor utilizando a câmera principal da cena.

O sistema verifica se o objeto atingido possui a tag `inimigoTipo2`. Caso essa condição seja verdadeira, o inimigo é destruído e um sorteio aleatório é realizado.

Existe uma chance do jogador receber uma vida adicional ao eliminar esse tipo de inimigo, tornando-o um elemento importante para a sobrevivência durante a partida.

### Sistema de Cura

O método `Random.Range()` gera um número aleatório entre 1 e 4.

Caso o valor obtido seja igual ou superior a 4, o jogador recebe um ponto adicional de vida.

Essa mecânica foi criada para impedir que a recuperação de vida aconteça sempre, adicionando um fator de sorte ao jogo.

---

## Raycast Central


```csharp
if (Input.GetKeyDown(KeyCode.Space))
{
    Ray rayCentro = Camera.main.ViewportPointToRay(new Vector3(0.5f, 0.5f, 0));

    Debug.DrawRay(rayCentro.origin, rayCentro.direction * 200f, Color.green, 2f);

    RaycastHit HitDataCentro;

    if (Physics.Raycast(rayCentro, out HitDataCentro, 200f))
    {
        if (HitDataCentro.collider.CompareTag("inimigoTipo3"))
        {
            Debug.Log("Acertou um inimigo tipo tempo");

            Destroy(HitDataCentro.collider.gameObject);

            tempoRestante -= 5f;
        }
    }
}
```

### Descrição

Este bloco implementa o Raycast especial ativado pela tecla Espaço.

Ao pressionar a tecla, um raio é criado exatamente no centro da tela utilizando o método `ViewportPointToRay()`. Dessa forma, o jogador não precisa posicionar o cursor para utilizar essa habilidade.

O sistema verifica se o objeto atingido possui a tag `inimigoTipo3`. Caso a condição seja verdadeira, o inimigo é destruído imediatamente.

Como recompensa, o cronômetro da partida recebe uma redução de cinco segundos, ajudando o jogador a alcançar a condição de vitória mais rapidamente.

O método `Debug.DrawRay()` também é utilizado para visualizar o raio durante os testes realizados no desenvolvimento do projeto.

## Raycast Principal do Jogador


```csharp
Ray ray = new Ray(transform.position, transform.up);

Debug.DrawRay(transform.position, Vector3.up * 10000f, Color.red, 4f);

lr.SetPosition(0, transform.position);
lr.SetPosition(1, transform.position + transform.up * 100f);

RaycastHit hitData;

if (Physics.Raycast(transform.position, transform.up, out hitData, 200f))
{
    if (hitData.collider.CompareTag("Inimigo"))
    {
        Debug.Log("Acertou um inimigo tipo normal");

        Destroy(hitData.collider.gameObject);
    }
}
```

### Descrição

Este bloco implementa o Raycast principal do jogador, responsável por eliminar os inimigos comuns presentes na partida.

O raio é criado a partir da posição atual do jogador utilizando a direção definida por `transform.up`, fazendo com que o disparo acompanhe a orientação do objeto.

O método `Debug.DrawRay()` é utilizado durante o desenvolvimento para visualizar o trajeto do raio dentro da cena da Unity.

Além disso, o componente `LineRenderer` é utilizado para representar visualmente o disparo, permitindo que o jogador veja o raio sendo projetado na tela.

Quando o Raycast detecta um objeto com a tag `Inimigo`, esse objeto é destruído imediatamente através do método `Destroy()`.

Esse sistema representa o principal meio de defesa do jogador contra os inimigos mais frequentes do jogo.

---

## Movimentação do Jogador


```csharp
if (transform.position.x >= -4.5f)
{
    if (Input.GetKey(KeyCode.A))
    {
        transform.Translate(Vector3.left * velocidade * Time.deltaTime);
    }
}

if (transform.position.x <= 4.5f)
{
    if (Input.GetKey(KeyCode.D))
    {
        transform.Translate(Vector3.right * velocidade * Time.deltaTime);
    }
}
```

### Descrição

Este bloco é responsável pela movimentação horizontal do jogador.

Ao pressionar a tecla **A**, o personagem se move para a esquerda. Ao pressionar a tecla **D**, o personagem se move para a direita.

O valor armazenado na variável `velocidade` controla a rapidez desse movimento.

O uso de `Time.deltaTime` garante que a movimentação aconteça de maneira consistente em diferentes taxas de quadros por segundo.

Também foram definidos limites de movimentação utilizando a posição no eixo X. Dessa forma, o jogador não consegue sair da área jogável da cena.

---

## Sistema de Derrota



```csharp
if (vida <= 0)
{
    telaGameOver.SetActive(true);

    Time.timeScale = 0f;

    Debug.Log("morreu");
}
```

### Descrição

Este bloco controla a condição de derrota da partida.

O sistema verifica constantemente o valor da variável `vida`. Quando esse valor chega a zero, o jogador perde a partida.

Nesse momento, a interface de Game Over é ativada através do objeto `telaGameOver`, exibindo a tela de derrota ao jogador.

Em seguida, o valor de `Time.timeScale` é definido como zero, interrompendo todas as movimentações e eventos do jogo.

Por fim, uma mensagem é enviada ao Console da Unity para auxiliar nos testes realizados durante o desenvolvimento.




