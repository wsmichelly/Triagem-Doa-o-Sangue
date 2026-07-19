#  Doe+

> Uma aplicação web interativa desenvolvida para automatizar e otimizar o processo de triagem inicial de potenciais doadores de sangue, aplicando regras clínicas em tempo real.

---

##  O Propósito do Projeto

O **Doe+** nasceu para resolver um problema real nos hemocentros: a triagem presencial demorada que, muitas vezes, descobre que o doador está inapto apenas após ele já ter se deslocado e enfrentado filas. 

Com esta plataforma, o voluntário responde ao questionário em casa e recebe um feedback instantâneo sobre sua aptidão momentânea, poupando tempo do cidadão e otimizando o fluxo de atendimento nos postos de coleta.

##  Funcionalidades em Destaque

Durante o desenvolvimento do projeto, o foco principal foi em criar uma experiência fluida e precisa para o usuário. As principais mecânicas incluem:

* **Validação Biométrica e Bloqueio Preventivo:** O sistema analisa a idade digitada pelo usuário em tempo real. Se ele tiver menos de 16 ou mais de 69 anos, o JavaScript exibe uma mensagem de alerta e desabilita automaticamente os demais campos do formulário para poupar o tempo do usuário.
* **Questionário Inteligente por Gênero:** Dependendo do sexo biológico selecionado no início, o formulário se adapta dinamicamente exibindo perguntas exclusivas para homens ou mulheres (como intervalos de semanas desde a última doação e histórico de parto).
* **Navegação por Etapas (`Smooth Scroll`):** Para não sobrecarregar o usuário com muitas perguntas de uma só vez, o formulário é dividido. A segunda parte só é revelada após o preenchimento correto das informações básicas, movendo a tela suavemente até o questionário.
* **Motor de Triagem Clínica Interativo:** A aplicação avalia instantaneamente as respostas do questionário através de uma árvore de decisão baseada nas regras vigentes, separando impedimentos temporários (como sintomas de gripe e tatuagens recentes) de impedimentos permanentes (como históricos médicos crônicos).

* ##  Tecnologias Utilizadas

O projeto foi desenvolvido utilizando as tecnologias fundamentais da web, prezando por um código limpo, semântico e de alto desempenho:

* **HTML5:** Estruturação semântica do formulário e do modal, utilizando elementos como `<fieldset>`, `<legend>` e inputs específicos para garantir a acessibilidade e organização dos dados.
* **CSS3 (`style.css`):** Design modular e totalmente responsivo. Inclui efeitos modernos como desfoque de fundo (`backdrop-filter: blur`) e animações de transição suave (`@keyframes slideDown`) na abertura dos resultados.
* **JavaScript Puro (`script.js`):** Lógica de programação assíncrona baseada no evento `DOMContentLoaded`, manipulação dinâmica do DOM para exibição de blocos condicionais, validações de inputs em tempo real e gerenciamento do estado da triagem.

* ##  Como Executar o Projeto Localmente

Por se tratar de uma aplicação front-end estática, você não precisa instalar nenhuma ferramenta pesada ou banco de dados para testar o **Doe+**. 

Siga os passos abaixo:

1. **Clone este repositório** para a sua máquina utilizando o terminal:
   ```bash
   git clone https://github.com/wsmichelly/Triagem-Doa-o-Sangue.git
   
*   ##  Autor

Desenvolvido por **Michelly Rodrigues**. Se quiser trocar uma ideia sobre o projeto ou sobre saúde digital, vamos nos conectar!

* **GitHub:** @wsmichelly (https://github.com/wsmichelly)
* **LinkedIn:** Michelly Rodrigues (www.linkedin.com/in/michellyrodrigues)
