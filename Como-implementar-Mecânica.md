Com o passar do desenvolvimento do jogo, vamos perceber que alguns detalhes precisam ser corrigidos. Por exemplo: o tempo de espera do inimigo `Bat` está muito alto e deixa muito fácil para o jogador matá-lo enquanto ele está parado. Nesse caso, é preciso diminuir esse tempo. **Pergunta:** mas, Rodrigo, como que vou entrar no código e ficar lendo onde que eu tenho que mudar esse maldito tempo? Vou quebrar o jogo inteiro! [Oh my gosh!]

Calma lá, jovem padawan! Pra isso existem as *PROPRIEDADES* que estão no comecinho de cada código.. Vamos tentar deixar essas características do jogo fáceis de manipular

![](https://image.prntscr.com/image/EfYboYEwSwW5sfZovKSUlA.png)

Note que no início dos scripts de cada elemento do jogo existe uma seção *PROPRIEDADES*. Essas variáveis podem ser alteradas intuitivamente e sua mudança é afetada na mecânica do jogo diretamente.

> **Nota:** Toda vez que você notar um fator importante na mecânica do jogo, tente deixar essa característica como uma *PROPRIEDADE*. Assim o meio do seu código fica intacto enquanto podemos alterar a mecânica de uma jeito rápido e fácil ;)