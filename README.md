# Motor a hidrogênio, da teoria ao carro

**Como um carro a combustão pode queimar hidrogênio?** O [Fiat Siena da UFSM](https://www.ufsm.br/unidades-universitarias/ct/2025/12/11/grupo-de-pesquisa-em-motores-combustiveis-e-emissoes-da-ufsm-apresenta-primeiro-veiculo-movido-a-hidrogenio-do-pais) e o [Ligier JS2 RH2](https://www.bosch-engineering.com/stories/ligier/) mostram o que muda na alimentação, na ignição e na segurança. Os dois usam hidrogênio como combustível. A água, por si só, não fornece energia para manter o motor funcionando.

**[Abrir o guia ilustrado de 10 páginas](./Motor_a_hidrogenio.pdf)** · [Ver peças, ferramentas e etapas](./Sistemas_e_ensaios.md) · [Ampliar o mapa](./Mapa_do_carro.png)

> [!IMPORTANT]
> Este é um estudo técnico de veículos experimentais. Não existe uma lista de peças comprovada para fazer um carro rodar só com água e o próprio alternador. A placa de bancada não pertence ao sistema do carro. Não conecte um gerador caseiro de hidrogênio e oxigênio à admissão. Uma faísca pode causar incêndio ou explosão.

## Por onde começar

| Quero entender | Onde encontrar |
| --- | --- |
| O que foi feito no Brasil e no carro de competição | [Páginas 1 e 2 do guia](./Motor_a_hidrogenio.pdf) |
| Como funcionam tanque, alimentação, motor e proteções | [Mapa dos sistemas](./Mapa_do_carro.png) e páginas 3 a 5 |
| O que a engenharia verifica antes de aprovar o conjunto | [Roteiro e lista de verificações](./Sistemas_e_ensaios.md) e páginas 6 e 7 |
| O que acontece com 5 litros de água | [Cálculo na página 8](./Motor_a_hidrogenio.pdf) e [simulador para baixar](https://github.com/Hatuh1/ressonancia-rlc/raw/refs/heads/main/Simulador_Meyer.html) |
| Como registrar uma medição | [Ficha da página 9](./Motor_a_hidrogenio.pdf) com 11 campos preenchíveis |
| O que Stanley Meyer propôs | [Guia fotográfico em português](./Guia_fotografico_Stanley_Meyer.pdf) e página 10 do guia principal |

Para preencher a ficha, baixe o PDF e abra em um leitor compatível com formulários. Para usar o simulador no celular ou computador, salve o [arquivo HTML](./Simulador_Meyer.html) com a opção **Download raw file** e abra a cópia em um navegador. Ele funciona sem internet.

## Como funciona um veículo abastecido com H2

[![Reservatórios, alimentação, combustão, transmissão e sistemas de proteção de um veículo a hidrogênio.](./Mapa_do_carro.png)](./Mapa_do_carro.png)

### De onde vem a energia?

Na eletrólise, a energia para separar a água vem da eletricidade. O exemplo abaixo considera cerca de 5 kg de água pura, 9 kg de água por kg de hidrogênio e um eletrolisador PEM de referência. A conta entrega todo o trabalho do motor ao alternador. São **valores calculados**, sem medição no Siena ou no Ligier.

| Etapa | Conta | Energia |
| --- | --- | ---: |
| Eletricidade para a eletrólise | (5 ÷ 9) × 55 | 30,56 kWh |
| Energia química do hidrogênio | (5 ÷ 9) × 33,3 | 18,50 kWh |
| Trabalho do motor | 18,50 × 30% | 5,55 kWh |
| Eletricidade recuperada | 5,55 × 65% | 3,61 kWh |

Só **11,8%** da eletricidade retorna nesse cenário, mesmo sem mover as rodas. Motor a 30% e alternador a 65% são hipóteses ajustáveis. Para conferir as referências, veja [água consumida, pág. 14](https://www.hydrogen.energy.gov/docs/hydrogenprogramlibraries/pdfs/review22/sa181_kyle_2022_o-pdf.pdf#page=14), [consumo do sistema PEM em 2022](https://www.energy.gov/cmei/fuels/technical-targets-proton-exchange-membrane-electrolysis) e [energia química por kg de H2](https://www.energy.gov/cmei/fuels/doe-technical-targets-onboard-hydrogen-storage-light-duty-vehicles).

## Stanley Meyer e o experimento elétrico

A [patente US 4.936.961](https://patents.google.com/patent/US4936961A/en) propõe liberar gases da água por pulsos elétricos. O texto não demonstra que um motor consiga abastecer a própria eletrólise. O simulador separa a resposta elétrica do cálculo de energia. Um pico no gráfico de tensão não mede a produção de gás.

| Material complementar | O que permite fazer |
| --- | --- |
| [Guia fotográfico de Meyer](./Guia_fotografico_Stanley_Meyer.pdf) | Identificar nove itens, consultar as imagens de acervo e comparar termos em português e inglês. |
| [Simulador offline](https://github.com/Hatuh1/ressonancia-rlc/raw/refs/heads/main/Simulador_Meyer.html) | Comparar frequências e verificar o efeito dos rendimentos no balanço energético. |
| [Guia de bancada RLC](./Guia_de_bancada_RLC.pdf) | Montar um circuito sem solda em dez passos, sem água ou gás, e medir a tensão no resistor. |
| [Mapa da protoboard](./Mapa_protoboard_RLC.png) | Conferir os encaixes antes de ligar os instrumentos. |

Para o circuito de 10 mH e 100 nF, o pico teórico fica perto de 5,03 kHz. Esse valor se refere aos componentes da placa. Ele não determina uma frequência para decompor água.

## Sobre as referências

Os PDFs identificam as fotos de catálogo, os registros dos veículos e as fontes dos números. O [roteiro técnico](./Sistemas_e_ensaios.md) mostra o que as publicações confirmam, quais dados dependem do projeto e que evidências pedir antes de divulgar uma alegação de desempenho.
