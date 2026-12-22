# System Design: meus estudos

Anotações do meu estudo de system design, do zero: 10 aulas, cada uma com um desenho e os conceitos principais, e uma prova final com o projeto de um site de venda de ingressos.

Os desenhos foram feitos no [Excalidraw](https://excalidraw.com), e as aulas foram conduzidas com a ajuda do Claude.

## Sumário

1. [Cliente e servidor](#aula-1-cliente-e-servidor)
2. [Onde os dados ficam guardados](#aula-2-onde-os-dados-ficam-guardados)
3. [Latência, throughput e gargalo](#aula-3-latência-throughput-e-gargalo)
4. [Máquina maior ou mais máquinas](#aula-4-máquina-maior-ou-mais-máquinas)
5. [Sessão e token](#aula-5-sessão-e-token)
6. [Cache-aside](#aula-6-cache-aside)
7. [Réplicas do banco](#aula-7-réplicas-do-banco)
8. [Filas](#aula-8-filas)
9. [Sharding](#aula-9-sharding)
10. [Consistência ou disponibilidade (CAP)](#aula-10-consistência-ou-disponibilidade-cap)
11. [Prova final](#prova-final)

## Visão geral

System design é decidir quais partes um sistema tem e como elas conversam, para que ele funcione bem com a quantidade de usuários que precisa atender. Cada peça resolve um problema e traz um custo.

![Arquitetura com CDN, load balancer, servidores, cache, banco, réplica e fila](visao-geral.png)

| Problema | Solução | Custo |
|---|---|---|
| Um servidor não dá conta | Mais servidores e load balancer | Os servidores precisam ser stateless |
| Usuários longe do servidor | CDN | É preciso invalidar arquivos antigos |
| Consultas repetidas no banco | Cache | O dado pode ficar desatualizado |
| Muita leitura no banco | Réplicas | A réplica pode estar atrasada |
| Tarefa lenta trava a resposta | Fila e worker | A tarefa pode rodar duas vezes |
| Muita escrita para um banco só | Sharding | Consultas entre shards ficam difíceis |

---

## Aula 1: cliente e servidor

![Cliente envia uma requisição, e o servidor devolve uma resposta](aula-01-cliente-servidor.png)

- **Cliente:** quem pede. É o app ou o navegador.
- **Servidor:** quem responde. É um programa que espera pedidos e aplica as regras do sistema.
- **Requisição e resposta:** o cliente pede, e o servidor processa e devolve.

**Regras importantes ficam no servidor**, porque o usuário controla o próprio aparelho. Em um pedido de pizza, o cliente envia o item e a quantidade, e o servidor calcula o preço.

**Ponto único de falha (SPOF):** uma peça que derruba o sistema inteiro se cair. Com um servidor só, ele é esse ponto. Se estiver desligado, o cliente nem recebe um código HTTP: recebe erro de conexão ou timeout.

---

## Aula 2: onde os dados ficam guardados

![O servidor usa a memória, e o banco grava em disco](aula-02-persistencia.png)

- **Memória (RAM):** rápida, mas some quando o programa reinicia.
- **Banco de dados:** mais lento, mas grava em disco. Isso é **persistência**.
- **Fonte da verdade:** se duas cópias de um dado divergem, vale a do banco.

O servidor só responde "pedido criado" **depois** que o banco confirma a gravação. Se respondesse antes e o banco falhasse, o cliente acharia que tem um pedido que não existe.

Se o banco cair e o servidor continuar no ar, o cliente ainda recebe uma resposta de erro, em geral 500 ou 503.

---

## Aula 3: latência, throughput e gargalo

![No dia normal ninguém espera; no pico, a fila cresce 200 por segundo](aula-03-latencia-throughput.png)

- **Latência:** quanto tempo uma requisição leva.
- **Throughput:** quantas requisições o sistema conclui por segundo.
- **Gargalo:** a parte que limita o sistema inteiro. Melhorar as outras não adianta.

Se chegam 300 requisições/s e o servidor aguenta 100/s, sobram 200 na fila a cada segundo. O servidor não desligou, mas a latência só cresce.

**Exemplo de gargalo:** o servidor aguenta 500/s, e o banco, 150 consultas/s. Com 1 consulta por requisição, o máximo é 150/s. Com 3 consultas, cai para 50/s.

---

## Aula 4: máquina maior ou mais máquinas

![Escala vertical com uma máquina maior e escala horizontal com load balancer](aula-04-escala.png)

| | Escala vertical | Escala horizontal |
|---|---|---|
| O que é | Uma máquina maior | Mais máquinas iguais |
| A favor | Simples, quase nunca muda o código | Cresce aos poucos e aguenta quedas |
| Contra | Tem limite e continua sendo SPOF | Mais peças para cuidar |

- **Load balancer:** distribui as requisições entre os servidores e para de enviar para os que caíram.
- **Stateless:** o servidor não guarda nada que precise durar entre requisições, porque a próxima pode cair em outro servidor.
- **N+1:** ter o número necessário de máquinas mais uma de reserva.

O load balancer também pode ser um ponto único de falha, então ele precisa de um reserva.

---

## Aula 5: sessão e token

![O servidor 1 cria o token, e o servidor 2 reconhece o usuário pelo Redis](aula-05-sessao.png)

1. O usuário envia email e senha.
2. O servidor confere, cria um token aleatório e salva no Redis: `abc = usuário 42`.
3. O token volta em um **cookie**, e o navegador guarda.
4. Nas próximas requisições, o navegador envia o cookie sozinho.
5. Qualquer servidor consulta o Redis e descobre quem é o usuário.

- O token precisa ser impossível de adivinhar e expirar, porque quem o tem se passa pelo usuário.
- Para sair, é preciso apagar a sessão no Redis, e não só o cookie.
- **Se perder o dado causa prejuízo, ele vai para o banco.** Uma sessão perdida se resolve com um novo login; um carrinho perdido pode custar a venda.

---

## Aula 6: cache-aside

![Cache hit responde sem o banco; cache miss busca no banco e salva no cache](aula-06-cache-aside.png)

- **Cache hit:** o dado está no cache, e o servidor responde sem usar o banco.
- **Cache miss:** o servidor busca no banco, salva uma cópia no cache e responde.

A cópia pode ficar velha. Há duas defesas, geralmente usadas juntas:

- **TTL:** a cópia expira sozinha depois de um tempo.
- **Invalidação:** quando o original muda, o servidor apaga a cópia.

> **Para mostrar, o cache serve. Para decidir algo com dinheiro, estoque ou permissão, use a fonte da verdade.**

Com 2.000 leituras/s e 95% de hits, só 100/s chegam ao banco. Mas, se o cache cair, as 2.000 vão para o banco de uma vez.

A **CDN** é um cache de arquivos, como fotos, que fica perto do usuário.

---

## Aula 7: réplicas do banco

![O primário recebe as escritas e copia para duas réplicas de leitura](aula-07-replicas.png)

- **Primário:** recebe todas as escritas.
- **Réplicas:** recebem uma cópia dos dados e atendem leituras.
- **Failover:** se o primário cair, uma réplica pode ser promovida.
- **Replication lag:** o atraso até a cópia chegar à réplica.

Réplicas aumentam a capacidade de **leitura**, não a de escrita.

**Ler a própria escrita:** se o usuário troca a foto e recarrega a página, pode ver a antiga, porque a réplica está atrasada. A solução é mandar as leituras **daquele usuário** para o primário por alguns segundos.

---

## Aula 8: filas

![Sem fila o cliente espera 5 segundos; com fila, 55 milissegundos](aula-08-filas.png)

O cliente espera só o essencial. O trabalho lento vira uma mensagem na fila, e um **worker** processa depois.

A pergunta que ajuda a decidir: *a resposta ao cliente depende do resultado disso?*

| O cliente espera | Vai para a fila |
|---|---|
| Verificar o estoque | Enviar email ou SMS |
| Cobrar o cartão | Gerar nota fiscal |
| Gravar o pedido | Gerar miniaturas de fotos |

**Idempotência:** se o worker cai antes de avisar que terminou, a mensagem é entregue de novo. Por isso, repetir a tarefa deve ter o mesmo efeito que fazê-la uma vez. Em cobranças, isso é feito com uma **chave de idempotência**, como `pedido-123`, enviada ao serviço de pagamento.

---

## Aula 9: sharding

![A regra id % 3 decide em qual shard o usuário 7 fica](aula-09-sharding.png)

Quando um primário não aguenta mais as escritas, os dados são divididos entre vários bancos.

- **Réplica** tem uma **cópia** dos dados. **Shard** tem um **pedaço**.
- **Shard key:** o campo que decide em qual shard o dado mora. Ela não precisa ser única.
- A chave deve seguir a **consulta mais comum** e também **dividir bem a carga**.

![Shard quente com a chave cidade e consulta que precisa perguntar a todos os shards](aula-09-revisao.png)

**Os custos**
- **Shard quente:** com a cidade como chave, São Paulo lota um shard enquanto os outros sobram.
- **Consultas entre shards:** com o usuário como chave, saber qual restaurante vendeu mais exige perguntar a todos e somar.
- **Mudar a quantidade de shards:** passar de `% 3` para `% 4` move cerca de 75% dos dados. O **consistent hashing** reduz isso.

Sharding costuma ser um dos últimos recursos, depois de otimizar consultas, usar uma máquina maior, cache e réplicas.

---

## Aula 10: consistência ou disponibilidade (CAP)

![A rede entre dois bancos caiu, e o segundo precisa recusar ou responder um dado velho](aula-10-cap.png)

Quando a rede entre as cópias de um banco falha, é preciso escolher:

- **CP (consistência):** recusar a operação, em vez de arriscar um dado errado.
- **AP (disponibilidade):** responder, mesmo que o dado possa estar velho.

| Situação | Escolha | Motivo |
|---|---|---|
| Curtidas de um post | AP | Um número velho não causa problema |
| Último assento de um voo | CP | Vender duas vezes é pior que mostrar um erro |
| Feed de notícias | AP | É melhor um feed antigo que nenhum |

- A escolha só é obrigatória **durante a falha** e é feita **por operação**, não para o sistema inteiro.
- **Consistência eventual:** quando a rede volta, as cópias se sincronizam e ficam iguais de novo.

---

# Prova final

## Parte 1: questões curtas

As respostas são minhas, com o texto revisado. Onde faltou algo, há um complemento separado.

**1. Um usuário muda o próprio nome, recarrega a página e vê o nome antigo. Segundos depois, aparece o novo. O que aconteceu, e como evitar?**

> Foi um replication lag: a leitura veio de uma réplica que ainda não tinha o valor atualizado. Também pode ter vindo do cache, se ele não foi invalidado depois da escrita. Para resolver, depois da escrita, a leitura deve vir do banco primário.

*Complemento: basta fazer isso com as leituras daquele usuário, por alguns segundos.*

**2. O servidor aguenta 800/s e o banco, 300/s. Cada requisição faz 2 consultas ao banco. Qual é o throughput máximo, e quem é o gargalo?**

> O throughput máximo é de 150 requisições/s, e o gargalo é o banco.

**3. Uma loja mostra "3 unidades em estoque" a partir do cache. Isso é aceitável na página do produto? E na hora de fechar a compra?**

> Na página do produto é aceitável. Na hora de fechar a compra, não.

*Complemento: na compra, quem decide é o banco primário.*

**4. Um worker envia um email e cai antes de avisar a fila. O que acontece depois, e que propriedade a tarefa precisa ter?**

> O próximo worker pode executar a mesma tarefa de novo, e o email ser enviado duas vezes.

*Complemento: a propriedade é a idempotência. Por exemplo, verificar se o email daquele pedido já foi marcado como enviado.*

**5. Uma rede social usa o país como shard key. Qual é o risco, e que chave você usaria se a consulta mais comum fosse "ver os posts do usuário X"?**

> Os países que mais usam a rede social teriam um pico enorme nos shards deles. Para essa consulta, eu usaria o ID do usuário como shard key.

## Parte 2: projeto de um site de venda de ingressos

![Enunciado do projeto](provinha-enunciado.png)

**O que o sistema faz**
- Mostra a página do show, com fotos e mapa de assentos.
- O usuário faz login, escolhe um assento e paga.
- Depois da compra, recebe o ingresso em PDF por email.

**Números do pico**
- 20.000 leituras/s e 500 compras/s.
- Cada servidor aguenta 1.000 requisições/s.
- O banco primário aguenta 2.000 operações/s.

**Regras**
- Nunca vender o mesmo assento duas vezes.
- Nunca cobrar duas vezes.
- Continuar no ar se um servidor cair.

### Minha solução

Construí o desenho em etapas, com orientação por perguntas. As versões estão na pasta [`dados`](dados).

![Meu projeto: arquitetura completa e, abaixo, o fluxo do pagamento](provinha-meu-projeto.png)

#### Quantos servidores

- Chegam 20.000 leituras + 500 compras = **20.500 requisições/s**.
- Com 1.000/s por servidor, são necessários 21.
- Com mais um de reserva, **22 servidores**. Se um cair, os outros 21 ainda aguentam o pico.

#### Login

1. As credenciais passam pelo load balancer e chegam a um servidor.
2. O servidor confere a senha no banco, cria a sessão e salva no cache compartilhado.
3. O cookie volta pelo load balancer, e o navegador guarda.

Assim, os servidores são stateless, e qualquer um deles reconhece o usuário.

#### Leitura

- As fotos e os arquivos estáticos vêm da **CDN**, sem passar pelos servidores.
- O restante é procurado primeiro no **Redis**. No cache miss, o servidor busca em uma **réplica** e salva no cache, com TTL.

#### Compra

1. O usuário escolhe o assento, e o servidor grava a reserva no **primário**, com um prazo.
2. O usuário paga. O servidor chama o serviço de pagamento, envia o ID do pedido e **espera** a resposta.
3. **Pago:** o servidor grava `status = "pago"`, e o assento não é mais vendido.
4. **Recusado:** se ainda houver tempo, o usuário tenta outro meio de pagamento. Se não, o assento volta a ficar disponível.
5. Depois da compra, uma mensagem no **Kafka** faz um worker gerar o PDF e, em seguida, enviar o email.

### Perguntas do projeto

**a) O que vai para o cache e o que nunca pode ser decidido por ele?**

> Vai para o cache uma cópia do que está no banco, disponível por um certo período. Se o registro mudar no banco, a cópia precisa ser invalidada. O cache nunca pode decidir operações de escrita.

Neste projeto, o mapa de assentos pode vir do cache. Se estiver velho, o usuário até clica em um assento já vendido, mas o banco primário recusa.

**b) O que o cliente espera e o que vai para a fila?**

> O cliente espera o que depende da participação dele, como o pagamento, até receber o status. O que não depende dele, como o envio do email, vai para a fila.

Neste projeto, o cliente espera a reserva e o pagamento. O PDF e o email vão para a fila, nessa ordem.

**c) Dois usuários clicam no mesmo assento ao mesmo tempo. O que acontece?**

> Sem controle, eu posso vender o mesmo assento para duas pessoas. A solução é um lock por tempo determinado, gravado no banco primário para ter consistência. Quem chega primeiro reserva, e o outro vê que o assento não está disponível. Se a pessoa não pagar no prazo, o assento é liberado.

Verificar e reservar acontecem em uma única escrita, então só um dos dois consegue:

```sql
UPDATE assentos
SET status = 'reservado', usuario = 'Ana', reservado_ate = now() + interval '10 minutes'
WHERE id = 'A10'
  AND (status = 'livre'
       OR (status = 'reservado' AND reservado_ate < now()));
```

Se o banco responder "1 linha alterada", a reserva deu certo. Se responder "0 linhas", outra pessoa chegou antes.

**d) Precisa de sharding?**

> Não. Cada compra faz 2 escritas no primário: uma na reserva e outra depois do pagamento. São 2 x 500 = 1.000 escritas/s, metade do limite de 2.000/s no horário de pico.

As leituras não entram nessa conta, porque vão para o cache e as réplicas.

### Como a solução atende às regras

| Regra | Como é atendida |
|---|---|
| Nunca vender o mesmo assento duas vezes | Reserva em uma única escrita no primário, com prazo e status `pago` |
| Nunca cobrar duas vezes | O ID do pedido vai junto com a cobrança, e o serviço de pagamento reconhece a repetição |
| Continuar no ar se um servidor cair | 21 servidores + 1 de reserva, todos stateless |

### O que eu melhoraria

- Colocar um reserva para o **load balancer** e para os **caches**, que ainda são pontos únicos de falha no desenho.
- Ter mais réplicas ou uma cópia do Redis, porque 2 réplicas não aguentariam 20.000 leituras/s se o cache caísse.
- Separar o PDF e o email em dois workers, para uma falha no email não gerar o PDF de novo.

---

## Arquivos

- `aula-*.png` e `visao-geral.png`: os desenhos das aulas.
- `provinha-enunciado.png` e `provinha-meu-projeto.png`: a prova e a minha solução.
- `dados/`: os elementos de cada desenho em JSON, incluindo as versões do projeto da prova.
