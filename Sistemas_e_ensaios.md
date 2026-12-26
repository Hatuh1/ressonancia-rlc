# O que verificar em um carro a hidrogênio

[Voltar ao início](./README.md) · [Guia ilustrado](./Motor_a_hidrogenio.pdf) · [Mapa do veículo](./Mapa_do_carro.png)

Um motor de combustão a hidrogênio queima H2 com o oxigênio do ar. A água pode aparecer na produção externa do hidrogênio, como auxiliar de resfriamento ou como produto da queima. São três funções distintas.

| Caso documentado | O que o veículo usa | O que é possível concluir |
| --- | --- | --- |
| [Fiat Siena da UFSM](https://www.ufsm.br/unidades-universitarias/ct/2025/12/11/grupo-de-pesquisa-em-motores-combustiveis-e-emissoes-da-ufsm-apresenta-primeiro-veiculo-movido-a-hidrogenio-do-pais) | Combustão de H2 com gerenciamento fornecido pela FuelTech | A universidade descreve uma adaptação e calibração em laboratório. A notícia não divulga o modelo da central, a programação ou o consumo medido. |
| [Ligier JS2 RH2](https://www.bosch-engineering.com/stories/ligier/) | Motor V6 de 3,0 litros e três reservatórios de H2 | A [ficha de 2024](https://www.bosch-mobility.com/media/global/mobility-topics/mobility-topics/experience-days-highlights/onepager/boschexperiencedays2024_energy_h2e_ligier.pdf#page=1) indica também injeção de água. O carro tem combustível armazenado a bordo. |
| [BMW M4 GTS](https://www.press.bmwgroup.com/global/article/attachment/T0236962EN/385978#page=13) | Gasolina e um reservatório auxiliar de água | A água evapora e resfria o ar admitido. A reposição de água não substitui o abastecimento de gasolina. |
| [Proposta de Stanley Meyer](https://patents.google.com/patent/US4936961A/en) | Processo elétrico proposto para liberar gases da água | Um pedido de patente descreve reivindicações do inventor. Não equivale a um ensaio independente de autonomia sob carga. |

## 1. Quais conjuntos fazem parte do projeto?

Os exemplos abaixo descrevem funções de um motor a combustão com H2 fornecido externamente. As configurações variam. Quantidades, materiais e compatibilidade precisam vir do projeto específico. A tabela não é uma lista de compras.

| Conjunto | Função | O que pedir à equipe responsável |
| --- | --- | --- |
| Origem e abastecimento do H2 | Fornecer o combustível na qualidade exigida pelo sistema | Origem do gás, condições de fornecimento e consumo previsto por ciclo. |
| Receptáculo de abastecimento | Permitir o abastecimento do armazenamento homologado para a aplicação | Identificação do padrão e comprovação de compatibilidade. |
| Tanques e suportes | Conter o gás e manter os reservatórios protegidos | Rastreabilidade, documentação de integridade, vida útil e análise estrutural. |
| Válvulas de isolamento e dispositivos de proteção | Controlar o fluxo e limitar as consequências de falhas | Relatório das proteções e comportamento previsto em emergência. |
| Regulador de pressão | Adequar o fornecimento à demanda do motor | Compatibilidade e resultados de funcionamento durante variações de carga. |
| Linhas, conexões e vedações | Conter e conduzir gás sem perda indevida | Compatibilidade com H2, resistência a vibrações e laudo de estanqueidade. |
| Sensores de pressão e temperatura | Acompanhar as condições do armazenamento e da alimentação | Calibração, limites definidos no projeto e detecção de leituras inválidas. |
| Detectores de hidrogênio | Identificar gás fora do circuito | Evidência de calibração e reação aos alarmes. |
| Central de armazenamento (HSCU) | Supervisionar tanques e alimentação e comunicar falhas | Registro das funções de proteção e da comunicação com a central do motor. |
| Compartimentos, ventilação e estrutura | Afastar possíveis vazamentos da cabine e de fontes de ignição | Análise de acúmulo de gás, calor, impactos e proteção dos ocupantes. |
| Admissão e controle de ar | Fornecer ar nas condições que o motor exige | Registro das condições do ar e da resposta a mudanças de carga. |
| Flauta e injetores | Distribuir e dosar H2 para a combustão | Identificação dos componentes, ensaios de vazão e repetibilidade. |
| Velas e bobinas | Produzir a centelha no momento comandado | Relatório de estabilidade de combustão e investigação de pré-ignição. |
| Central do motor (ECU), chicote e alimentação elétrica | Coordenar os sensores e atuadores do motor | Versão da calibração e resposta a perda de sinal e de alimentação. |
| Motor e arrefecimento | Converter energia em trabalho e dissipar calor | Desempenho sob carga e registros térmicos e de durabilidade. |
| Transmissão e rodas | Entregar o trabalho ao solo | Local da medição e distinção entre potência no eixo e nas rodas. |
| Escape e controle de emissões | Conduzir gases e limitar poluentes | Medição de NOx e dos demais poluentes aplicáveis, com método declarado. |

**Referências visuais** — [Reservatórios e proteção do Ligier](https://www.bosch-engineering.com/stories/ligier/), [regulador e válvula](https://www.bosch-presse.de/pressportal/de/en/bosch-expands-its-hydrogen-portfolio-234944.html), [HSCU](https://www.bosch-mobility.com/en/solutions/powertrain/fuel-cell-electric/hydrogen-storage-control-unit/), [injetor e flauta](https://www.bosch-mobility.com/media/global/solutions/passenger-cars-and-light-commercial-vehicles/powertrain-solutions/direct-injection-system-for-hydrogen-engines/ps_summary_di_en_300dpi_20240806.pdf) e [formação de NOx](https://www.energy.gov/cmei/fuels/does-use-hydrogen-produce-air-pollutants-such-nitrogen-oxides).

## 2. Ferramentas e evidências

Uma oficina precisa de equipamento adequado e de pessoal capacitado para a tecnologia. A avaliação de segurança vai além das medições de aperto e de tensão.

| Instrumento | O que se verifica no laudo |
| --- | --- |
| Torquímetro e instrumentos dimensionais | Identificação da peça, tolerância, critério de aceitação e calibração da ferramenta. |
| Detecção de H2 e equipamento de ensaio de estanqueidade | Identificação do conjunto avaliado, método, condição de ensaio e resultado. |
| Dinamômetro de bancada ou de rolos | Torque, rotação e potência no ponto correto. Compare eixo com eixo e roda com roda. |
| Medidor de vazão mássica e registro de combustível | Massa efetivamente consumida, variação do estoque e eventuais abastecimentos. |
| Analisador de potência e registro da bateria | Energia de todas as fontes elétricas no mesmo intervalo, com fluxo de carga e descarga. |
| Osciloscópio, aquisição de dados e diagnóstico | Sinais, falhas e horário comum aos registros. O pico de tensão, isoladamente, não informa energia. |
| Analisador de gases | Emissões sob carga, incluindo NOx. A presença de vapor de água não prova emissão zero. |

Veja as [fotos do laboratório da UFSM](https://www.ufsm.br/grupos/gpmot/infraestrutura) e o [inventário do LABMOT](https://www.ufsm.br/cursos/pos-graduacao/santa-maria/pgmec/laboratorio-de-motores-labmot). São referências de infraestrutura, sem confirmação de que cada instrumento tenha sido usado no Siena.

## 3. Em que ordem a equipe avalia o projeto?

1. **Definir a aplicação.** Documentar veículo, versão, uso em pista ou via pública, motor, combustível, autonomia e condições de referência.
2. **Verificar a autorização.** No Brasil, antes de modificar um veículo registrado, consultar o órgão de trânsito. Confirmar se a alteração específica é permitida, obter autorização prévia e verificar as exigências aplicáveis. Ver [art. 98 do CTB](https://www.planalto.gov.br/ccivil_03/leis/l9503compilado.htm) e [Resolução Contran 916/2022, arts. 3 a 5 e anexos](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/resolucoes/Resolucao9162022.pdf/%40%40download/file#page=1). A existência de um protótipo não equivale à autorização.
3. **Especificar os conjuntos.** Identificar o responsável técnico, fornecedores, compatibilidade dos materiais e disponibilidade do combustível. Uma lista de peças sem esses dados é insuficiente para aprovar a montagem.
4. **Avaliar falhas antes de qualquer ensaio.** Exigir análise de vazamento, perda elétrica, ignição acidental, superaquecimento e colisão. Conferir se as medidas independentes de proteção estão documentadas.
5. **Validar em instalações apropriadas.** Solicitar laudos dos conjuntos, relatórios de integração e resultados reproduzíveis sob carga. As instruções específicas de montagem e calibração dependem do fabricante e do projeto aprovado.
6. **Analisar os dados e a regularização.** Conferir consumo, potência, emissões, incertezas e falhas. Confirmar os documentos de segurança e registro exigidos antes de considerar circulação em via pública.

## 4. Como verificar uma alegação de funcionamento só com água?

Use a [ficha preenchível da página 9](./Motor_a_hidrogenio.pdf). Registre o que entra e sai do veículo durante o mesmo intervalo. Um vídeo do carro ligado, sem medidas da bateria e dos tanques, é inconclusivo.

- [ ] O ensaio informa a duração, a carga e o local de medição da potência?
- [ ] A energia da bateria foi medida antes e depois em kWh, em vez de comparar só a tensão?
- [ ] A equipe contabilizou carregadores, fontes externas, tanques e demais combustíveis?
- [ ] O resultado distingue energia elétrica, energia química e trabalho nas rodas?
- [ ] Os instrumentos têm identificação, calibração e incerteza declaradas?
- [ ] Há relatório independente e dados brutos que permitam repetir a análise?

Para uma potência média de 10 kW durante meia hora, o trabalho é de 5 kWh. Uma bateria que perde 5 kWh nesse intervalo já representa uma fonte de energia que precisa entrar na conta. A comparação ainda deve incluir perdas e outros consumos. Não some como energia externa o hidrogênio produzido dentro da própria fronteira do ensaio se a energia usada para produzi-lo já foi contabilizada.

**Limite de segurança.** O hidrogênio se inflama facilmente. A mistura com oxigênio pode explodir. Não faça testes com gás em garagem, não ligue uma célula caseira ao motor e não procure vazamentos com chama. Consulte a [orientação de segurança do Departamento de Energia dos EUA](https://www.energy.gov/cmei/fuels/safe-use-hydrogen).

[Voltar ao início](./README.md)
