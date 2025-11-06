
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Plano de Testes</title>
<style>
body {
  font-family: Arial, sans-serif;
  margin: 40px;
  line-height: 1.6;
  color: #333;
  background-color: #fafafa;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 20px;
  font-size: 14px;
}
th, td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: left;
}
th {
  background-color: #f4f4f4;
  font-weight: bold;
}
h1, h2, h3 {
  color: #0056b3;
}
code {
  background-color: #eee;
  padding: 2px 4px;
  border-radius: 3px;
  font-family: monospace;
}
blockquote {
  background-color: #f0f8ff;
  border-left: 5px solid #0078d7;
  padding: 10px;
  margin: 20px 0;
}
</style>
</head>
<body>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>Plano de testes</title>
  <style>
    html {
      line-height: 1.5;
      font-family: Georgia, serif;
      font-size: 20px;
      color: #1a1a1a;
      background-color: #fdfdfd;
    }
    body {
      margin: 0 auto;
      max-width: 36em;
      padding-left: 50px;
      padding-right: 50px;
      padding-top: 50px;
      padding-bottom: 50px;
      hyphens: auto;
      overflow-wrap: break-word;
      text-rendering: optimizeLegibility;
      font-kerning: normal;
    }
    @media (max-width: 600px) {
      body {
        font-size: 0.9em;
        padding: 1em;
      }
      h1 {
        font-size: 1.8em;
      }
    }
    @media print {
      body {
        background-color: transparent;
        color: black;
        font-size: 12pt;
      }
      p, h2, h3 {
        orphans: 3;
        widows: 3;
      }
      h2, h3, h4 {
        page-break-after: avoid;
      }
    }
    p {
      margin: 1em 0;
    }
    a {
      color: #1a1a1a;
    }
    a:visited {
      color: #1a1a1a;
    }
    img {
      max-width: 100%;
    }
    h1, h2, h3, h4, h5, h6 {
      margin-top: 1.4em;
    }
    h5, h6 {
      font-size: 1em;
      font-style: italic;
    }
    h6 {
      font-weight: normal;
    }
    ol, ul {
      padding-left: 1.7em;
      margin-top: 1em;
    }
    li > ol, li > ul {
      margin-top: 0;
    }
    blockquote {
      margin: 1em 0 1em 1.7em;
      padding-left: 1em;
      border-left: 2px solid #e6e6e6;
      color: #606060;
    }
    code {
      font-family: Menlo, Monaco, 'Lucida Console', Consolas, monospace;
      font-size: 85%;
      margin: 0;
    }
    pre {
      margin: 1em 0;
      overflow: auto;
    }
    pre code {
      padding: 0;
      overflow: visible;
      overflow-wrap: normal;
    }
    .sourceCode {
     background-color: transparent;
     overflow: visible;
    }
    hr {
      background-color: #1a1a1a;
      border: none;
      height: 1px;
      margin: 1em 0;
    }
    table {
      margin: 1em 0;
      border-collapse: collapse;
      width: 100%;
      overflow-x: auto;
      display: block;
      font-variant-numeric: lining-nums tabular-nums;
    }
    table caption {
      margin-bottom: 0.75em;
    }
    tbody {
      margin-top: 0.5em;
      border-top: 1px solid #1a1a1a;
      border-bottom: 1px solid #1a1a1a;
    }
    th {
      border-top: 1px solid #1a1a1a;
      padding: 0.25em 0.5em 0.25em 0.5em;
    }
    td {
      padding: 0.125em 0.5em 0.25em 0.5em;
    }
    header {
      margin-bottom: 4em;
      text-align: center;
    }
    #TOC li {
      list-style: none;
    }
    #TOC ul {
      padding-left: 1.3em;
    }
    #TOC > ul {
      padding-left: 0;
    }
    #TOC a:not(:hover) {
      text-decoration: none;
    }
    code{white-space: pre-wrap;}
    span.smallcaps{font-variant: small-caps;}
    span.underline{text-decoration: underline;}
    div.column{display: inline-block; vertical-align: top; width: 50%;}
    div.hanging-indent{margin-left: 1.5em; text-indent: -1.5em;}
    ul.task-list{list-style: none;}
    .display.math{display: block; text-align: center; margin: 0.5rem auto;}
  </style>
