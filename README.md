# 🎨 Exercícios Práticos de CSS - Desenvolvimento Web 3

Este repositório contém uma coleção de exercícios práticos de CSS organizados de forma modular e profissional, desenvolvidos para o curso de Desenvolvimento Web 3.

## 📁 Estrutura do Projeto

```
ExercicioPraticoWeb3/
├── css/                          # Arquivos CSS organizados
│   ├── base.css                  # CSS base com reset e variáveis
│   ├── exercise-10.css           # Estilos básicos
│   ├── exercise-11.css           # Formatação de texto
│   ├── exercise-12.css           # Separação HTML/CSS
│   ├── exercise-13.css           # Implementação de fontes
│   ├── exercise-14.css           # Alinhamento de texto
│   ├── exercise-15.css           # Background sólido
│   ├── exercise-16.css           # Background com imagem
│   ├── exercise-17.css           # Background com gradiente
│   └── exercise-18.css           # Background com múltiplas imagens
├── exercises/                    # Arquivos HTML dos exercícios
│   ├── basic-styling-page.html   # Exercício 10
│   ├── text-formatting-page.html # Exercício 11
│   ├── page_01.html              # Exercício 12
│   ├── index.html                # Exercício 13
│   ├── alignment-basic.html      # Exercício 14
│   ├── background-color.html     # Exercício 15
│   ├── background-image.html     # Exercício 16
│   ├── background-gradient.html  # Exercício 17
│   └── background-multiple.html  # Exercício 18
└── README.md                     # Este arquivo
```

## 🎯 Objetivos dos Exercícios

### **Exercício 10: Basic Styling**
**Objetivo:** Estilizar elementos HTML usando arquivo CSS externo.

**Requisitos:**
- ✅ Criar arquivo HTML com título, cabeçalho, parágrafo e lista
- ✅ Usar arquivo CSS externo para estilização
- ✅ Implementar `list-style-type: disc` para lista
- ✅ Aplicar cores, tamanhos de fonte e margens

**Arquivos:** `basic-styling-page.html`, `exercise-10.css`

---

### **Exercício 11: Text Formatting**
**Objetivo:** Utilizar tags para formatação de texto (negrito, itálico, forte).

**Requisitos:**
- ✅ Criar página HTML com formatação de texto
- ✅ Usar tags `<b>`, `<i>` e `<strong>`
- ✅ Estilizar elementos de formatação com CSS
- ✅ Demonstrar diferenças visuais entre as tags

**Arquivos:** `text-formatting-page.html`, `exercise-11.css`

---

### **Exercício 12: Separate HTML and CSS**
**Objetivo:** Separar estilos inline em arquivo CSS externo.

**Requisitos:**
- ✅ Converter estilos inline para classes CSS
- ✅ Criar paleta de cores com elementos `<h3>`
- ✅ Implementar cores: Tomato, Orange, DodgerBlue, MediumSeaGreen, Gray, SlateBlue, Violet, LightGray
- ✅ Adicionar efeitos visuais (sombras, bordas arredondadas)

**Arquivos:** `page_01.html`, `exercise-12.css`

---

### **Exercício 13: Font Implementation**
**Objetivo:** Implementar fontes externas usando Google Fonts.

**Requisitos:**
- ✅ Importar fonte Inter do Google Fonts usando `@import`
- ✅ Aplicar `font-weight: 700` para cabeçalhos
- ✅ Aplicar `font-weight: 400` para parágrafos
- ✅ Configurar fallbacks de fonte

**Arquivos:** `index.html`, `exercise-13.css`

---

### **Exercício 14: Basic Alignment**
**Objetivo:** Aprender propriedades de alinhamento de texto CSS.

**Requisitos:**
- ✅ Implementar `text-align: left`
- ✅ Implementar `text-align: center`
- ✅ Implementar `text-align: right`
- ✅ Criar container estilizado para demonstração

**Arquivos:** `alignment-basic.html`, `exercise-14.css`

---

### **Exercício 15: Solid Color Background**
**Objetivo:** Aplicar cor sólida como fundo da página.

**Requisitos:**
- ✅ Usar `background-color: #3498DB` (azul)
- ✅ Configurar cor do texto como branco
- ✅ Aplicar fonte Arial
- ✅ Adicionar padding de 20px
- ✅ Implementar text-shadow para melhor legibilidade

**Arquivos:** `background-color.html`, `exercise-15.css`

