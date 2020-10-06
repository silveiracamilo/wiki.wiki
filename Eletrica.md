# Calculando consumo em KWh

1. Descubra a potência do eletrodoméstico. A maioria dos eletrodomésticos de alta potência possui um rótulo ou etiqueta com informações energéticas em sua parte traseira ou inferior. Observe esses locais para descobrir essa potência, que estará acompanhada por um "W". Geralmente, esse valor corresponde à potência máxima na qual ele opera, podendo estar muito acima da média real.[1] Os Passos abaixo ajudarão você a determinar uma estimativa aproximada de kWh a partir desse número, mas esteja ciente de que o valor real costuma ser menor.
Alguns dispositivos exibem uma amplitude de watts, como "200 a 300 W". Pode ser mais preciso escolher a média dessa amplitude, ou 250 W nesse exemplo.
2. Multiplique a potência pela quantidade de horas de uso diário. Os watts são uma medida de potência ou, ainda, da energia usada ao longo do tempo. Multiplicar esse valor por uma unidade de tempo dará a você uma resposta em termos energéticos que será bastante útil ao calcular a conta elétrica.
Exemplo: um grande ventilador de janela com potência de 250 W permanece ligado durante uma média de 5 horas por dia. O valor de quilowatts-hora será igual a (250 watts) × (5 horas / dia) = 1.250 quilowatts-hora por dia.
No caso de aquecedores ou aparelhos de ar-condicionado, faça cálculos separados para cada estação.
Geladeiras apenas usam eletricidade em aproximadamente ⅓ do tempo, ou 8 horas por dia se estiverem sempre ligadas na tomada.[2]
3. Divida o resultado por 1.000. Um quilowatt equivale a 1.000 watts, de modo que este Passo converte a resposta de watts-hora para quilowatts-hora.
Exemplo: Você calculou que o ventilador usa 1.250 watts-hora de energia diariamente. (1.250 watts-hora / dia) ÷ (1.000 watts / 1 quilowatt) = 1,25 quilowatts-hora por dia.
4. Multiplique a resposta pela quantidade de dias mensurados. Agora você conhece a quantidade de quilowatts-hora (kWh) consumidos pelo dispositivo diariamente. Para calcular essa quantidade de kWh por mês ou por ano, basta multiplicar o valor pelo número de dias existentes no período desejado.
Exemplo: ao longo de um mês de 30 dias, o ventilador usaria (1,25 kWh / dia) × (30 dias / mês) = 37,5 kWh por mês.
Exemplo: se o ventilador permanece ligado todos os dias ao longo de um ano, ele terá consumido (1,25 kWh / dia) × (365 dias / ano) = 456,25 kWh por ano.
5. Multiplique o custo da eletricidade por kWh. A conta de eletricidade lista o custo por quilowatt-hora. Multiplique esse valor pela quantidade de kWh para descobrir quanto, em média, você terá que pagar.
Exemplo: se a energia custa 17 centavos/kWh, manter o ventilador ligado custará (0,17 reais / kWh) × (456,26 / ano) = R$ 77,56 por ano (arredondado para o centavo mais próximo).
Lembre-se de que as estimativas baseadas na potência listada representam um valor máximo. Na realidade, você terá que pagar menos do que isso.
Se você estiver examinando uma área diferente daquela em que vive, pesquise na internet qual é o custo da eletricidade no local desejado.

### Calculo para descobrir consumo mensal de mac mini, ligado 24h/dia por 30 dias

<pre>

let potenciaW = 85;
let horasDia = 24;
let dias = 30;
let valorHora = 0.80;
let kwh = (potenciaW * (horasDia*dias))/1000;
let resultado = (kwh * valorHora);

console.log('kwh mês: ', kwh,'KWh');
console.log('resultado: R$',resultado);

</pre>

### Calculo para descobrir consumo mensal de chuveiro, ligado 30min/dia por 30 dias

<pre>

let potenciaW = 6000;
let horasDia = .5;
let dias = 30;
let valorHora = 0.80;
let kwh = (potenciaW * (horasDia*dias))/1000;
let resultado = (kwh * valorHora);

console.log('kwh mês: ', kwh,'KWh');
console.log('resultado: R$',resultado);

</pre>

ref: https://pt.wikihow.com/Calcular-Quilowatts-Hora