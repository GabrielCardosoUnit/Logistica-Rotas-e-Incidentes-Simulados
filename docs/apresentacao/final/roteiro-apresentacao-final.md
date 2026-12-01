# Roteiro da apresentação final

Slides: `slides-apresentacao-final.html` (nesta pasta). Abre no navegador: setas ← → trocam de slide, **N** mostra as notas do apresentador e **F** liga a tela cheia. A versão em PDF está em `slides-apresentacao-final.pdf`; para gerá-la de novo depois de editar, abra o HTML e use Imprimir → Salvar como PDF (os slides saem um por página). A fonte editável está em `deck/` (um arquivo por slide e `deck.css` com o estilo comum).

- **Duração-alvo:** cerca de 15 minutos, mais perguntas.
- **Antes de apresentar:** preencher a data na capa, trocar o quadro tracejado do slide 13 por um print da janela, revisar com a equipe o slide “O que aprendemos” e confirmar se o teste de uso com outra equipe já foi feito.

## Tópicos

| Bloco | Slides | Conteúdo |
| --- | --- | --- |
| Abertura | 1–2 | Capa e roteiro |
| 01 · O problema | 3–4 | Objetivo, fluxo em 6 passos, escopo e tecnologias |
| 02 · Arquitetura | 5–7 | Monólito em camadas, por que monólito e uma requisição atravessando as camadas |
| 03 · Domínio e algoritmo | 8–10 | Grafo e critérios (Strategy), Dijkstra na rede de 5 nós, ciclo de incidentes |
| 04 · API, dados e desktop | 11–14 | Endpoints e erros, as duas redes, cliente Swing, arquivos texto e binário |
| 05 · Qualidade | 15–16 | Testes e documentação, matriz dos 20 conteúdos do PEA |
| 06 · Fechamento | 17–19 | Demonstração ao vivo, lições aprendidas e perguntas |

## Checklist da demonstração

- [ ] API rodando: `mvnw.cmd -pl api spring-boot:run` (perfil dev, rede de Aracaju carregada).
- [ ] Desktop aberto a partir da raiz do repositório: `mvnw.cmd -pl desktop compile exec:java`.
- [ ] Plano B: prints ou vídeo curto do fluxo, caso a demo falhe.

---

## Slide 1 · Logística: rotas e incidentes simulados (30 s)

_Projeto de Programação · Tema 3 · Apresentação final_

“Boa tarde. Somos o grupo do tema 3, Logística: rotas e incidentes simulados. Nos próximos minutos vamos mostrar o problema que o sistema resolve, como ele está construído — arquitetura, domínio e algoritmo —, como garantimos a qualidade e, no fim, uma demonstração ao vivo.” Apresentar rapidamente os integrantes e quem fala em cada bloco.

---

## Slide 2 · O que vamos mostrar (20 s)

_Roteiro_

Não ler a lista. “São seis blocos: o problema, a arquitetura, o domínio com o algoritmo, a API com os dados e a tela, a qualidade e, por fim, a demonstração ao vivo.”

---

## Slide 3 · Achar o menor caminho e reagir a bloqueios (1 min)

_01 · O problema_

“O problema é clássico de logística: dado um conjunto de pontos ligados por vias, qual o melhor caminho de A até B? ‘Melhor’ pode ser o mais curto ou o mais rápido, e o usuário escolhe. O diferencial é o que acontece quando surge um incidente: a via é bloqueada e a rota é recalculada sem ela; quando o incidente é encerrado, a via volta.” Deixar claro: não é trânsito real. As coordenadas vêm do OpenStreetMap, mas servem só para desenhar o mapa.

---

## Slide 4 · Java 17 de ponta a ponta, sem serviços pagos (45 s)

_01 · Tecnologias_

“Tudo é Java 17. A API usa Spring Boot 3.5 com Web, Validation e JPA. Em desenvolvimento e nos testes o banco é H2 em memória; na entrega, PostgreSQL subindo com Docker Compose. O cliente é Swing puro, falando com a API por HttpClient. Uma restrição do trabalho: nada de Lombok, então construtores e getters são escritos à mão. E o projeto não depende de nenhum serviço externo ou conta paga.”

---

## Slide 5 · Um cliente, uma API, um banco (1,5 min)

_02 · Arquitetura_

“Este é o desenho do sistema. No centro, tracejado em laranja, está a API: uma única aplicação Spring Boot, um processo, um .jar e um banco. Dentro dela a organização é em camadas: o controller recebe e valida, o service aplica as regras e controla as transações, o model guarda o domínio e o Dijkstra, e o repository cuida da persistência com JPA. DTOs, exceções e leitura de arquivos atravessam as camadas.” “À esquerda, o cliente desktop. É outro módulo Maven e nunca acessa o banco: tudo passa pela API REST, em JSON. À direita, o banco: H2 em memória para desenvolver e testar, PostgreSQL com Docker Compose na entrega.”

---

