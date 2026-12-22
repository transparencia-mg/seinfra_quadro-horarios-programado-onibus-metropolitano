Este conjunto de dados apresenta a programação oficial de partidas das linhas do transporte coletivo metropolitano por ônibus da Região Metropolitana de Belo Horizonte (RMBH), sob gestão da Secretaria de Estado de Infraestrutura, Mobilidade e Parcerias (SEINFRA/MG).

Os dados são extraídos pela Diretoria de Gestão Estratégica de Informações de Transporte Metropolitano e Intermunicipal (DIT) do Relatório de Viagens do Sistema de Gestão do Transporte Metropolitano (SGTM). Para cada dia do mês de referência, são informadas as partidas programadas de cada linha, com o tipo de dia de operação, o ponto de controle (PC) de partida e o horário programado.

**Arquivos:** um recurso por mês de referência, com o nome `quadro-horarios-programado-onibus-metropolitano_AAAA-MM` (CSV, separador ponto e vírgula, UTF-8). Granularidade: uma linha por partida programada. Atualização mensal.

**Dicionário de dados**

- `data_referencia` – date (AAAA-MM-DD): data da partida programada.
- `tipo_dia` – string: tipo de dia de operação da linha na data, sem acento (ex.: DIA UTIL, SABADO, DOMINGO/FERIADO).
- `cod_linha` – string: código do atendimento (linha). Ex.: 1000, 833R.
- `pc` – integer: ponto de controle de partida da viagem (1 ou 2).
- `horario_partida` – time (hh:mm): horário programado de partida da viagem.

**Observações**

- São publicadas todas as partidas com horário especificado no quadro, tenham sido realizadas ou não. Viagens suplementares, que não têm horário especificado, não fazem parte do conjunto.
- O tipo de dia segue o cadastro de cada linha no SGTM: algumas linhas operam com quadro próprio por dia da semana (ex.: SEGUNDA-FEIRA, TERCA-FEIRA) em vez de DIA UTIL. Também podem ocorrer tipos especiais, como SABADO ATIPICO.
- Em linhas com mais de um ponto de controle, pode haver partidas no mesmo horário: são saídas simultâneas de PCs diferentes, identificadas pela coluna `pc`, e não duplicidades.
- As alterações e reprocessamentos de cada publicação estão registrados no histórico de alterações abaixo.
