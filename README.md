<h1 align="center">Olá, eu sou o Pablo Murilo 👋</h1>

<p align="center">
  Desenvolvedor full stack em formação · Análise e Desenvolvimento de Sistemas no <b>IFRN – Campus Pau dos Ferros</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white" />
  <img src="https://img.shields.io/badge/Fastify-202020?style=for-the-badge&logo=fastify&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
</p>

---

## 🚗 Raiji — caronas e encomendas no interior

App de **caronas e envio de encomendas** entre cidades: passageiros pedem carona, motoristas aproveitam a viagem para levar pacotes, e empresas publicam fretes. Está no ar na AWS e roda no navegador e no **Android**, com a versão **iOS** em preparação.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📱 <a href="https://github.com/RAIJI-SYSTEM/FRONT-PWA">Raiji App (front-end)</a></h3>
      <p>Aplicativo em <b>Next.js 16 + React 19 + MUI</b>, empacotado com <b>Capacitor</b> para Android e iOS.</p>
      <ul>
        <li>Mapas, rotas e busca de endereços com <b>Mapbox</b></li>
        <li>Pagamentos com <b>Stripe</b> e notificações push (<b>Firebase</b>)</li>
        <li>Login com <b>Keycloak</b> (e-mail ou Google)</li>
        <li>Testes de unidade, E2E com <b>Playwright</b>, mutação (<b>Stryker</b>) e carga (<b>Locust</b>)</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000?logo=nextdotjs" />
        <img src="https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white" />
        <img src="https://img.shields.io/badge/Mapbox-000?logo=mapbox" />
        <img src="https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>💬 <a href="https://github.com/RAIJI-SYSTEM/MESSAGE-SERVICE">Raiji Chat (message service)</a></h3>
      <p>Microsserviço de mensagens em <b>Bun + Fastify + TypeScript</b>.</p>
      <ul>
        <li>Conversas diretas e grupos criados sozinhos a cada carona</li>
        <li>Eventos do sistema via <b>RabbitMQ</b> (com fila de erros e reprocessamento)</li>
        <li><b>MongoDB</b> e anexos em armazenamento <b>S3</b></li>
        <li>Autenticação por JWT do Keycloak e testes de escalabilidade (1 × N instâncias)</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Bun-000?logo=bun" />
        <img src="https://img.shields.io/badge/Fastify-202020?logo=fastify" />
        <img src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white" />
        <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Arquitetura: front Next.js → gateway <b>Kong</b> → monólito <b>Java/Spring</b> (PostgreSQL + PostGIS) e chat <b>Bun</b>, com <b>Keycloak</b> e <b>RabbitMQ</b>, em Docker na <b>AWS</b>.</sub>
</p>

---

## 🪸 Outros projetos

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PabloMuris/next-js-coral-portfolio">Recife Científico</a></h3>
      <p>Sistema de inscrições e envio de artigos para um simpósio sobre <b>branqueamento de corais</b>, com um recife animado em CSS/SVG que perde a cor em loop.</p>
      <ul>
        <li>Next.js (App Router) + TypeScript + Tailwind</li>
        <li>Login com senha criptografada e sessão JWT</li>
        <li>Painel do participante e do administrador, Server Actions, Route Handlers e Middleware</li>
      </ul>
      <p>🔗 <a href="https://next-js-coral-portfolio.vercel.app"><b>Ver online</b></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PabloMuris/desafios-nadic-frontend">Desafios Front-end (NADIC)</a></h3>
      <p>Série de desafios de front-end, do HTML/CSS ao Next.js:</p>
      <ul>
        <li><b>Landing page</b> de evento de games com contagem regressiva, carrossel de jogos e troféus animados</li>
        <li>A mesma página em <b>React + Vite</b>, com formulário de inscrição validado e Context API</li>
        <li><b>Evento científico</b> em Next.js com autenticação e painéis</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📫 Contato

<p>
  <a href="https://github.com/PabloMuris"><img src="https://img.shields.io/badge/GitHub-PabloMuris-181717?style=for-the-badge&logo=github" /></a>
</p>
