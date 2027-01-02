Do plano de ensino à videoaula

Desenvolvimento de software e pesquisa em inteligência artificial para a educação médica

Como transformar materiais de ensino e literatura científica extensa em uma videoaula que ajude o estudante a compreender um mecanismo, explicar por que ele ocorre e reconhecer em quais condições aquela explicação se aplica?

Essa pergunta orienta o desenvolvimento de um sistema automatizado que parte de um material de entrada — como slides de aula, plano de ensino ou objetivos pedagógicos — para produzir roteiros de estudo e videoaulas narradas com sustentação científica rastreável. O software integra todas as etapas de produção em uma arquitetura híbrida, combinando mecanismos determinísticos e inteligência artificial local. Seu primeiro campo de aplicação é a graduação em Medicina.
O que orienta o projeto

O rigor científico vale tanto para o conteúdo ensinado quanto para a forma de ensinar. Uma explicação pode estar factualmente correta e, ainda assim, deixar o estudante sem entender como um conceito se conecta ao seguinte. Por isso, o sistema avalia cada aula sob duas perguntas: o que sustenta cientificamente cada afirmação? E que razões pedagógicas indicam que essa apresentação favorece a compreensão?

A concepção pedagógica apoia-se em princípios da aprendizagem significativa, da teoria da carga cognitiva e da aprendizagem multimídia, mirando a autonomia intelectual do estudante. Traduzir ciência para uma linguagem acessível não significa empobrecer o vocabulário: a aula organiza os conceitos em progressão lógica, explicita fundamentos necessários e preserva a nomenclatura técnica real — estruturas, vias, enzimas, escores e fármacos — para que o aluno reconheça esses termos na literatura e na prática médica.

Dois compromissos arquiteturais complementam essa base:

    Generalização real: o mesmo mecanismo deve atender a diferentes disciplinas, temas e formatos de entrada, sem depender de ajustes manuais específicos para cada aula.

    Reconhecimento de limitações: quando o tema não está coberto por uma biblioteca compatível, quando faltam evidências suficientes ou quando há falha de leitura na entrada, o sistema não preenche lacunas com suposições — ele bloqueia a produção e informa o motivo.

Três etapas, um compromisso com o significado

Considere uma situação comum em Medicina: o efeito de uma intervenção depende de uma condição clínica específica. O desafio é preservar essa condição desde a leitura da fonte até o momento em que o estudante ouve a explicação e observa a imagem.
1. Ingestão e sustentação · Do escopo à base documental

O material de entrada delimita o escopo e os objetivos pedagógicos — estejam eles em texto, tabelas, gráficos, diagramas ou casos clínicos. A sustentação científica, porém, prevalece a partir de livros-texto consolidados, diretrizes clínicas e literatura científica verificada, considerando nível de evidência, qualidade metodológica e aplicabilidade clínica — não apenas a data de publicação. O sistema mantém vínculo rastreável entre cada afirmação e sua fonte, distingue defasagem temporal de controvérsia científica real e verifica a cobertura final diretamente contra a entrada original.

No exemplo, é preciso recuperar não apenas o efeito da intervenção, mas a passagem que delimita em quais condições ele foi observado e com qual força de evidência.
2. Roteiro · Da evidência à compreensão

O roteiro reorganiza os conceitos em uma unidade pedagógica coerente, conectando conhecimentos prévios, relações causais e aplicações clínicas, sem fragmentação nem redundâncias. Quando há divergência científica relevante, o roteiro expõe as posições e os limites das evidências em vez de forçar um consenso artificial.

Aqui, a pergunta passa a ser: por que aquela condição muda o efeito da intervenção? Uma boa explicação ajuda o estudante a compreender o mecanismo e a prever o que mudaria se a condição fosse outra.
3. Videoaula · Do raciocínio à experiência audiovisual

Narração, texto em tela, figuras e diagramas trabalham em sincronia para reduzir sobrecarga cognitiva e direcionar a atenção do estudante para as relações científicas relevantes.

No exemplo, um gráfico simplificado pode sugerir que o efeito ocorre sempre, mesmo quando a narração explica a restrição. A coerência entre o que se vê e o que se ouve faz parte da precisão científica da aula.
Automação e o papel do professor

A pipeline é concebida para operar de forma integralmente automatizada: quando uma revisão identifica problemas científicos ou pedagógicos, corrige-se o mecanismo generalizável — nunca a aula isolada por edição manual.

Isso não substitui o docente; reposiciona seu papel. Cabe ao professor definir os objetivos de aprendizagem, orientar a curadoria das bibliotecas de referência e exercer a decisão acadêmica de aprovar e liberar o material para uso educacional. A aula fornece subsídios para a formação médica, sem pretender substituir a prática clínica, o diálogo docente ou a formação continuada.
Estágio de desenvolvimento

Uma produção piloto percorreu todas as etapas da pipeline e resultou em uma videoaula de aproximadamente 63 minutos. A fase atual concentra-se na revisão científica e pedagógica do roteiro e no refinamento dos mecanismos de verificação a partir dos problemas observados.

O piloto demonstrou a viabilidade técnica do fluxo ponta a ponta em uma aula. A próxima etapa envolve validação empírica em entradas variadas de diferentes disciplinas — verificando generalização, prevenção de regressões e, posteriormente, o impacto real sobre a compreensão, a retenção e a aplicação do conhecimento pelos estudantes.

Essa versão funciona bem tanto para uma página institucional/portfólio quanto para apresentar o projeto a professores de Medicina ou bancas de pesquisa. Se o destino final for um público bem específico (como edital de fomento, README técnico ou apresentação para coordenação de curso), vale calibrar o peso entre a parte de engenharia e a parte educacional.

## Autoria e propriedade intelectual

**Como idealizador deste projeto, declaro que a concepção aqui apresentada é de minha autoria.** Reservo todos os direitos que me cabem sobre as criações originais desenvolvidas no âmbito do projeto, nos termos da legislação aplicável.

Este repositório tem finalidade de apresentação pública. O código-fonte, a documentação técnica interna e o conhecimento confidencial desenvolvido no projeto permanecem privados. A divulgação desta apresentação não concede licença de uso, reprodução, adaptação ou distribuição dos materiais protegidos, ressalvadas as hipóteses permitidas por lei. Os direitos de terceiros permanecem com seus respectivos titulares.

**Qualquer violação dos direitos de propriedade intelectual do projeto ou apropriação ilícita de informações confidenciais será levada às instâncias competentes para a adoção das medidas legais cabíveis.**
