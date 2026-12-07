# Relatório técnico — Portfólio pessoal

**Estudante:** Kauam de Souza Belsi  
**Unidade curricular:** LIMA — Linguagem de Marcação  
**Tecnologias:** HTML5 e CSS3

## Objetivo do projeto

O portfólio tem como objetivo apresentar minha trajetória como estudante de Desenvolvimento de Sistemas, meus interesses, habilidades, objetivos profissionais e projetos desenvolvidos durante meus estudos. O público inclui professores, colegas e pessoas interessadas em conhecer meus trabalhos.

## Organização

O site está dividido em cinco páginas: início, sobre mim, projetos, objetivos profissionais e contato. A navegação principal permite acessar essas páginas. Os projetos apresentam descrições, tecnologias utilizadas, imagens e links para os repositórios no GitHub.

## Recursos CSS utilizados

- **Seletores:** seletores de elemento, classes, seletores agrupados, pseudo-classes como `:hover` e pseudo-elementos como `::before` e `::after`.
- **Cores:** variáveis com valores HEX na paleta principal, uso de `rgb()` no texto, `rgba()` em fundos translúcidos e `currentColor` nas bordas de links.
- **Gradientes:** `linear-gradient()` no fundo geral, no Hero, no rodapé e no botão de impressão.
- **CSS Columns:** `column-count` e `column-gap` na lista de conhecimentos da página Sobre.
- **Transformações 2D:** `translate()` e `scale()` em interações; `rotate()` em um detalhe decorativo do Hero.
- **Transition:** transições suaves nos links, cards, módulos e botão de impressão.
- **Animation:** `@keyframes cursor-pisca` anima o cursor decorativo do prompt no Hero.
- **Border Image:** aplicado ao módulo de destaque de habilidades na página inicial.
- **Múltiplos backgrounds:** duas camadas de fundo no Hero, combinando gradiente radial e linear.
- **Fonte local:** arquivo `fonts/DejaVuSansMono.ttf` configurado com `@font-face` como fonte local de apoio.
- **Impressão:** `@page` define papel A4 e margens; `@media print` oculta navegação e controles, remove efeitos e ajusta o conteúdo para impressão. O botão executa `window.print()`.

## Justificativa visual

A identidade visual utiliza uma paleta escura com tons terrosos, azul acinzentado e laranja. A tipografia monoespaçada e os elementos inspirados em terminal reforçam a relação do portfólio com tecnologia e programação. Os cards, espaçamentos e layouts responsivos foram utilizados para organizar o conteúdo e facilitar a navegação.

## Links

- GitHub: https://github.com/KauamDeSouzaBelsi
- Sistema de Cabeleireiro: https://github.com/KauamDeSouzaBelsi/sistema-de-cabeleireiro
- Consultoria: https://github.com/KauamDeSouzaBelsi/Consultoria
- Mini Sistema Simples: https://github.com/KauamDeSouzaBelsi/miniSistemaSimples

## Observação para a apresentação

Durante a demonstração, vou navegar pelas páginas, abrir os repositórios, mostrar a versão em tela menor e testar o botão de impressão. Também vou explicar onde cada recurso CSS descrito acima aparece no código.
