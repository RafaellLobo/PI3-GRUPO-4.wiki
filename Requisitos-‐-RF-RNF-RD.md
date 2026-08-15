Estrutura de Requisitos (RF, RNF e Domínio)

## Requisitos Funcionais (RF)

● RF01 — Permitir autenticação do paciente, do médico e do admin.

● RF02 — Permite marcar consultas e exames on-line.

● RF03 — Faz o envio de notificações. (e-mails, lembretes automáticos).

● RF04 — Recebe imagens DICOM (TC) para início do processo.

● RF05 — Faz o pré-processamento das imagens e dados.

● RF06 — Faz a análise com base em um modelo treinado (saída: probabilidade/score
de risco).

● RF07 — Registra as informações/métricas do treinamento e a versão do modelo em
uso.

● RF08 — Faz a validação dos dados obtidos. (etapa KDD).

● RF09 — Gera as métricas específicas daquele conjunto do paciente.

● RF10 — Gera relatório após a classificação.

● RF11 — Abre o campo para anotação do especialista (obrigatória para aprovação).

● RF12 — Manter trilha de auditoria do caso (acessos, alterações, anotações,
aprovação/rejeição, timestamps e versão do modelo).

● RF13 — Envia o resultado do exame ao paciente somente após
aprovação/assinatura do médico.

● RF14 — Permitir que o médico rejeite o resultado do sistema, registre o motivo e
retorne o caso para reprocessamento/novo exame.

● RF15 — Permitir ao admin gerenciar usuários, perfis/permissões e visualizar
casos/exames/relatórios para fins operacionais e auditoria.

## Requisitos Não Funcionais (RNF)

● RNF01 (Desempenho) — Apoiar a decisão clínica com baixa latência.
○ Métrica (alvo): processamento ponta-a-ponta do exame (RF04–RF10) em ≤
30s (p90) e ≤ 60s para exames dentro dos limites suportados.

● RNF02 (Disponibilidade) — Garantir acesso contínuo para não interromper o
trabalho clínico.
○ 99,9% de disponibilidade mensal.

● RNF03 (Segurança e privacidade) — Proteger dados sensíveis (DICOM/TC,
laudos, diagnósticos e dados pessoais).

● RNF04 (Confiabilidade e integridade) — Garantir que upload/armazenamento de
DICOM não seja corrompido e que o mesmo exame+mesmo modelo gere o mesmo
resultado.

● RNF05 (Rastreabilidade e responsabilidade) — Toda entrega ao paciente deve
ser rastreável: quem analisou, quem aprovou, quando aprovou e quais anotações
foram registradas.

● RNF06 (Usabilidade) — Fluxo de revisão eficiente para o médico: visualizar exame,
ver score/saídas do modelo, ler relatório e registrar anotação obrigatória.

● RNF07 (Interoperabilidade) — Entrada principal em DICOM (TC) e possibilidade de
exportar relatório/resultado para sistemas do hospital.

● RNF08 (Explicabilidade/apoio à decisão) — Exibir saídas interpretáveis para o
médico.

○ Saída : probabilidade (%) e/ou score de risco, além de mapa de calor para
apoiar a revisão.

● RNF09 (Manutenibilidade/MLOps) — Versionamento do modelo, registro de
métricas de treinamento e capacidade de comparar/retroceder versões (rollback).

## Regras de Domínio (RD)

 ● RD01 — Apoio (não diagnóstico automático)
○ O sistema é apoio à decisão: não “diagnostica”. O diagnóstico final é do
médico.

 ● RD02 — Validação obrigatória do médico + anotação obrigatória
○ Antes de liberar o resultado ao paciente, o médico deve aprovar/assinar e
registrar anotação obrigatória, assumindo a responsabilidade pelo
diagnóstico informado.

 ● RD03 — Direito de rejeição do resultado do sistema
○ Se o médico considerar o resultado não confiável, deve poder rejeitar a saída
do sistema e registrar o motivo.
○ Resultado rejeitado não pode ser enviado ao paciente.

 ● RD04 — Perfis e acesso (paciente/médico/admin)
○ Paciente: acessa apenas seus próprios resultados, após aprovação médica.
○ Médico: acessa casos de sua responsabilidade e pode aprovar/assinar ou
rejeitar.

○ Admin (laboratório/hospital): pode visualizar imagens e relatórios, além de
administrar usuários; não pode alterar conteúdo clínico assinado.

 ● RD05 — Vínculo do exame ao paciente e à solicitação
○ Cada exame DICOM/TC deve estar associado a um paciente e a uma
solicitação/consulta; é proibido misturar dados entre pacientes.

 ● RD06 — Qualidade mínima do exame
○ Para executar pré-processamento/análise , o DICOM deve passar por
validações (integridade do arquivo, série correta, metadados essenciais).

 ● RD07 — Rastreabilidade clínica e do modelo
○ Todo relatório deve registrar: versão do modelo, data/hora, identificador do
exame, e trilha de auditoria (quem aprovou/rejeitou e anotou) para auditoria e
conformidade.