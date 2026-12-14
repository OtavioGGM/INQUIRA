<div align="center">
  <img width="157" height="157" alt="logo-inquira" src="./logo-inquira.png" />
  <br />
  <img src="https://capsule-render.vercel.app/api?type=transparent&height=200&color=gradient&section=header&reversal=false&text=INQUIRA&textBg=false&fontColor=d9bb5e&fontSize=60&fontAlign=50&fontAlignY=42&rotate=0&stroke=121212&strokeWidth=8&desc=Plataforma+de+Aprendizagem&descSize=20&descAlign=50&descAlignY=66" alt="INQUIRA" />
  <p>Confira o protótipo de apresentação da INQUIRA no <a href="https://otavioggm.github.io/INQUIRA/">GitHub Pages</a>.</p>
</div>

---

# INQUIRA - Protótipo de Apresentação e Simulação

Apresentação interativa desenvolvida para a defesa do TCC, combinando navegação por telas e simulação visual do funcionamento de uma plataforma de aprendizagem.

## O que é

* **INQUIRA**: proposta de plataforma educacional de incentivo ao aprendizado. Combina trilhas, exercícios, jogos educativos, simulados ENEM/vestibular, gamificação (XP, níveis, conquistas, ranking) e assistente de IA.
* **Público-alvo**: estudantes do Ensino Fundamental e Médio, candidatos ao ENEM/vestibular e pessoas interessadas em aprender.
* **Origem**: TCC do Curso Técnico em Desenvolvimento de Sistemas, E.E. Professora Carolina Cintra da Silveira, São Paulo, 2026.
* **Base pedagógica**: • Paulo Freire (aprendizagem ativa e dialógica), David Ausubel (aprendizagem significativa), Eliane da Costa Bruini (ludicidade e jogos) e Kumon Brasil (IA na educação). A gamificação e o design de redes sociais com assistência de Inteligência Artificial têm como propósito o incentivo educativo.

## O que este repositório é (e o que não é)

* **É**: um protótipo visual **apenas front-end**, criado para **apresentação e defesa do TCC**, funcionando como demonstração guiada e simulação de telas
* **Não é**: uma plataforma em produção. Não possui *back-end*, banco de dados, API, autenticação real, IA generativa real nem sistema de pagamento.
* **Tecnologia**: **HTML, CSS e JavaScript puros**, sem *frameworks*, etapa de *build* ou dependências `npm`.

## Como foi construído e apresentado

1. **Levantar**: aplicação de formulário com o público-alvo para mapear necessidades como desmotivação, foco, interesse por jogos e personalização.
2. **Priorizar**: uso da matriz MoSCoW para focar no essencial da demonstração, apoiado por metas SMART, Mapa da Empatia e matriz CSD.
3. **Prototipar**: construção de 9 telas em HTML, CSS e JavaScript puros, exclusivamente no front-end.
4. **Simular**: uso de dados fixos e respostas pré-definidas no código, sem *back-end*, banco de dados, API, login real ou IA real.
5. **Explicar**: exibição de dois balões de apoio em cada tela para diferenciar o que está **simulado no protótipo** do que corresponde à **proposta futura da plataforma**.

Este protótipo **não** coleta dados de usuários, **não** substitui testes com público real e **não** comprova eficácia pedagógica por si só.

## Arquivos do projeto

| Arquivo | Função |
| --- | --- |
| `index.html` | Estrutura da página, moldura do celular com as 9 telas e balões de apoio |
| `style.css` | Estilos gerais, variáveis de cor e fonte, layout responsivo e componentes visuais |
| `script.js` | Navegação entre telas, interações simuladas e textos dos balões (`notes`) |
| `logo-inquira.png` | Logotipo e ícone da INQUIRA |

> A fonte **Comfortaa** é carregada via Google Fonts (requer conexão com a internet; sem internet, aplica fonte `sans-serif` padrão). **Times New Roman** é utilizada como fonte de sistema.

## Layout da página

* **Barra superior (`.topbar`)**: logotipo (`.stage-logo-row`), título e subtítulo da tela ativa (`.stage-header`), setas e pílulas de navegação (`.controls`, `#pillTrack`) e contador de telas (`.stage-note`, `#screenIndex` / `#screenTotal`).
* **Área esquerda (`.stage-left`)**: simulação em formato de celular (`.phone-wrap` > `.phone` > `.phone-screen`), com altura ajustada à janela (`clamp`) para evitar rolagem excessiva na tela principal.
* **Área direita (`.stage-right`)**: dois balões (`#balloonMvp`, `#balloonReal`) para apoio durante a apresentação.
* **Responsividade**: em telas com largura inferior a `1000px`, os blocos passam a empilhar verticalmente.

## Telas simuladas (9)

Cada tela é um elemento `div.screen` identificado por `id`, com apenas uma tela ativa por vez. A lista `screens` em `script.js` define a ordem e o rótulo exibido nas pílulas.

