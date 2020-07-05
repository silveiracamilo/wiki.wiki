# Resistores

Resistores são componentes que têm por finalidade oferecer uma oposição à passagem de corrente elétrica, através de seu material. A essa oposição a passagem de corrente elétrica denominamos de resistência elétrica ou impedância, que possui como unidade de medida o ohm.

A resistência causa uma queda de tensão em determinada parte do circuito elétrico, porém jamais causam quedas de corrente elétrica, apesar de limitar a corrente. Isso significa que a corrente elétrica que entra em um terminal do resistor será exatamente a mesma que sai pelo outro terminal, porém há uma queda de tensão, ou seja, uma diferença de potencial entre os terminais do resistor. Utilizando-se disso, é possível usar os resistores para controlar a corrente elétrica sobre os componentes desejados.

## Código de cores resistores 3 faixas
Para resistores de 3 faixas é utilizada a tabela abaixo seguindo as orientações citadas.

* 1ª Faixa: mostra o primeiro algarismo do valor da resistência.
* 2ª Faixa: mostra o segundo algarismo da resistência.
* 3ª Faixa: mostra quantos zeros devem ser adicionados a resistência.
* 4ª Faixa: tolerância
Obs: Para os resistores de 3 faixas a tolerância pode ser considerada em ± 20%, sendo definido sem cor.

![](https://www.mundodaeletrica.com.br/i/766/3-faixas-600.webp)

## Lei de ohms

### 1ª lei de Ohm:

![](https://s2.static.brasilescola.uol.com.br/img/2019/06/lei-de-ohm.jpg)


### 2ª lei de Ohm:

![](https://s2.static.brasilescola.uol.com.br/img/2019/06/segunda-lei-de-ohm.jpg)

#### Para calcular o resistor adequado para o led você vai precisar:

* Da tensão da fonte de alimentação, ou seja, quantos volts você vai usar para alimentar seu led,
* Da tensão suportada pelo seu led em volts,
* E da corrente suportada pelo seu led em ampares
* Ao iniciar algum cálculo é preciso saber todos os parâmetros do led que serão necessários, porque assim você vai saber a tensão e corrente limitada.

A fórmula para calcular um resistor adequado para led é:

![](https://www.mundodaeletrica.com.br/i/5379/1-600.webp)
* R = (TensaoEntrada-TensaoLed)/CorrenteLed
* R = (9-4.5)/0.02 = 225 ohms (20mA do led para amper dividir por 1000, A = mA/1000)  

* R é a resistência em ohms do resistor adequado para o LED, isso é o que você tem que descobrir.
* V é a fonte de tensão que você vai usar no LED.
* V led é a tensão em volts do LED.
* I é a corrente do LED em amperes