---

### **Exercício 16: Background with Image**
**Objetivo:** Aplicar imagem como fundo da página.

**Requisitos:**
- ✅ Usar `background-image` com URL externa
- ✅ Configurar `background-size: cover`
- ✅ Configurar `background-position: center`
- ✅ Adicionar overlay escuro para melhor contraste
- ✅ Implementar text-shadow

**Arquivos:** `background-image.html`, `exercise-16.css`

---

### **Exercício 17: Gradient Background**
**Objetivo:** Aplicar gradiente como fundo da página.

**Requisitos:**
- ✅ Usar `linear-gradient(to right, #FF5733, #FFC300)`
- ✅ Gradiente de laranja para amarelo
- ✅ Configurar cor do texto como branco
- ✅ Implementar text-shadow

**Arquivos:** `background-gradient.html`, `exercise-17.css`

---

### **Exercício 18: Background with Multiple Images**
**Objetivo:** Aplicar múltiplas imagens como fundo.

**Requisitos:**
- ✅ Usar duas imagens de fundo simultaneamente
- ✅ Configurar `background-size: 60%, 30%`
- ✅ Configurar `background-position: left top, right bottom`
- ✅ Configurar `background-repeat: no-repeat`
- ✅ Adicionar overlay para melhor legibilidade

**Arquivos:** `background-multiple.html`, `exercise-18.css`

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização moderna com:
  - CSS Custom Properties (Variáveis)
  - Flexbox e Grid
  - Gradientes lineares
  - Sombras e bordas arredondadas
  - Media queries (responsividade)
- **Google Fonts** - Tipografia externa

## 🎨 Sistema de Design

### **Paleta de Cores**
```css
--primary-color: #2c3e50      /* Azul escuro */
--secondary-color: #34495e    /* Cinza azulado */
--accent-color: #3498db        /* Azul vibrante */
--text-light: #7f8c8d         /* Cinza claro */
--text-white: #ffffff         /* Branco */
--background-light: #f8f9fa   /* Cinza muito claro */
```

### **Tipografia**
- **Fonte Principal:** Inter (Google Fonts)
- **Fonte Secundária:** Arial, sans-serif
- **Pesos:** 400 (regular), 700 (bold)

### **Espaçamento**
- **XS:** 0.5rem (8px)
- **SM:** 1rem (16px)
- **MD:** 1.5rem (24px)
- **LG:** 2rem (32px)
- **XL:** 3rem (48px)

## 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [url-do-repositorio]
   cd ExercicioPraticoWeb3
   ```

2. **Abra qualquer exercício:**
   - Navegue até a pasta `exercises/`
   - Abra qualquer arquivo `.html` no navegador
   - Ou use um servidor local:
     ```bash
     # Com Python
     python -m http.server 8000
     
     # Com Node.js
     npx serve .
     ```

3. **Acesse no navegador:**
   - `http://localhost:8000/exercises/[nome-do-arquivo].html`

## 📱 Responsividade

Todos os exercícios foram desenvolvidos com foco em responsividade:
- Container com `max-width: 1200px`
- Padding adaptativo
- Tipografia escalável
- Layout flexível

## 🎯 Características Técnicas

### **CSS Modular**
- Arquivo base com reset e variáveis
- CSS específico para cada exercício
- Sem conflitos entre estilos
- Fácil manutenção e escalabilidade

### **HTML Semântico**
- Estrutura semântica adequada
- Títulos descritivos
- Classes específicas para cada exercício
- Acessibilidade básica

### **Performance**
- CSS otimizado
- Imagens externas com fallbacks
- Carregamento eficiente de fontes

## 📚 Conceitos Aprendidos

- ✅ Separação de responsabilidades (HTML/CSS)
- ✅ CSS externo e modular
- ✅ Propriedades de background
- ✅ Tipografia e fontes externas
- ✅ Alinhamento de texto
- ✅ Formatação de texto
- ✅ Variáveis CSS
- ✅ Reset CSS
- ✅ Design responsivo

## 👨‍💻 Autor

Desenvolvido como parte do curso de Desenvolvimento Web 3, demonstrando boas práticas de desenvolvimento front-end com CSS moderno e estrutura organizacional profissional.

---

**📝 Nota:** Este projeto foi desenvolvido seguindo as melhores práticas de desenvolvimento web, com código limpo, modular e bem documentado.
