Durante o programa Centelha, foram feitas diversas análises e validações no projeto.

Algumas delas não se mostraram práticas, como a inclusão de um leitor de cartão MicroSD, pois afetaria o tamanho da placa, uma das características mais interessantes do projeto, pois o Adelino é um "Arduino compacto": ao mesmo tempo que preserva o layout do Arduino, é muito menor que uma placa Arduino comum.

Outras, como a longevidade do ESP8266 no mercado, foram ratificadas. Uma delas em especial nos chamou a atenção: o MTBF do Adelino.

== MTBF

Tradicionalmente o MTBF é calculado com base nos tempos médios entre falhas de todos os componentes presentes no sistema, porém, há um aspecto difícil de mensurar que é dependente do cenário de aplicação. Assim, uma placa que teria um MTBF muito alto, pode ter um tempo de vida curto num ambiente com alta humidade, ou transientes de energia, por exemplo. Dessa maneira, o MTBF calculado é uma estimativa, que poderá ser ratificado _pela vida real_ ou não. Em resumo, _o MTBF real de um produto acaba sendo descoberto a partir do uso, em condições reais de produção_.

O Adelino completou em outubro de 2022 um total de 24 meses em produção comercial, dentro do projeto RedFi. *Os dados obtidos permitem colocar o MTBF do Adelino em aproximadamente 750000 horas.* Atualmente (dados de Junho/2023) o TPOH do Adelino já ultrapassou 1 milhão de horas.

image:https://github.com/neoautus/Adelino/blob/00777982fb23a2d8f35410d7799082722c48fc6e/Pics/Redfi_Instalado_salao.jpg[RedFi Instalado]
