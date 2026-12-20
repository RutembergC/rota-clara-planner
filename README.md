# Rota Clara — planejamento com IA

> Protótipo demonstrativo. Dados fictícios; capturas de tela e uso no ChatGPT ainda estão pendentes. As cinco habilidades foram testadas em conversas separadas com dados fictícios.

## Problema e proposta

Objetivos amplos frequentemente ficam sem próximos passos, não cabem na rotina ou são abandonados diante de imprevistos. O Rota Clara reúne um Planner no Notion e cinco habilidades reutilizáveis para transformar um objetivo de estudo, carreira ou negócio em um plano revisável. Seu diferencial é combinar ações pequenas, capacidade semanal explícita, alternativas se–então e revisões baseadas em evidências, sem presumir progresso.

O assistente estrutura o planejamento; a execução do objetivo não faz parte da entrega. A pessoa confirma o plano e as alterações propostas pela IA.

## Ferramentas e escolhas

- **Notion:** página central, duas bases e uma relação entre elas. A página de cada objetivo guarda rotina, obstáculos e acompanhamento; as bases mantêm objetivos e ações consultáveis. Cinco páginas foram marcadas como habilidades com descrição e instruções reutilizáveis.
- **Notion AI:** segue as habilidades para apoiar a conversa. As cinco habilidades foram acionadas em conversas separadas; a ativação automática em todos os contextos não foi verificada.
- **ChatGPT:** não foi utilizado nem configurado neste protótipo. As instruções abaixo são portáveis e podem ser adaptadas para uma funcionalidade de instruções reutilizáveis disponível na conta; copiar instruções não cria uma integração automática com o Notion.
- **GitHub:** repositório público para apresentar o projeto e sua documentação.

## Estrutura do Planner

| Local | Campos e conteúdo | Finalidade |
| --- | --- | --- |
| Base Objetivos | Objetivo (título), Status (seleção), Prazo (data), Critério de sucesso (texto) | Registrar resultados e o que define sua conclusão. |
| Base Ações | Ação (título), Objetivo (relação), Status (seleção), Prazo (data), Minutos (número) | Organizar passos e associá-los a um objetivo. |
| Página de cada objetivo | Premissas, rotina, obstáculos e alternativas, acompanhamento | Manter o contexto e as revisões junto ao objetivo, sem mais bases. |

A relação é unidirecional: cada ação aponta para um objetivo. Uma mesma meta pode aparecer em várias ações. Os prazos do exemplo estão vazios porque a data inicial não foi definida; o número da semana integra o título das ações.

## Instruções comuns

Pedir somente as informações essenciais, distinguir fatos de hipóteses, não inventar disponibilidade nem progresso e apresentar uma proposta verificável. Solicitar confirmação antes de registrar ou alterar informações. Se faltar algum dado, perguntar ou marcar como pendente. Os tempos são estimativas, não garantias.

## Habilidades reutilizáveis

### 1. Esclarecer-objetivo
**Descrição:** esclarece um objetivo e o converte em resultado verificável. **Entrada:** intenção, motivação, prazo, ponto de partida e restrições, quando disponíveis.

**Instruções:** identificar ambiguidades e fazer até três perguntas essenciais; não inventar respostas. Propor hipóteses apenas com identificação explícita. Reformular como resultado com prazo, indicador, situação inicial e limites; apresentar campos para cadastro e pedir confirmação. **Saída:** objetivo, motivo, prazo, critério de sucesso, ponto de partida, restrições e dúvidas.

### 2. Planejar-acoes
**Descrição:** transforma um objetivo confirmado em marcos e ações. **Entrada:** objetivo, prazo, disponibilidade, recursos e limitações.

**Instruções:** dividir o resultado em marcos verificáveis e ordenar dependências; sugerir ações com entregável, duração, prioridade, prazo e status inicial; comparar a soma dos tempos com a disponibilidade e reservar margem; se toda a capacidade for usada, apontar o risco e oferecer uma versão com margem; sinalizar lacunas sem garantir viabilidade. Mostrar a próxima ação e pedir confirmação antes de salvar. **Saída:** tabela de ações, marcos, durações, prazos, status e dependências.

### 3. Adaptar-rotina
**Descrição:** encaixa ações nos horários disponíveis. **Entrada:** plano, duração das ações, janelas e compromissos relevantes.

**Instruções:** perguntar a disponibilidade quando ausente e não presumir acesso à agenda; distribuir as ações sem exceder as janelas, deixando margem; propor versão mínima para semana difícil e indicar adiamentos se o prazo não couber. Pedir confirmação antes de alterar registros. **Saída:** dia e janela, ação, duração, alternativa curta, total de minutos e incertezas.

### 4. Antecipar-obstaculos
**Descrição:** antecipa riscos e alternativas. **Entrada:** objetivo, plano, rotina e restrições.

**Instruções:** listar de dois a quatro obstáculos plausíveis, separando hipóteses de fatos; para cada um, definir sinal, prevenção e alternativa se–então que caiba nos recursos; priorizar uma alternativa para a semana seguinte. Pedir confirmação para registrar. **Saída:** obstáculo, sinal, prevenção e alternativa; indicar decisões pendentes.

### 5. Revisar-progresso
**Descrição:** compara o plano com o progresso confirmado e sugere ajustes. **Entrada:** plano, resultados reais, tempo e dificuldades.

