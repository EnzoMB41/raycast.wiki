# descrição do Código

---

## Variáveis e Inicialização


```csharp
public GameObject inimigoPrefab;
public GameObject inimigoVidaPrefab;
public GameObject inimigoTempoPrefab;

public float tempoSpawn = 4f;
public float tempoSpawnVida = 4f;
public float tempoSpawnTempo;

public raycast player;

void Start()
{
    tempoSpawnTempo = Random.Range(15f, 20f);

    StartCoroutine(SpawnarInimigosNormais());

    StartCoroutine(SpawnarInimigosTempo());

    StartCoroutine(SpawnarInimigosVida());

    StartCoroutine(AumentarDificultadade());
}
```

### Descrição

Este bloco contém as variáveis utilizadas para controlar o surgimento dos inimigos durante a partida.

Os objetos `inimigoPrefab`, `inimigoVidaPrefab` e `inimigoTempoPrefab` armazenam os prefabs dos três tipos de inimigos presentes no jogo.

As variáveis `tempoSpawn`, `tempoSpawnVida` e `tempoSpawnTempo` controlam o intervalo de surgimento de cada categoria de inimigo.

No método `Start()`, são iniciadas todas as Coroutines responsáveis pelo surgimento dos inimigos e pelo aumento gradual da dificuldade da partida.

O inimigo do Tipo 3 possui um tempo de surgimento aleatório entre 15 e 20 segundos, tornando sua aparição menos previsível para o jogador.

---

## Spawn dos Inimigos Normais


```csharp
IEnumerator SpawnarInimigosNormais()
{
    while (true)
    {
        float x = Random.Range(-4.5f, 4.5f);
        float y = Random.Range(1f, 3f);

        Vector3 posicao = new Vector3(x, y, 0);

        GameObject novoInimigo = Instantiate(inimigoPrefab, posicao, Quaternion.identity);

        inimigo dados = novoInimigo.GetComponent<inimigo>();

        StartCoroutine(TempoDeVida(novoInimigo, dados.dano));

        yield return new WaitForSeconds(tempoSpawn);
    }
}
```

### Descrição

Esta Coroutine é responsável por criar os inimigos comuns durante a partida.

As coordenadas de surgimento são geradas aleatoriamente dentro dos limites da área jogável.

Após definir a posição, o método `Instantiate()` cria uma nova instância do inimigo.

Em seguida, o script obtém os dados do inimigo através do componente `inimigo` e inicia a Coroutine responsável por controlar seu tempo de permanência na tela.

O processo permanece ativo continuamente através do laço `while(true)`.

---

## Spawn dos Inimigos Especiais


```csharp
IEnumerator SpawnarInimigosTempo()
{
    while (true)
    {
        float x = 0f;
        float y = 3f;

        Vector3 posicao = new Vector3(x, y, 0);

        GameObject novoInimigoTempo = Instantiate(inimigoTempoPrefab, posicao, Quaternion.identity);

        inimigo dados = novoInimigoTempo.GetComponent<inimigo>();

        StartCoroutine(TempoDeVida3(novoInimigoTempo, dados.dano));

        Debug.Log("tempo de surgimento do inimigo tempo = " + tempoSpawnTempo);

        yield return new WaitForSeconds(tempoSpawnTempo);
    }
}

IEnumerator SpawnarInimigosVida()
{
    while (true)
    {
        float x = Random.Range(-4.5f, 4.5f);
        float y = Random.Range(1f, 3f);

        Vector3 posicao = new Vector3(x, y, 0);

        GameObject novoInimigoVida = Instantiate(inimigoVidaPrefab, posicao, Quaternion.identity);

        inimigo dados = novoInimigoVida.GetComponent<inimigo>();

        StartCoroutine(TempoDeVida2(novoInimigoVida, dados.dano));

        yield return new WaitForSeconds(tempoSpawnVida);
    }
}
```

### Descrição

Este bloco é responsável pela criação dos inimigos especiais do jogo.

O método `SpawnarInimigosVida()` cria os inimigos do Tipo 2, que possuem a possibilidade de conceder vida ao jogador quando destruídos.

Já o método `SpawnarInimigosTempo()` cria os inimigos do Tipo 3, responsáveis por interagir com o sistema de tempo da partida.

Após serem criados, ambos os inimigos recebem uma Coroutine responsável por controlar seu tempo de permanência na cena.

Esses inimigos possuem funções especiais dentro da jogabilidade, incentivando o jogador a definir prioridades durante a partida.

---

## Sistema de Tempo de Vida dos Inimigos


```csharp
IEnumerator TempoDeVida(GameObject inimigo, float dano)
{
    yield return new WaitForSeconds(4f);

    if (inimigo != null)
    {
        player.vida -= dano;

        Destroy(inimigo);

        Debug.Log("tomou dano do tipo 1");
    }
}

IEnumerator TempoDeVida2(GameObject inimigo2, float dano)
{
    yield return new WaitForSeconds(3f);

    if (inimigo2 != null)
    {
        player.vida -= dano;

        Destroy(inimigo2);

        Debug.Log("tomou dano do tipo 2");
    }
}

IEnumerator TempoDeVida3(GameObject inimigo3, float dano)
{
    yield return new WaitForSeconds(2f);

    if (inimigo3 != null)
    {
        player.vida -= dano;

        Destroy(inimigo3);

        Debug.Log("tomou dano do tipo 3");
    }
}
```

### Descrição

Este conjunto de Coroutines controla o tempo de permanência dos inimigos na tela.

Caso o jogador não destrua um inimigo dentro do tempo determinado, ele causa dano ao jogador e é removido da cena.

Cada tipo de inimigo possui um tempo de permanência diferente:

* Inimigo Tipo 1: 4 segundos.
* Inimigo Tipo 2: 3 segundos.
* Inimigo Tipo 3: 2 segundos.

Essa diferença aumenta o desafio do jogo e exige reações mais rápidas contra os inimigos especiais.

---

## Sistema de Dificuldade Progressiva


```csharp
IEnumerator AumentarDificultadade()
{
    yield return new WaitForSeconds(9f);

    while (true)
    {
        if (tempoSpawn >= 0.5f)
        {
            tempoSpawn -= 0.2f;

            Debug.Log("deminui o tempo");
        }

        if (tempoSpawnVida >= 0.5f)
        {
            tempoSpawnVida -= 0.2f;

            Debug.Log("deminui o tempo do tipo vida");
        }

        yield return new WaitForSeconds(4f);
    }
}
```

### Descrição

Este bloco implementa o sistema de dificuldade progressiva da partida.

Após alguns segundos de jogo, os intervalos de surgimento dos inimigos passam a ser reduzidos gradualmente.

Isso faz com que novos inimigos apareçam com maior frequência, aumentando o desafio ao longo da partida.

Foi definido um limite mínimo de 0,5 segundos para impedir que a quantidade de inimigos se torne excessiva e prejudique a jogabilidade ou o desempenho do jogo.

Esse sistema garante que o desafio aumente continuamente, incentivando o jogador a permanecer atento durante toda a partida.

## Script de Dados do Inimigo (inimigo.cs)

```
 public float dano = 1f; //dano do inimigo
```

### Descrição

Este script é utilizado pelos sistemas de spawn para armazenar informações básicas dos inimigos, como o valor de dano causado ao jogador.


