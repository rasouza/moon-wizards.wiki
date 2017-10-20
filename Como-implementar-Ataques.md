Pode ser que os ataques tenham particularidades diferentes do normal, sendo assim alguns métodos e propriedades estão expostos para implementação

## Métodos

* `attack()`: É chamada uma vez quando o player inicia o ataque, geralmente iniciando animações e alterando estados
* `stop()`: É chamada uma vez quando o player termina o ataque, escondendo animações e alterando estados
* `attack_loop(delta)`: É chamado a cada frame enquanto o ataque está sendo executado
* **[!]** `hit(enemy)`: É chamado toda vez que o ataque acerta um inimigo (aqui retira-se HP do inimigo, por exemplo)

## Propriedades

* `Vector2 attack_dir`: vetor unitário que sai do player em direção ao clique do mouse indicando a direção do ataque (herdado de `BaseAttack.gd`)
* `int RANGE`: distância em que o ataque é iniciado (herdado de `BaseAttack.gd`)
* `int DAMAGE`: quantidade de dano do ataque
* **[!]** `Array player`: `player[0]` retorna a instância do jogador onde pode ser alterado seus atributos (herdado de `BaseAttack.gd`)

## Exemplo

Seguindo o exemplo do `AttackBurn`:

![AttackBurn](https://image.prntscr.com/image/9mrhMWKgRyOq3eFjTYn2Zw.png)

### Explicação

* Todo ataque deve herdar `BaseAttack.gd`
* O Burn tem uma característica específica sobre a animação inicial: existe uma animação incial e uma outra que deve ser mantida enquanto o jogador pressiona o botão do mouse, então implementou `attack()` para modificar essa característica

![](https://image.prntscr.com/image/LafsAZpLS3OsEbpd_N8DLA.png)

> O `_on_Animation_finished()` é apenas uma função auxiliar do `attack()`

* Enquanto o botão do mouse é pressionado, seu ataque deve seguir esta direção, portanto implementou `attack_loop(delta)` para que siga o mouse enquanto o ataque está ativo

![](https://image.prntscr.com/image/L23SabrzQDauQeuu2yH4Bw.png)

* Se `hit(enemy)` não for implementado, por padrão do `BaseAttack.gd` é dado um dano `DAMAGE` no inimigo

![](https://image.prntscr.com/image/SyDolzfsQyi3PR7Nq-WTIw.png)

## Observações

* Caso seja necessário, a instância do player pode ser obtida através de `player[0]` (Por ser o Player 1, caso haja um Player 2, sua instância pode ser obtida através de `player[1]` e assim por diante)
* Se o ataque não tiver nenhuma característica específica, basta herda `extends "BaseAttack.gd"` e tudo deve funcionar de acordo