## Slide 6 · Por que um monólito em camadas (1 min)

_02 · Arquitetura_

“Escolhemos o monólito por três motivos. Consistência: quando bloqueamos uma via, o incidente e a versão da rede mudam na mesma transação. Simplicidade: um comando sobe tudo. E a fronteira que importa, a API REST, já está bem definida no contrato OpenAPI. O custo é que tudo escala junto e uma falha afeta a API inteira; para cinco endpoints e uma equipe, valeu a pena.” Se perguntarem “não era microsserviço?”: “O back-end é um serviço só, que expõe a API. Internamente é monolítico. Separar em vários serviços traria mais custo do que benefício.”

---

## Slide 7 · Uma requisição atravessando as camadas (1 min)

_02 · Arquitetura_

“Para ver as camadas funcionando: um pedido de rota da Rodoviária, P05, até a UNIT, P01. O controller só valida e delega. O service confere se os pontos existem e monta o grafo já sem as vias bloqueadas. O CalculadorRota roda o Dijkstra com o critério escolhido. A rota é gravada e volta como 201: 8,5 km e 14,5 minutos, passando pelo Distrito Industrial.” “Se não houver caminho, não é erro: a resposta é 201 com status SEM_CAMINHO e uma mensagem dizendo quais vias estão bloqueadas.”

---

## Slide 8 · Um grafo e critérios intercambiáveis (1 min)

_03 · Domínio e algoritmo_

“O domínio é um grafo. Ponto é o vértice, Via é a aresta de mão dupla, com distância e tempo sempre positivos, o que o próprio construtor garante. O Grafo é um tipo abstrato de dados: esconde os mapas e expõe operações como adicionar ponto, adicionar via e bloquear via.” “A parte mais importante de orientação a objetos está à direita: o critério de rota é uma interface. A classe abstrata guarda a validação comum, e MenorDistancia e MenorTempo só dizem qual é o peso de uma via. O calculador não sabe qual critério recebeu: isso é polimorfismo. Trocar distância por tempo não muda uma linha do Dijkstra.”

---

## Slide 9 · Dijkstra conferido numa rede de 5 nós (1,5 min)

_03 · Domínio e algoritmo_

“Para ter certeza de que o algoritmo está certo, criamos uma rede pequena, de cinco nós, em que dá para calcular à mão. Por distância, de A até E, o caminho é A, B, D, E, com 11 km. Por tempo, a resposta muda: A, C, E, com 19 minutos, porque a via V5 é longa mas rápida. Se bloquearmos a V3, o caminho por distância passa a ser A, C, D, E, com 12 km. E se bloquearmos V5 e V6, o E fica isolado: a API responde SEM_CAMINHO.” “Esses quatro cenários são testes automatizados. Escolhemos Dijkstra porque os pesos são positivos e a rede é pequena: é exato e fácil de conferir.”

---

## Slide 10 · Incidentes: bloquear, recalcular, desbloquear (1 min)

_03 · Domínio e algoritmo_

“Este é o ciclo completo de um incidente, com a rota real de Aracaju. Da Rodoviária até a UNIT são 8,5 km. Registramos um alagamento simulado na V24: a via é bloqueada e a rota recalculada desvia pelo P03, com 11,7 km. Quando o incidente é encerrado, a via volta e a rota retorna aos 8,5 km.” “O incidente não é apagado, fica no histórico. E cada mudança sobe a versão da rede, que aparece em toda rota: assim dá para saber com que estado da rede ela foi calculada.”

---

## Slide 11 · API REST: 5 endpoints e um formato de erro (1 min)

_04 · API, dados e desktop_

“A API tem cinco endpoints, todos documentados no openapi.yaml com exemplos. Importar a rede, calcular e consultar rotas, bloquear e desbloquear vias.” “Todo erro sai no mesmo formato JSON: o código, o tipo do erro, o campo com problema e uma mensagem que diz como corrigir. Quem gera isso é um único @ControllerAdvice. Até a falha de conexão com o banco é tratada: vira 503, e há teste para isso.”

---

## Slide 12 · Duas redes: coordenadas reais, vias simuladas (1 min)

_04 · API, dados e desktop_

“Trabalhamos com duas redes. A principal é Aracaju: 20 pontos reais, com coordenadas do OpenStreetMap, e 30 vias que a equipe definiu. A distância é a linha reta vezes 1,3 e o tempo sai da velocidade média do tipo de via.” “A segunda é o campus da UNIT, a pé: 13 pontos e 21 caminhos. Como o OpenStreetMap não tem os prédios do campus, coletamos as coordenadas nós mesmos — e até corrigimos uma latitude que veio sem o sinal negativo. Aqui o critério faz diferença de verdade: o caminho mais curto passa por um trecho movimentado, e o mais rápido contorna.”

---

## Slide 13 · Cliente desktop: o mapa no centro (1 min)

_04 · API, dados e desktop_