</head>
<body>
<p><strong>Plano e Estratégia</strong></p>
<p><strong>de Testes Adaptada</strong></p>
<p>Baseado na ISO-29119-3.</p>
<p><strong>1. Épico e Estimativa Geral de Esforço em Testes</strong></p>
<ul>
<li><p>Autenticação e autorização de usuários – 4h</p></li>
<li><p>Gestão de professores e alunos – 4h</p></li>
<li><p>Gestão de aulas e atividades – 4h</p></li>
<li><p>Comunicação entre professor e aluno – 3h</p></li>
</ul>
<p><strong>2. User Stories e Estimativa de Esforço em
Testes</strong></p>
<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 62%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr class="header">
<th>Código</th>
<th>Descrição</th>
<th>Esforço</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>US-01</td>
<td>Como professor, quero me registrar para acessar o sistema.</td>
<td>2h</td>
</tr>
<tr class="even">
<td>US-02</td>
<td>Como aluno, quero me registrar para acessar o sistema.</td>
<td>2h</td>
</tr>
<tr class="odd">
<td>US-03</td>
<td>Como usuário, quero fazer login para acessar funcionalidades
protegidas.</td>
<td>1h</td>
</tr>
<tr class="even">
<td>US-04</td>
<td>Como professor, quero criar aulas para meus alunos.</td>
<td>2h</td>
</tr>
<tr class="odd">
<td>US-05</td>
<td>Como professor, quero adicionar atividades nas aulas que criei.</td>
<td>2h</td>
</tr>
<tr class="even">
<td>US-06</td>
<td>Como aluno, quero consultar minhas aulas.</td>
<td>1h</td>
</tr>
<tr class="odd">
<td>US-07</td>
<td>Como usuário, quero enviar mensagens para outro usuário.</td>
<td>2h</td>
</tr>
<tr class="even">
<td>US-08</td>
<td>Como usuário, quero consultar o histórico de mensagens com outro
usuário.</td>
<td>1h</td>
</tr>
</tbody>
</table>
<p><strong>3. Condições de Teste e Camadas</strong></p>
<p><strong>US-01: Como professor, quero me registrar para acessar o
sistema.</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-01</td>
<td>Validar registro de professor com email e senha correto</td>
<td>Registro ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-02</td>
<td>Validar registro de professor com email incorreto</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-03</td>
<td>Validar registro de professor com senha incorreta</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-04</td>
<td>Validar registro de professor com email já cadastrado</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-05</td>
<td>Validar registro de professor com campos obrigatórios vazio</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-06</td>
<td>Validar registro de professor com campos obrigatórios faltando</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-02: Como aluno, quero me registrar para acessar o
sistema.</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-07</td>
<td>Validar registro de aluno com email e senha correto</td>
<td>Registro ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-08</td>
<td>Validar registro de aluno com email incorreto</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-09</td>
<td>Validar registro de aluno com senha incorreta</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-10</td>
<td>Validar registro de aluno com email já cadastrado</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-11</td>
<td>Validar registro de aluno com campos obrigatórios vazio</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-12</td>
<td>Validar registro de aluno com campos obrigatórios faltando</td>
<td>Registro não ok</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-03: Como usuário, quero fazer login para acessar
funcionalidades protegidas.</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-13</td>
<td>Validar login com usuários que existe</td>
<td>Login ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-14</td>
<td>Validar login com usuário que não existe</td>
<td>Login não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-15</td>
<td>Validar login na criação de aula com login com role ‘aluno’</td>
<td>Acesso não permitido</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-16</td>
<td>Validar login com uma role que não existe</td>
<td>Acesso não permitido</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-04: Como professor, quero criar aulas para meus
alunos.<br />
</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-17</td>
<td>Validar criação de aula com login com role ‘professor’</td>
<td>Criação ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-18</td>
<td>Validar criação de aula para aluno que existe</td>
<td>Criação ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-19</td>
<td>Validar criação de aula para aluno que não existe</td>
<td>Criação não ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-20</td>
<td>Validar criação de aula pelo aluno</td>
<td>Ação não permitida</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-05: Como professor, quero adicionar atividades nas aulas
que criei.<br />
</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-21</td>
<td>Validar adição de atividades na aula com login com role ‘aluno’</td>
<td>Não permitido</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-22</td>
<td>Validar adição de atividades na aula com login com role
‘professor’</td>
<td>Adição ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-23</td>
<td>Validar adição de atividades para aluno que não existe</td>
<td>Esse teste não é possível ser realizado</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-24</td>
<td>Validar adição de atividade em aula que não existe</td>
<td>Adição não realizada</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-06: Como aluno, quero consultar minhas aulas.<br />
</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-25</td>
<td>Validar consulta de aulas vinculadas para aluno com o login do
aluno</td>
<td>Consulta ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-26</td>
<td>Validar consulta de aulas vinculadas para aluno com o login de
professor</td>
<td>Consulta não ok</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-27</td>
<td>Validar aluno consultar aula de outro aluno</td>
<td>Esse teste não é possível ser realizado</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-28</td>
<td>Validar consulta de aulas para aluno que ainda nao possui aula
vinculada</td>
<td>Não deve trazer nada</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-07: Como usuário, quero enviar mensagens para outro
usuário.<br />
</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-29</td>
<td>Validar o envio de mensagem para o Aluno com login de professor</td>
<td>Mensagem enviada</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-30</td>
<td>Validar o envio de mensagem para o Professor com login de aluno</td>
<td>Mensagem enviada</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-31</td>
<td>Validar o envio de mensagem para usuário que não existe</td>
<td>Mensagem não enviada</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-32</td>
<td>Validar o envio de mensagem sem texto</td>
<td>Mensagem enviada</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>US-08: Como usuário, quero consultar o histórico de mensagens
com outro usuário.<br />
</strong></p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CT-33</td>
<td>Validar o histórico de mensagens entre aluno e professor</td>
<td>Consulta ok</td>
<td>API</td>
</tr>
<tr class="even">
<td>CT-34</td>
<td>Validar a consulta de mensagens sem estar autenticado</td>
<td>Consulta não permitida</td>
<td>API</td>
</tr>
<tr class="odd">
<td>CT-35</td>
<td>Validar consulta de uma mensagem que não existe</td>
<td>Não retornar nada</td>
<td>API</td>
</tr>
</tbody>
</table>
<p><strong>4. Missões de Teste Exploratório</strong></p>
<ol type="1">
<li><p>Acessar endpoint protegido sem token JWT - OK</p></li>
<li><p>Acessar endpoint protegido com token JWT inválido ou expirado -
OK</p></li>
<li><p>Usar métodos HTTP errados nos endpoints (ex: GET em
/api/professor/register). - OK</p></li>
<li><p>Enviar payloads com tipos de dados errados (ex: string em vez de
integer) - OK</p></li>
<li><p>Tentar acessar endpoints com usuário de role diferente do
esperado (ex: aluno em endpoint de professor) - OK</p></li>
</ol>
<p><strong>5. Testes Não-Funcionais</strong></p>
<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 46%" />
<col style="width: 28%" />
</colgroup>
<thead>
<tr class="header">
<th>Tipo</th>
<th>Teste</th>
<th>Resultado Esperado</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Teste de limites</td>
<td>Enviar payloads muito grandes ou muitos registros para verificar
tratamento de limites.</td>
<td>Essa validação não foi implementada pela IA</td>
</tr>
<tr class="even">
<td>Teste de desempenho</td>
<td>Avaliar tempo de resposta dos endpoints sob carga (muitos usuários
simultâneos).</td>
<td></td>
</tr>
<tr class="odd">
<td>Teste de escalabilidade</td>
<td>Verificar comportamento da API com aumento progressivo de dados e
requisições.</td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>6. Automação de Testes</strong></p>
<p>Definir aqui.</p>
<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 40%" />
<col style="width: 26%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Condição</th>
<th>Resultado Esperado</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>7. Mapeamento dos Dados de Teste</strong></p>
<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 34%" />
<col style="width: 24%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th>Dado</th>
<th>Tipo</th>
<th>Responsável</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>8. Defeitos Conhecidos</strong></p>
<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 67%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th>ID</th>
<th>Defeito</th>
<th>Camada</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
</body>
</html>

</body>
</html>