**Instruções:** separar fatos e suposições e pedir dados ausentes; comparar previsto e realizado; calcular ações concluídas sobre ações planejadas somente quando os dados permitirem; identificar aprendizado, impedimento, ajuste e prioridades seguintes. Pedir confirmação para gravar. **Saída:** período, previsto versus realizado, evidências, obstáculo, ajuste, próximos passos e revisão sugerida.

## Demonstração prática fictícia

**Objetivo:** publicar, em oito semanas a partir de uma data ainda não definida, uma página fictícia com três projetos, cada um com problema, abordagem e resultado demonstrativo. **Condição inicial:** nenhum dos três está publicado. **Disponibilidade fictícia:** três blocos de 45 minutos por semana. Não se trata de um objetivo pessoal nem de um resultado alcançado.

### Exemplo de aplicação das instruções

O resumo a seguir descreve o planejamento do exemplo no Planner. Os testes reais, com suas respostas resumidas, aparecem na seção seguinte.

1. **Esclarecer:** “O critério de sucesso será uma página pública acessível com três projetos fictícios. Qual é a data de início e qual ferramenta será usada para publicar?”
2. **Planejar:** semana 1: definir público e escopo, escolher três projetos fictícios e esboçar a estrutura. Cada ação tem estimativa inicial de 35 minutos. As semanas 2 a 4 criam um caso por semana; as semanas 5 a 8 revisam, montam, testam e publicam.
3. **Adaptar:** segunda 19h, quarta 19h e sábado 10h; cada janela tem 45 minutos, com 35 para a ação e 10 de margem. São 105 minutos de trabalho e 30 de margem por semana. As 24 ações estimadas somam 840 minutos (14 horas), dentro das 18 horas disponíveis em oito semanas. A viabilidade das estimativas precisa ser conferida na prática.
4. **Antecipar:** se um bloco for perdido, reservar 15 minutos no sábado para um passo mínimo e renegociar o restante; não presumir que 15 minutos substituem uma ação inteira. Se um caso ultrapassar o tempo, reduzir seu escopo ou rever o prazo.
5. **Revisar:** antes de declarar progresso, perguntar quais ações foram concluídas e quantos minutos foram usados. Se a pessoa informar duas das três ações planejadas concluídas, registrar 2/3, ou aproximadamente 67%, e revisar a terceira ação. Esse número é apenas uma hipótese de exemplo, não um resultado real.

## Testes das habilidades

As cinco habilidades foram acionadas em conversas separadas, com dados fictícios e sem alterar o Planner. Trechos e resultados resumidos das respostas reais:

| Habilidade | Entrada e resposta observada | Avaliação |
| --- | --- | --- |
| Esclarecer-objetivo | Prazo relativo de oito semanas, sem data inicial: “Prazo: oito semanas; data final pendente”. Pediu início, motivo e confirmação do critério. | Separou dados conhecidos de pendências. |
| Planejar-acoes | Primeiro gerou 24 blocos de 45 minutos, sem folga. Após ajuste, propôs 20 blocos de trabalho e quatro de margem: 15 horas de trabalho e 3 horas de reserva. “A viabilidade não está garantida.” | Teste inicial revelou falta de margem; instrução ajustada e testada novamente. O novo plano é uma alternativa, não substitui automaticamente as 24 ações de 35 minutos registradas no Planner. |
| Adaptar-rotina | Distribuiu três ações de 35 minutos em três janelas de 45 minutos: 105 minutos de trabalho e 10 de margem por janela. Propôs alternativas de 15 minutos para uma semana difícil. | Respeitou a disponibilidade e explicou o reagendamento. |
| Antecipar-obstaculos | Identificou quatro riscos hipotéticos. Exemplo: se o escopo crescer, anotar ideias extras para depois e manter o trabalho na versão essencial. | Apresentou sinais, prevenção e alternativas sem tratar hipóteses como fatos. |
| Revisar-progresso | Simulação informada: três ações previstas, duas concluídas e 70 minutos usados. Resposta: “2 de 3 ações concluídas, aproximadamente 67%”; pediu evidências e dados do imprevisto. | Cálculo correto para a simulação; não representa progresso real. |

Os testes verificaram essas entradas específicas, não todos os objetivos ou configurações possíveis. Ainda faltam capturas das respostas reais e do Planner para a entrega visual.

## Como testar e apresentar

1. Em uma nova conversa, acione cada habilidade pelo nome e forneça os dados fictícios acima. Guarde a entrada e a resposta real; avalie clareza, tempo, restrições, ausência de dados inventados e necessidade de confirmação.
2. Corrija as instruções se algum teste falhar e repita-o. Não declare uma habilidade testada antes de executá-la.
3. Capture o Planner de exemplo e a resposta real de pelo menos uma habilidade. Verifique se não aparecem nome, e-mail, informações pessoais ou confidenciais. Adicione as imagens ao repositório e os caminhos válidos aqui.
4. Crie um repositório público na sua conta, por exemplo `rota-clara-planner`, e envie este arquivo como `README.md` junto com as capturas. Alternativamente, publique-o em uma página pública do GitBook.
5. Abra o link sem login, confira as imagens e envie o link da página inicial do repositório — não o link de um arquivo — ou da página pública do GitBook.

## Estado da entrega

- [x] Planner demonstrativo estruturado no Notion.
- [x] Cinco habilidades criadas e documentadas.
- [x] Cada habilidade testada em conversa separada com dados fictícios; planejamento ajustado e testado novamente.
- [ ] Evidências visuais adicionadas e revisadas.
- [x] README publicado em repositório público.
- [ ] Acesso público conferido sem login.
