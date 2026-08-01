# Caderno Temático: IA Aplicada à Manutenção Preditiva Industrial

> Projeto desenvolvido para o desafio PBL do Bootcamp Bradesco de Inteligência Artificial da [DIO](https://www.dio.me/), utilizando o NotebookLM como ferramenta de aprendizagem ativa.

---

## 1. Contexto e Objetivos

**Por que esse tema?**

Trabalho na área de elétrica e automação em uma biorrefinaria industrial de grande porte, atuando com sistemas de automação, infraestrutura elétrica (CCMs, painéis de Remotas I/O) e projetos de digitalização/melhoria contínua na planta. A manutenção preditiva baseada em IA é uma fronteira direta desse trabalho — entender como os modelos funcionam na prática ajuda a conectar teoria de IA (que estudo na FIAP) com problemas reais de chão de fábrica.

**Objetivos de estudo:**

- [ ] Entender os principais tipos de manutenção industrial (corretiva, preventiva, preditiva) e onde a IA se encaixa em cada um
- [ ] Mapear quais tipos de dados de sensores/máquinas alimentam modelos preditivos (vibração, temperatura, corrente, som, etc.)
- [ ] Compreender as motivações para a aplicação de IA na manutenção preditiva industrial
- [ ] Identificar desafios reais de implementação (qualidade de dados, custo de sensores, resistência organizacional)


---

## 2. Curadoria de Fontes

Fontes selecionadas, lidas e carregadas no NotebookLM (3 a 5 fontes abertas em texto/PDF):

| # | Título | Autor/Instituição | Link | Formato |
|---|--------|--------------------|------|---------|
| 1 | *Predictive Maintenance Using Machine Learning: A Review* |ArXiv / Review Survey|https://arxiv.org/pdf/2103.11148|PDF (Artigo Científico)|
| 2 | *Deep Learning Models for Predictive Maintenance: A Survey, Comparison, Challenges and Prospect*| Oscar Serradilla et al. / ACM / ArXiv|https://arxiv.org/pdf/2010.03207| PDF (Artigo Científico) |
| 3 | *Estudo de Caso de Desenvolvimento de Sistema para Manutenção Preditiva 4.0* |Revista Produção Online| https://www.producaoonline.org.br/rpo/article/download/4557/2227/14472| PDF (Estudo de Caso)|
| 4 | *Aplicação da Inteligência Artificial na Engenharia de Confiabilidade e Manutenção Preditiva: Um Estudo de Caso na Indústria de Mineração*| Revista REASE| https://periodicorease.pro.br/rease/article/download/16252/8891/37863| PDF (Artigo Científico)|


**Critério de seleção:** *Além destas fontes destacadas, foram utilizadas outras 12 fontes incluindo artigos, vídeos e estudos de caso. Esses textos juntos, trazem uma visão ampla sobre as oportunidades tecnológicas de ponta e os desafios práticos de implementação nas empresas modernas*

---

## 3. Engenharia de Prompts e "Cicatrizes"

Aqui documento as perguntas que fiz ao NotebookLM, as respostas obtidas e as dificuldades no caminho.

### Prompt 1
**Pergunta:**
> *Quais as principais motivações para aplicar a Inteligência Artificial na manutenção preditiva Industrial?*

**Resposta obtida (resumo):**
1. Redução de Custos e Retorno sobre o Investimento (ROI)
- Otimização Financeira: A manutenção preditiva eficaz pode reduzir os custos de manutenção em até 60%.
Estudos indicam que a implementação correta dessas tecnologias pode diminuir os custos operacionais totais entre 18% e 25%.
- Alto Retorno: Existe a promessa de um retorno sobre o investimento (ROI) de até 1000%, tornando-a a estratégia de manutenção mais custo-eficiente disponível.
Economia em Peças e Mão de Obra: Ao prever falhas, evita-se a substituição desnecessária de componentes que ainda possuem vida útil e reduz-se gastos com horas extras emergenciais.

2. Aumento da Eficiência Operacional e Disponibilidade
- Redução do Downtime: O tempo de inatividade não planejado é um dos problemas mais graves da indústria, podendo causar perdas de 5% a 20% na produtividade.
A IA permite reduzir o tempo de inatividade em cerca de 24%, garantindo que as máquinas permaneçam operacionais por mais tempo.
- Melhoria no OEE: A manutenção preditiva tem potencial para elevar a Eficiência Global do Equipamento (OEE) para níveis acima de 90%, antecipando requisitos de intervenção antes que o desempenho caia.
Disponibilidade de Ativos: Aumenta a disponibilidade das máquinas em 5% a 15%, permitindo extrair mais valor do parque tecnológico já existente.

3. Extensão da Vida Útil dos Ativos
- Máximo Aproveitamento: A IA ajuda a identificar o momento ótimo para a manutenção, maximizando a vida útil de componentes e equipamentos ao utilizar todo o seu potencial de trabalho antes da substituição.
- Prevenção de Danos Secundários: Ao detectar uma falha potencial precocemente (na curva P-F), a IA evita que um problema simples evolua para uma falha funcional catastrófica que poderia destruir o equipamento ou danificar componentes secundários caros.
   
4. Gestão da Complexidade e Big Data
- Processamento de Grandes Volumes de Dados: Instalações industriais modernas geram centenas de milhares de dados por segundo através de sensores de vibração, temperatura e pressão. A IA é essencial para processar esse Big Data e encontrar correlações ocultas que modelos estatísticos tradicionais não conseguem detectar.
- Sistemas Não Lineares: Algoritmos de Machine Learning e Deep Learning são capazes de modelar comportamentos complexos e não lineares de máquinas modernas, adaptando-se a condições operacionais dinâmicas.

5. Segurança e Qualidade
- Mitigação de Riscos: A predição de falhas atua como uma medida preventiva contra acidentes de trabalho e eventos catastróficos, aumentando a segurança dos operadores.
- Controle de Qualidade: Ao monitorar a saúde dos ativos, a IA ajuda a evitar flutuações no processo produtivo que resultariam em produtos defeituosos, reduzindo refugos, recalls e reclamações de garantia.

6. Tomada de Decisão Estratégica
- Transição Proativa: Permite que as empresas abandonem modelos reativos (consertar após a quebra) para adotar uma estratégia proativa e baseada em dados, melhorando o planejamento estratégico e a adaptabilidade ao mercado.
- Visão Sistêmica: A integração de dados de manutenção com outras áreas (suprimentos, vendas, financeiro) permite uma visão holística do negócio, transformando a manutenção em uma função estratégica para a competitividade da organização.

**Dificuldade/ajuste necessário:**
*A resposta foi boa, porém, o que desejava era algo mais resumido então fiz um pequeno ajuste*

---

### Prompt 2 (variação/refinamento)
**Pergunta:**
> *A resposta foi boa, mas, preciso de algo mais enxuto e direcionado. dentre esses pontos, selecione os 3 principais.*

**Resposta obtida (resumo):**

- Redução de Custos Operacionais: A IA identifica a causa raiz dos problemas e permite programar reparos apenas quando necessário, evitando o acúmulo de danos que resultam em grandes gastos e substituição desnecessária de peças.

- Aumento da Disponibilidade e Redução de Downtime: O monitoramento contínuo via sensores e algoritmos pode reduzir o tempo de inatividade das máquinas em cerca de 24%, garantindo que os ativos operem por mais tempo sem interrupções inesperadas.
- Tomada de Decisão Estratégica e Acuracidade: O processamento de grandes volumes de dados (Big Data) transforma informações complexas em insights acionáveis, permitindo que os gestores tomem decisões mais assertivas, ágeis e proativas para o negócio.


**Agora consegui o que estava buscando! 3 pontos principais e rápidos. A primeira resposta foi sim muito boa, mas tudo depende da nossa necessidade no momento.**


---

### Prompt 3
**Pergunta:**
> *Quais os sensores mais utilizados na coleta de dados e como a IA pode ser integrada neles?* 

**Sensores Mais Utilizados**
Com base em revisões bibliográficas e estudos de caso, os tipos de sensores mais comuns incluem:
- Temperatura (60,71%): Monitoram variações térmicas no equipamento, partes específicas ou no ambiente circundante.
- Vibração (46,42%): Sensores de vibração (como acelerômetros) são essenciais para identificar degradação em rolamentos, eixos e desalinhamentos.
- Ruído e Emissão Acústica (32,14%): Capturam ruídos audíveis e sinais de alta frequência que indicam falhas incipientes.
- Pressão (28,57%): Utilizados para monitorar fluidos e o desempenho de componentes como extrusoras e filtros.
- Outras Grandezas: Incluem sensores de corrente elétrica e tensão (para eficiência energética), umidade, fluxo de ar, e sensores químicos para análise de viscosidade de óleos.

**Integração da IA nos Sensores**
- A Inteligência Artificial é integrada aos sensores de diversas maneiras para transformar dados brutos em insights acionáveis:
IA na Borda (Edge AI): Esta é uma tendência crescente onde o processamento de dados e a tomada de decisão ocorrem diretamente nos dispositivos periféricos ou sensores. Isso permite respostas em tempo real, reduz a latência e a dependência de conectividade constante com a nuvem. Sensores modernos podem vir com poder de processamento básico integrado para processar, criptografar e analisar dados localmente antes de enviá-los.

- Detecção de Anomalias e Padrões: Algoritmos de Machine Learning analisam continuamente os dados dos sensores para identificar desvios do comportamento normal. Por exemplo, modelos de Redes Neurais Convolucionais (CNN) e Autoencoders podem extrair características automaticamente de sinais brutos de vibração para detectar falhas.

- Engenharia de Recursos (Feature Engineering): A IA permite transformar leituras brutas em recursos temporais complexos, como a Vida Útil Restante (RUL), suavizando ruídos operacionais e prevendo riscos de falha em ciclos futuros.
Sistemas Físico-Cibernéticos e Gêmeos Digitais: Sensores integrados alimentam plataformas de IA que criam gêmeos digitais, simulando continuamente o estado real dos ativos físicos para uma visão preditiva precisa.

- Contextualização de Dados: A IA integra os dados em tempo real dos sensores com históricos de manutenção e registros de ERP, permitindo que o modelo aprenda com eventos passados para prever falhas futuras com maior acurácia.


**Percebe-se que, agora, o a resposta seguiu um padrão mais interessante. Os sensores foram descritos rapidamente num formato de Bullet Points e as Integrações de IA seguiram-se com pequenos resumos do que se tratam, sem seguimentar em mais pontos como na resposta do primeiro Prompt. Isso mostra a capacidade da IA não só de explorar as fontes propostas, mas também, de se adaptar a forma como o usuário quer conversar.**


## 4. Miniguia de Estudo

### 4.1 Resumos Estruturados

#### Manutenção corretiva vs. preventiva vs. preditiva
**1. Manutenção Corretiva (Reativa)**
Também conhecida como "Run-to-Failure" (R2F), esta abordagem foca no reparo apenas após a ocorrência da falha.

**2. Manutenção Preventiva (Baseada no Tempo/Uso)**
É uma estratégia baseada em um plano pré-agendado, independentemente da condição real do equipamento no momento.

**3. Manutenção Preditiva (Baseada na Condição)**
Esta modalidade utiliza o monitoramento contínuo e diagnóstico em tempo real para agir apenas quando necessário.


#### Dados usados em manutenção preditiva
- Dados de Sensoriamento (Monitoramento de Condição): Coletados em tempo real para refletir o estado físico do ativo, incluem vibração, temperatura, pressão, vazão, ruído, emissão acústica e grandezas elétricas (tensão e corrente).
- Dados Operacionais e de Processo: Fornecem o contexto do uso da máquina, como velocidade de rotação, torque, potência mecânica, telemetria, consumo de combustível e parâmetros específicos de produção (ex: velocidade de extrusão).
- Dados Históricos e de Eventos: Registros essenciais para treinar modelos de IA, abrangendo o histórico de manutenções (corretivas e preventivas), logs de alarmes, códigos de diagnóstico de falha e sequências de eventos.
Dados de Inspeção e Laboratório: Informações detalhadas vindas de análises químicas de óleos lubrificantes (viscosidade e partículas), termografia e imagens de inspeção visual.
- Dados Externos e Ambientais: Fatores do entorno que influenciam o desempenho, como umidade do ar, temperatura ambiente, velocidade do vento e perfis de comportamento dos operadores.
- Formatos de Dados: Podem ser apresentados como estruturados (tabelas e bancos de dados), não estruturados (imagens, vídeos, áudios e textos livres) ou semiestruturados (arquivos JSON e XML para troca de mensagens entre sistemas).

#### Técnicas de IA/ML aplicadas
**1. Redes Neurais e DeepLearning**
- Redes Neurais Artificiais (ANN / MLP)
  Utilizadas para mapear relações complexas entre entradas de sensores e estados do equipamento.
- Redes Neurais Convolucionais (CNN)  
  Eficazes na extração automática de características de sinais e imagens de inspeção, preservando as relações de vizinhança nos dados.
- Redes Neurais Recorrentes (RNN, LSTM e GRU)
  Especializadas em séries temporais, sendo ideais para modelar dependências temporais e prever falhas futuras com base em dados históricos.
- Autoencoders (AE)
  Aplicados na detecção de anomalias e na redução de dimensionalidade. Aprendem a reconstruir dados normais e apontam falhas quando há um alto erro de reconstrução.

**2. Aprendizado Supervisionado (Algoritmos Clássicos)**
 - Support Vector Machines (SVM / SVR)
  Técnica robusta utilizada na classificação de falhas e regressão para estimar a Vida Útil Restante (RUL).
- Ensemble Learning (Random Forest, XGBoost e AdaBoost)
  Modelos baseados em árvores de decisão que oferecem alta acurácia no processamento de grandes volumes de dados industriais.
- Métodos Estatísticos de Classificação (KNN e Naïve Bayes)  
  Algoritmos estruturados para a classificação rápida de estados de operação.
- Regressões (Linear e Logística)
  Utilizadas para a previsão de variáveis contínuas ou estimativa da probabilidade binária de ocorrência de falhas.

**3. Aprendizado Não Supervisionado e Técnicas Especializadas**
- Algoritmos de Agrupamento (ex: K-Means)
  Agrupamento de dados não rotulados para identificar novos padrões de comportamento ou diferentes estados de falha.
- Self-Organizing Maps (SOM)
  Mapeamento e organização de representações internas de dados complexos em matrizes de baixa dimensão para diagnóstico.
- Modelagem Probabilística (Redes Bayesianas e HMM)
  Aplicações em Modelos de Markov Ocultos e redes probabilísticas para inferir estados ocultos de degradação e lidar com incertezas.
- Aprendizado por Reforço (Reinforcement Learning)
  Focado na tomada de decisão sequencial e na otimização automatizada de políticas e rotinas de manutenção.

#### Desafios de implementação
**1. Dados e Complexidade Técnica**
- Escassez de Dados de Falha  
  Como as máquinas são feitas para não falhar, é difícil coletar dados reais de quebras.
- Variabilidade  
  Máquinas idênticas podem ter comportamentos diferentes, dificultando a replicação de modelos de IA.
- Big Data  
  O volume massivo de dados gerados por milhares de máquinas, muitas delas antigas, exige alta capacidade de processamento.

**2. Infraestrutura e Conectividade**
- Sistemas Legados  
  Máquinas antigas exigem engenharia de retrofitting com sensores IoT para gerar dados.
- Interoperabilidade  
  Dificuldade em integrar sistemas e protocolos de comunicação de diferentes fabricantes.
- Cibersegurança  
  O aumento da conectividade amplia o risco de ataques e vazamento de dados industriais.

**3. Cultura Organizacional e Capital Humano**
- Confiança no Algoritmo  
  Necessidade de mudar a mentalidade das equipes para confiar em previsões digitais em vez de apenas na observação física.
- Falta de Especialistas  
  Carência de profissionais que dominem simultaneamente a manutenção industrial e a ciência de dados.
- Resistência Interna  
  Insegurança dos colaboradores quanto a novos processos e mudanças nos postos de trabalho.

**4. Estratégia e Finanças**
- Justificativa de ROI  
  É complexo provar financeiramente o retorno de falhas que foram evitadas e não chegaram a ocorrer.
- Escalabilidade  
  Dificuldade em expandir projetos-piloto bem-sucedidos para toda a planta ou empresa.
- Altos Custos  
  Investimentos necessários em sensores, infraestrutura de nuvem e treinamento contínuo.

### 4.2 Glossário

| Termo | Definição |
| :--- | :--- |
| **5G** | Quinta geração de internet móvel, essencial para a Indústria 4.0 por permitir baixa latência e a interconexão massiva de dispositivos industriais em tempo real. |
| **Big Data** | Processo de análise de grandes volumes de dados (caracterizados pelos "7V’s", como Volume e Velocidade) para identificar tendências e oportunidades de negócio. |
| **Cibersegurança** | Conjunto de práticas e tecnologias voltadas para proteger dados industriais contra vazamentos ou acessos indevidos em sistemas conectados. |
| **Curva P-F** | Gráfico que representa a relação entre a condição de um equipamento e o tempo, mostrando o intervalo entre a detecção de uma falha potencial (P) e a ocorrência da falha funcional (F). |
| **Downtime (Tempo de Inatividade)** | Período em que uma máquina ou linha de produção permanece parada; a redução desse tempo é uma das principais metas da manutenção preditiva. |
| **Edge IA (IA na Borda)** | Processamento de dados e tomada de decisão realizados diretamente nos sensores ou dispositivos locais, reduzindo a necessidade de enviar tudo para a nuvem e diminuindo a latência. |
| **Gêmeos Digitais (Digital Twins)** | Modelos virtuais que simulam o comportamento de ativos físicos em tempo real para prever sua vida útil e desempenho. |
| **Indústria 4.0** | Conceito que representa a quarta revolução industrial, integrando tecnologias como IA, IoT, robótica e computação em nuvem aos processos fabris. |
| **IoT (Internet das Coisas)** | Habilidade de objetos e máquinas se comunicarem entre si, coletando e transmitindo dados através da internet. |
| **Machine Learning (Aprendizado de Máquina)** | Subcampo da IA focado em algoritmos que aprendem padrões a partir de dados históricos para realizar previsões. |
| **OEE (Eficiência Global do Equipamento)** | Indicador que mede a produtividade industrial com base na disponibilidade, performance e qualidade das máquinas. |
| **Redes Neurais (ANN/CNN/RNN)** | Técnicas de IA que mimetizam o funcionamento do cérebro humano para resolver problemas complexos, como reconhecimento de padrões de vibração ou imagens. |
| **Retrofitting** | Processo de modernização de máquinas antigas através da instalação de sensores e controladores modernos para que possam gerar dados. |
| **ROI (Retorno sobre Investimento)** | Métrica financeira usada para justificar o custo de implementação de novas tecnologias frente aos lucros e economias gerados. |
| **Séries Temporais** | Conjunto de dados coletados sequencialmente ao longo do tempo (como leituras de sensores), essenciais para prever falhas futuras baseadas no histórico. |

### 4.3 Prompts Reutilizáveis (para revisões futuras)

```
1. "Explique de forma resumida a diferença entre manutenção preventiva e preditiva, com um exemplo prático de cada."

2. "Com base nas fontes carregadas, quais tipos de sensores são mais citados para detecção de falha em motores elétricos?"

3. "Crie um quiz de 5 perguntas sobre os principais conceitos de manutenção preditiva baseada em IA, usando apenas o conteúdo das fontes."

```

---

## 📎 Estrutura do Repositório

```
.
├── Notebook
|         ├── Notebook_LM.md      # Link para o Notebook onde foi realizado a pesquisa
├── README.md                     # este arquivo — caderno temático completo
```

---

## 🏷️ Tecnologias e Ferramentas

- [NotebookLM](https://notebooklm.google.com/) — curadoria e interrogação de fontes
- Markdown / GitHub — documentação e portfólio

---

*Projeto desenvolvido para o Bootcamp Bradesco de IA da DIO — [Deweyne Reuel](https://github.com/deweynereuel)*
