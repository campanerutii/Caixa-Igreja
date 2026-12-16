<div align="center">

  <h1>💰 Caixa Igreja</h1>
  <h3>Sistema de gerenciamento de vendas e controle de caixa</h3>

  <p>
    Uma aplicação web para organizar vendas, pagamentos e movimentações financeiras em eventos.
  </p>

  <p>
    <a href="https://campanerutii.github.io/Caixa-Igreja/">
      <img src="https://img.shields.io/badge/ACESSAR%20SISTEMA-1769E0?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Acessar sistema">
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  </p>

</div>

---

<h2>📌 Sobre o projeto</h2>

<p>
  O <strong>Caixa Igreja</strong> é um sistema web desenvolvido para auxiliar no gerenciamento de vendas e no controle financeiro de eventos realizados em igrejas.
</p>

<p>
  A aplicação reúne em uma única interface recursos para registrar pedidos, administrar produtos, acompanhar pagamentos e consultar movimentações do caixa. A proposta é tornar o atendimento mais organizado e facilitar o acompanhamento dos valores recebidos e das saídas registradas.
</p>

<p>
  O sistema foi construído com HTML, CSS e JavaScript, sem necessidade de instalação de ferramentas ou serviços de backend para sua execução.
</p>

<h2>✨ Funcionalidades</h2>

<table>
  <tr>
    <td width="50%">
      <h3>🛒 Vendas e pedidos</h3>
      <ul>
        <li>Catálogo de produtos.</li>
        <li>Adição e remoção de itens do pedido.</li>
        <li>Controle de quantidades.</li>
        <li>Cálculo automático do total.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>💳 Formas de pagamento</h3>
      <ul>
        <li>Débito e crédito.</li>
        <li>Pix e dinheiro.</li>
        <li>Divisão do pagamento entre formas diferentes.</li>
        <li>Cálculo de valor recebido e troco.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      <h3>📊 Histórico e relatórios</h3>
      <ul>
        <li>Consulta de vendas registradas.</li>
        <li>Resumo de valores por forma de pagamento.</li>
        <li>Saldo líquido considerando movimentações.</li>
        <li>Visualização de movimentações do caixa.</li>
      </ul>
    </td>
    <td>
      <h3>↩️ Movimentações</h3>
      <ul>
        <li>Registro de devoluções.</li>
        <li>Registro de saídas de caixa.</li>
        <li>Cancelamento de movimentações.</li>
        <li>Atualização dos totais financeiros.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>📦 Produtos e armazenamento</h3>
      <ul>
        <li>Gerenciamento do catálogo de produtos.</li>
        <li>Persistência de informações utilizando localStorage.</li>
        <li>Exportação de backup dos dados em JSON.</li>
        <li>Exportação de registros em CSV.</li>
      </ul>
    </td>
  </tr>
</table>

<h2>🛠️ Tecnologias utilizadas</h2>

<table>
  <thead>
    <tr>
      <th>Tecnologia</th>
      <th>Aplicação</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>HTML5</strong></td>
      <td>Estrutura e organização da interface.</td>
    </tr>
    <tr>
      <td><strong>CSS3</strong></td>
      <td>Estilização e apresentação visual do sistema.</td>
    </tr>
    <tr>
      <td><strong>JavaScript</strong></td>
      <td>Lógica das vendas, cálculos, formulários e interações.</td>
    </tr>
    <tr>
      <td><strong>LocalStorage</strong></td>
      <td>Armazenamento local dos dados no navegador.</td>
    </tr>
    <tr>
      <td><strong>JSON</strong></td>
      <td>Formato utilizado para exportação e backup dos registros.</td>
    </tr>
    <tr>
      <td><strong>CSV</strong></td>
      <td>Exportação de dados para análise em planilhas.</td>
    </tr>
  </tbody>
</table>

<h2>⚙️ Como funciona</h2>

<ol>
  <li>Os produtos são apresentados no catálogo do sistema.</li>
  <li>O operador adiciona os itens desejados ao pedido.</li>
  <li>O sistema calcula automaticamente o valor total.</li>
  <li>O pagamento pode ser registrado em uma ou mais formas.</li>
  <li>Após a confirmação, a venda é salva no histórico.</li>
  <li>As movimentações podem ser consultadas e exportadas para acompanhamento.</li>
</ol>

<h2>🚀 Acessar o projeto</h2>

<p>
  <strong>Aplicação publicada:</strong>
  <a href="https://campanerutii.github.io/Caixa-Igreja/">Caixa Igreja — GitHub Pages</a>
</p>

<p>
  O sistema pode ser acessado diretamente pelo navegador, sem instalação.
</p>

<h2>💻 Executar localmente</h2>

<p><strong>1. Clone o repositório:</strong></p>

<pre>git clone https://github.com/campanerutii/Caixa-Igreja.git</pre>

<p><strong>2. Entre na pasta:</strong></p>

<pre>cd Caixa-Igreja</pre>

<p><strong>3. Abra o arquivo <code>index.html</code> no navegador.</strong></p>

<p>
  Também é possível utilizar o Live Server no Visual Studio Code para executar o projeto durante o desenvolvimento.
</p>

<h2>💾 Armazenamento e observações</h2>

<p>
  Os registros são armazenados localmente no navegador por meio do <code>localStorage</code>. Isso permite manter os dados entre sessões no mesmo navegador, mas não oferece sincronização automática entre diferentes dispositivos ou navegadores.
</p>

<p>
  Recomenda-se utilizar a funcionalidade de exportação de backup JSON para guardar uma cópia dos registros.
</p>

<h2>📚 Objetivo do projeto</h2>

<p>
  O projeto demonstra a aplicação prática de conceitos de desenvolvimento web na criação de uma ferramenta para uma necessidade real: organizar operações de venda e acompanhar movimentações financeiras em eventos.
</p>

<p>
  Durante o desenvolvimento, foram trabalhados conceitos de manipulação do DOM, lógica de programação, validação de dados, armazenamento no navegador, cálculos financeiros e exportação de arquivos.
</p>

<hr>

<div align="center">
  <h3>💙 Caixa Igreja</h3>
  <p>Organização, praticidade e tecnologia a serviço da comunidade.</p>
  <p>
    Desenvolvido por
    <a href="https://github.com/campanerutii">Pedro Campaneruti</a>
  </p>
</div>
path.write_text(readme, encoding="utf-8")
print(f"Arquivo criado: {path}")
