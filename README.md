<h1 align="center">Alloy</h1>
<p align="center"><i>Um Mundo de Possibilidades</i></p>

<p align="center">
  <img src="img/Banner%20Alloy.jpg" alt="Banner da Alloy" width="100%">
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Alloy/"><b>🔗 Ver o site no ar</b></a>
</p>

---

## 📌 Sobre o projeto

A **Alloy** é uma empresa fictícia de criação de sites e identidade digital para pequenos empreendedores. Ela foi criada como **TCC do Técnico em Informática** (Educandário Santa Rita de Cássia, 2020) por um grupo de quatro alunos do 2º e 3º ano do Ensino Médio.

A ideia era simular uma empresa de verdade, com missão, serviços, planos de preço e portfólio de clientes. Este repositório guarda o **site institucional** da Alloy, uma landing page de uma página só, com estas seções:

- Sobre a empresa, missão, visão e valores
- Serviços oferecidos
- Sites criados pela empresa (os três clientes fictícios do projeto)
- Planos de preço
- Contato

> ⚠️ **Projeto de 2020, mantido como registro.** Foi um dos primeiros sites que eu fiz. O código foi preservado como estava na entrega do TCC para mostrar o ponto de partida da minha evolução.

## 🛠️ Tecnologias

- HTML5 e CSS3
- [Bootstrap 3](https://getbootstrap.com/docs/3.4/) (grid, navbar responsiva e componentes)
- jQuery (rolagem suave e animação das seções ao rolar a página)
- Font Awesome e Glyphicons (ícones)

O layout partiu do template *Company* da [W3Schools](https://www.w3schools.com/bootstrap/bootstrap_theme_company.asp) e foi adaptado com a identidade visual, o conteúdo e as seções da Alloy.

## 👤 Minha participação

Eu fiquei com a **programação** do site, ao lado do Gustavo Henrique:

- Adaptação do template para a estrutura e o conteúdo da Alloy
- Estilização com a paleta roxa da marca (`css/estilo.css`)
- Seções de serviços, portfólio de clientes, planos de preço e contato
- Navegação com rolagem suave e animações de entrada com jQuery

## 💭 O que eu faria diferente hoje

Olhando para este código alguns anos depois, eu mudaria:

- **Sem framework pesado:** trocaria o Bootstrap 3 e o jQuery por CSS moderno (Flexbox/Grid) e JavaScript puro (`IntersectionObserver` para as animações, `scroll-behavior: smooth` para a rolagem).
- **Responsividade de verdade:** o banner tem largura fixa e estoura em telas pequenas. Hoje eu usaria imagens fluidas e pensaria primeiro no celular (*mobile-first*).
- **HTML semântico e acessível:** usar `<header>`, `<section>` e `<footer>` em vez de `<div>` e `<center>`, colocar `alt` em todas as imagens e manter a hierarquia certa de títulos.
- **Organização dos arquivos:** nomes sem espaços, remoção de arquivos e CSS que não são usados e imagens otimizadas.
- **Botões funcionais:** os botões "Assinar" levariam para um formulário de contato de verdade.

## 👥 Equipe

| Integrante | Função |
|---|---|
| Emyle Nogueira | Documentação |
| Gustavo Henrique | Programação |
| Luccas Alberto | Programação |
| Marco Aurélio | Design |

## ▶️ Como rodar localmente

Não precisa instalar nada:

```bash
git clone https://github.com/luccas03x/Alloy.git
cd Alloy
# abra o index.html no navegador
```