“O cliente é Swing, e o mapa é o centro da janela. Basta clicar na origem e no destino para a rota ser calculada. Dá para dar zoom, arrastar e usar o teclado.” “Tivemos cuidado com acessibilidade: a rota não é indicada só pela cor — tem traço mais grosso, setas de sentido, números de ordem e legenda. As vias bloqueadas ficam tracejadas.” “Toda chamada à API roda num SwingWorker, fora da thread da interface, então a tela nunca congela. E a GUI nunca acessa o banco.” Trocar o quadro tracejado por um print real antes de apresentar.

---

## Slide 14 · Arquivos texto e binário (45 s)

_04 · API, dados e desktop_

“O trabalho pedia arquivo texto e arquivo binário. Texto aparece duas vezes: na importação da rede, que valida e lista as linhas rejeitadas sem descartar as boas, e na exportação da rota calculada.” “O binário é o config.bin do desktop, gravado com DataOutputStream: versão do formato, critério padrão, última origem, último destino e a URL da API. Ao reabrir a janela, as preferências voltam. Se o arquivo estiver corrompido, a tela avisa e usa os valores padrão.”

---

## Slide 15 · Testes e documentação (1 min)

_05 · Qualidade_

“Sobre qualidade: são 101 testes automatizados. Eles cobrem as regras do Dijkstra, as entradas inválidas, os arquivos — inclusive um config.bin truncado —, a API REST, o banco fora do ar e a própria janela do desktop.” “Todo o código tem Javadoc, e um comando gera a documentação da API e do desktop juntos. O contrato OpenAPI, o dicionário de dados, os diagramas e o relatório final estão no repositório.” Conferir antes: o teste de uso com outra equipe já foi feito? Se sim, citar uma melhoria que veio dele.

---

## Slide 16 · Os 20 conteúdos do PEA no código (45 s)

_05 · Qualidade_

Não ler os 20. “Cada um dos 20 conteúdos da disciplina tem um lugar concreto no código, e quase todos têm um teste que o exercita. A matriz completa, com classe e teste de cada item, está no README. Alguns destaques: herança e polimorfismo nos critérios de rota, exceções com o @ControllerAdvice, arquivo binário no config.bin e a GUI em Swing.” Se o professor pedir um item específico, abrir o README na tabela “Matriz de conteúdos do PEA”.

---

## Slide 17 · Ao vivo: da Rodoviária até a UNIT (3 min)

_06 · Demonstração_

Antes: API rodando (mvnw.cmd -pl api spring-boot:run) e desktop aberto a partir da raiz do repositório (mvnw.cmd -pl desktop compile exec:java). Plano B: prints ou vídeo curto do fluxo. Passos: 1) “A API está no perfil dev, já com a rede de Aracaju.” Importar rede. 2) Clicar na Rodoviária e depois na UNIT. Ler: 8,5 km, 14,5 min, passando por P15. 3) Painel de incidente: V24, Bloquear via. “A via fica tracejada e a rota é recalculada: 11,7 km.” 4) Combo Bloqueada: V24, Desbloquear via. “Volta para 8,5 km.” 5) Exportar CSV e mostrar o arquivo. 6) Fechar e reabrir a janela: “as preferências voltam, lidas do config.bin.” Opcional se sobrar tempo: importar a rede do campus da UNIT e comparar menor distância e menor tempo. Se algo der errado: não depurar ao vivo; dizer “vou mostrar pelos prints” e seguir.

---

## Slide 18 · O que aprendemos (1 min)

_06 · Fechamento_

Ajustar esta lista com a equipe: é um rascunho baseado no histórico do projeto. “O que mais ajudou foi definir o contrato da API logo no começo: assim a API e o desktop puderam avançar ao mesmo tempo. A rede de cinco nós deu segurança para mexer no algoritmo.” “Os desafios foram mais práticos do que teóricos: os prédios do campus não existem no OpenStreetMap, e o PostgreSQL guardava os horários com precisão diferente do Java, o que fazia o POST e o GET da mesma rota não baterem.” “Se continuássemos, o próximo passo natural seria mostrar o histórico de incidentes na tela.”

---

## Slide 19 · Perguntas?

_Obrigado_

Respostas curtas para as perguntas prováveis. Por que Dijkstra e não A*? Rede pequena e pesos positivos: Dijkstra é exato e fácil de conferir à mão. E se não houver caminho? 201 com SEM_CAMINHO e mensagem listando as vias bloqueadas. Por que monólito? Domínio pequeno, transação única, um deploy; a API REST já é a fronteira se for preciso separar. A GUI acessa o banco? Não; usa HttpClient em SwingWorker. Onde estão herança e polimorfismo? CriterioRotaBase com MenorDistancia e MenorTempo; hierarquia de ApiException. Onde estão os arquivos texto e binário? CSV na importação e na exportação; config.bin com DataOutputStream e DataInputStream. Bloquear via já bloqueada? 409. Os dados são reais? As coordenadas sim; vias e pesos são simulados.
