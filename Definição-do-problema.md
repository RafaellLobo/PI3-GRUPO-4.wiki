## 1. CONTEXTO:
Radiômica é uma abordagem quantitativa que extrai, a partir de imagens médicas,
como Tomografias Computadorizadas (TC), características mensuráveis das regiões
de interesse. Entre elas, podemos citar a forma, textura, densidade,
heterogeneidade, permitindo analisar características que não são facilmente
identificáveis nas imagens . Dentro do contexto do câncer de pulmão, essa técnica
visa identificar padrões ocultos ao olho do médico que se relacionam com o fenótipo
tumoral (maligno e benigno), sendo possível ser feito o levantamento do score de
risco do caso, o qual pode auxiliar o médico na predição da resposta e avaliação
prognóstica.

## 2. O QUE JÁ EXISTE?
Atualmente a radiômica já é utilizada no câncer de pulmão para auxiliar na
classificação de nódulos, diferenciação entre lesões benignas e malignas, avaliação
de prognósticos e predição da resposta ao tratamento. Estudos utilizam
características extraídas principalmente de exames de Tomografia
Computadorizada (TC), combinadas a técnicas de aprendizado de máquina, para
identificar padrões relacionados ao comportamento de tumores. Também existem
pesquisas que exploram outras modalidades de imagem, como PET-CT, buscando
obter informações complementares para melhorar a análise dos pacientes.

### 1. Hunter et al. (2022) — A radiomics-based decision support tool
improves lung cancer diagnosis in combination with the Herder score in
large lung nodules
https://www.sciencedirect.com/science/article/pii/S2352396422005266

## Método: assinatura radiômica de TC + segmentação automatizada + comparação
com radiologistas e scores clínicos Brock/Herder.
Resultado: AUC de 0,83 no teste e 0,75 em validação externa.

### 2. Saied et al. (2023) — Efficient pulmonary nodules classification using
radiomics and different artificial intelligence strategies
https://link.springer.com/article/10.1186/s13244-023-01441-6

## Método: LIDC-IDRI, 1.007 nódulos de 551 pacientes, extração de características de
textura, seleção com PCA e comparação de vários modelos tradicionais: Regressão
Logística, SVM, Random Forest, XGBoost, KNN, AdaBoost, entre outros.
Resultado: entre os modelos tradicionais, Random Forest apresentou AUROC de
aproximadamente 0,885, enquanto SVM apresentou a melhor acurácia,
aproximadamente 0,819.

## 3. Tang et al. (2024) — Multi-type classification of lung nodules based on
CT radiomics and ensemble learning for diversity weighting
https://qims.amegroups.org/article/view/131668/html?
Método: features radiômicas do LIDC-IDRI + ensemble de diferentes
classificadores, comparando votação tradicional com uma estratégia de ponderação
pela diversidade dos modelos.
Resultado: para classificação benigno × maligno, o modelo obteve AUC de 0,8953.

## 3. GAP DA PESQUISA:
Apesar dos resultados promissores da radiômica na avaliação de nódulos
pulmonares, a grande quantidade e correlação entre as features extraídas pode
gerar redundância e aumentar o risco de overfitting. Além disso, ainda é necessário
investigar quais características radiômicas são realmente relevantes para a
estimativa de malignidade e se modelos baseados em um conjunto completo de
features oferecem ganhos em relação a abordagens mais simples e interpretáveis.
Dessa forma, o projeto investigará a seleção e a importância das features
radiômicas na construção de um score de risco, comparando os resultados com um
baseline de características de forma e Regressão Logística.

## 4. PERGUNTA DE PESQUISA: (MODELO SMART)
Em nódulos pulmonares do dataset LIDC-IDRI, a utilização de features radiômicas
de forma, intensidade e textura, extraídas com PyRadiomics e submetidas à
seleção de características, permite construir, até o final do semestre, um modelo
de scoring de risco de malignidade com AUC-ROC próximo ou superior a 0,80,
correlação com a malignidade mediana anotada pelos radiologistas e identificação
das 10 features mais relevantes, em comparação ao baseline baseado em volume,
diâmetro, esfericidade e Regressão Logística?
● S — Específica: LIDC-IDRI + features radiômicas + scoring de risco de
malignidade.

● M — Mensurável: AUC-ROC + correlação de Spearman + Top-10 features.

● A — Alcançável: PyRadiomics + modelos tradicionais de Machine Learning
previstos no projeto.

● R — Relevante: avaliação do risco de malignidade de nódulos pulmonares.

● T — Temporal: até o final do semestre.

## 5. MÉTRICAS DE SUCESSO:

● AUC-ROC: medir a capacidade do modelo de diferenciar nódulos benignos e
malignos.

○ Baseline: AUC ≥ 0,70

○ Modelo com features radiômicas completas: AUC ≥ 0,80

● Correlação de Spearman: medir a relação entre o score previsto pelo modelo
e a malignidade mediana atribuída pelos radiologistas.

● Feature Importance: identificar e apresentar as 10 features radiômicas mais
relevantes para a predição, utilizando técnicas como SHAP ou importância
por impureza.

● Comparação com Lung-RADS: verificar qualitativamente se o score
produzido pelo modelo apresenta concordância com a estratificação clínica
Lung-RADS.

● Sensibilidade e especificidade: avaliar principalmente a capacidade do
modelo de identificar corretamente os casos malignos, considerando que
falsos negativos possuem maior impacto clínico.

● Intervalo de confiança de 95%: todas as métricas numéricas devem ser
acompanhadas de IC 95%, calculado por bootstrap com no mínimo 500
reamostragens.