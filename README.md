# 🎨 Laboratório de Sombras CSS (CSS Shadow Lab)

Uma aplicação web interativa e educacional projetada para ensinar, visualizar e gerar códigos de sombras em CSS (`box-shadow` e `text-shadow`). 

Ideal para estudantes de desenvolvimento web que desejam entender a anatomia das sombras e para desenvolvedores que precisam de uma ferramenta rápida para gerar estilos de UI.

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## 🚀 Funcionalidades

- **🔬 Playground Interativo:** Ajuste em tempo real os eixos X e Y, desfoque (blur), expansão (spread), opacidade e cor da sombra.
- **🔄 Modo Inset:** Alternância rápida para criar sombras internas (ideais para botões pressionados ou inputs).
- **💻 Gerador de Código:** O CSS gerado é exibido em tempo real, pronto para ser copiado e colado no seu projeto.
- **🎯 Desafios Práticos:** Cards com exemplos do mundo real (Material Design, Modais, Efeito Retro) que aplicam a sombra no playground ao serem clicados.
- **✨ Galeria de Técnicas Avançadas:** Exemplos visuais de sombras em camadas, efeito neon e text-shadow 3D.
- **💡 Dicas Profissionais:** Boas práticas de UI/UX e performance ao trabalhar com sombras.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi construído sem dependências externas (Vanilla), utilizando apenas:

* **HTML5:** Estrutura semântica da página.
* **CSS3:** 
  * CSS Grid e Flexbox para layout responsivo.
  * Custom Properties (Variáveis CSS) para temas.
  * Gradientes e transições suaves.
* **JavaScript (ES6+):** 
  * Manipulação do DOM.
  * Event Listeners para interatividade.
  * Conversão de cores Hexadecimal para RGBA.

---

## 📖 Conceitos de CSS Abordados

Esta atividade foi desenhada para fixar os seguintes conceitos:

1. **Sintaxe do `box-shadow`:** `offset-x | offset-y | blur-radius | spread-radius | color | inset`
2. **Transparência:** Por que usar `rgba()` ou `hsla()` em vez de cores sólidas para sombras realistas.
3. **Múltiplas Sombras:** Como separar sombras por vírgula para criar efeitos complexos (como o neon ou camadas suaves).
4. **`box-shadow` vs `filter: drop-shadow()`:** Entendendo quando usar cada um (dica abordada na seção de dicas).
5. **`text-shadow`:** Aplicação de sombras tipográficas.

---

## 💻 Como Executar o Projeto

Não é necessária nenhuma instalação ou configuração de ambiente (como Node.js ou React).

1. Clone este repositório ou baixe o arquivo `index.html`.
2. Abra o arquivo `index.html` diretamente no seu navegador preferido (Chrome, Firefox, Edge, etc.).
3. *(Opcional)* Se usar o VS Code, você pode usar a extensão **Live Server** para abrir o projeto.

---

## 🧠 Desafio Final para o Aluno

Na parte inferior da página, há um **Desafio Final**. O objetivo é usar o conhecimento adquirido para criar um botão com efeito 3D "apertável" (Neumorfismo ou botão físico clássico), utilizando a transição entre `box-shadow` normal e `inset` no estado `:hover` ou `:active`.

---

## 🔮 Ideias para Melhorias Futuras (Contribuições)

Se você quiser treinar ainda mais seu JavaScript e CSS, tente implementar estas melhorias no projeto:

- [ ] **Botão "Copiar":** Adicionar um botão ao lado do código gerado para copiar o CSS para a área de transferência com um clique.
- [ ] **Dark Mode:** Criar um toggle que mude as variáveis CSS do `:root` para um tema escuro.
- [ ] **Salvar Presets:** Usar o `localStorage` do navegador para salvar as sombras favoritas criadas pelo usuário.
- [ ] **Formas Diferentes:** Permitir que o usuário mude o `border-radius` do alvo (círculo, oval, quadrado) para ver como a sombra se comporta.
- [ ] **Comparador:** Adicionar uma opção para testar `filter: drop-shadow()` lado a lado com `box-shadow` em uma imagem PNG transparente.

---

## 📄 Licença

Este projeto é de código aberto e livre para uso educacional e comercial. Sinta-se à vontade para estudar, modificar e distribuir.
