Os inimigos podem se comportar de diferentes maneiras, então alguns métodos e propriedades estão expostos para serem implementados.

## Métodos

* **[!]** `hit(player)`: É chamado toda vez que colide com o jogador
* `get_hit(attack)`: É possível que o inimigo reaja diferente quando toma um ataque. Este método é chamando quando isso acontece

## Propriedades

* `int SPEED`: velocidade de movimento (herdado de `BaseAttack.gd`)
* `int KNOCKBACK`: distância do knockback ao receber um dano ou ao atacar o player (herdado de `BaseAttack.gd`)
* `int ATTACK_COOLDOWN`: tempo de espera até o inimigo voltar a perseguir o player (herdado de `BaseAttack.gd`)
* `int HP`: pontos de vida do inimigo
* `int DAMAGE`: dano causado pelo inimigo ao player ao colidir

## Exemplo (Bat)

![](https://image.prntscr.com/image/lttkpw-CSNKk5vEMYCbMhw.png)

* `Bat` não tem nenhuma característica específica, portanto não implementa nada, seu código automaticamente ao colidir com o player retira `DAMAGE` do `HP` do player sem escrever nenhuma linha de código **[!]**