| # | `id` | Rótulo | O que simula |
| --- | --- | --- | --- |
| 1 | `screen-login` | Login | Alterna entre Entrar e Cadastrar; não envia nem persiste dados |
| 2 | `screen-home` | Home | Exibe XP, nível, trilhas e atalhos com dados fixos no HTML |
| 3 | `screen-profile` | Perfil | Mostra estatísticas, conquistas e domínio por matéria com valores fixos |
| 4 | `screen-path` | Trilha | Representa módulos concluídos, atuais e bloqueados por classes CSS |
| 5 | `screen-lesson` | Aula | Exibe área ilustrativa de vídeo e abas Vídeo, Notas e Recursos |
| 6 | `screen-exercises` | Exercícios | Apresenta 3 questões de trigonometria, somando +30 XP por acerto |
| 7 | `screen-exam` | Simulado | Inclui cronômetro regressivo, grade de 16 questões e questão de exemplo |
| 8 | `screen-groups` | Grupos | Simula grupos de estudo (entrar/sair, criar, comentar, curtir, denunciar) apenas em memória |
| 9 | `screen-chat` | Chat IA | Retorna respostas pré-definidas; o texto digitado não é processado por IA |

**Formas de navegar**: pílulas superiores, setas `‹` e `›`, atalhos na tela inicial (`goTo('screen-...')`) e setas do teclado `←` e `→` (desativadas enquanto o usuário digita).

## Funcionamento no `script.js`

* **Controle de telas**: `screens` e `current` gerenciam a ordem e o índice atual; `goTo(id)` troca a tela, atualiza pílula, título e contador, carrega os balões via `renderNotes(id)` e inicializa telas dinâmicas.
* **Navegação**: `prevScreen()` e `nextScreen()` percorrem as telas de forma circular.
* **Login**: `setLoginMode(mode)` alterna entre `'login'` e `'signup'`.
* **Aula**: `lessonTabs` e `setLessonTab(btn, tab)` controlam o conteúdo das abas da aula.
* **Exercícios**: `exQuestions`, `initExercises`, `renderExercise`, `selectExOption` e `exAction` gerenciam as questões e a pontuação (+30 XP por acerto).
* **Simulado**: `initExamGrid()` e `selectExamOption(el)` montam a grade e o cronômetro regressivo (iniciando em `04:58:32`).
* **Grupos**: `grpDefaults()`, `initGroups()` (reinicia o estado a cada abertura), `renderGroups()` e as visualizações `list`, `detail` e `create`, com ações `grpToggleJoin`, `grpSendComment`, `grpLike`, `grpReport` e `grpCreate` (comentários liberados para quem entrou no grupo; entradas escapadas via `grpEsc()`).
* **Chat IA**: `checkChatInput`, `sendChat` (responde com texto pronto após 1100 ms) e `chatQuick('dica' | 'resolucao')`.
* **Balões de apoio**: controlados pelo objeto `notes` e pela função `renderNotes(id)`.

## Balões de apoio e personalização

No `script.js`, o objeto `notes` define os textos exibidos nos dois balões para cada `id` de tela:

```js
'screen-chat': {
  mvp:  {title:'IA simulada', text:'Respostas prontas escritas no código.', tech:['JS','Respostas fixas']},
  real: {title:'IA da INQUIRA', text:'Integração via API com modelo de linguagem.', tech:['API','Modelo de linguagem']}
}

```

* `mvp`: descreve o comportamento simulado neste protótipo.
* `real`: descreve a proposta conceitual para a plataforma completa (nunca deve ser lido como recurso já implementado).
* Os campos `title`, `text` e `tech` (etiquetas) podem ser editados diretamente na tela durante a apresentação, mas essas alterações ficam apenas na memória da sessão e somem ao recarregar. Para torná-las permanentes, edite o objeto `notes` no `script.js`.

## Identidade visual

* **Paleta de cores**: cerca de 60% cinza escuro, 20% amarelo/dourado, 10% branco e 10% em variações harmônicas dessas cores.
* **Tipografia**: **Times New Roman** e **Comfortaa**.
* **Variáveis CSS (`:root` em `style.css`)**: `--ink`, `--gold`, `--gold-soft`, `--gold-deep`, `--paper`, `--success`, `--danger`, `--serif` e `--round`.
* **Logotipo**: configurado por `--logo-url` (e `--logo-url-light-bg` para fundos claros) no `style.css`, aceitando caminho de arquivo ou base64.
* **Estilo dos balões**: o balão do protótipo usa fundo escuro com destaque dourado; o da proposta real usa fundo claro com destaque dourado.

## Escopo: protótipo simulado vs. proposta da plataforma

* **Simulado neste protótipo**: as 9 telas listadas acima, com dados estáticos ou estado temporário em memória.
* **Proposto para a plataforma (não implementado aqui)**: login e contas reais, banco de dados, APIs, IA real, Speed Quiz e outros jogos educativos, tela de Progresso com histórico de atividade, grupos de estudo reais com interação entre usuários reais, chat colaborativo, lista de amigos, biblioteca digital, loja virtual, planos/conteúdo premium, pagamentos, doações, moderação real de denúncias e certificações com instituições parceiras.
