# Valeu Natalina! 🎄

Projeto desenvolvido na **Trilha 02 - HTML, CSS #08 - Fase 04** do programa **Jornada Dev** da **Lab365/Senai**.

Este projeto temático natalino foi criado para demonstrar e aplicar conceitos fundamentais de CSS, abordando os temas 44-48 da trilha de aprendizado.

## 📚 Conceitos Abordados

### 44. Unidade Percentual (%)
A unidade percentual é utilizada para criar layouts responsivos e relativos ao elemento pai. No projeto, é aplicada no container interno:

```css
.container {
    width: 100%;
    height: 100%;
}
```

Isso faz com que o container ocupe 100% da largura e altura do elemento pai (`main`), criando uma relação proporcional e responsiva.

### 45-46. Imagens de Background (01 e 02)
O projeto demonstra o uso de imagens de fundo através da propriedade `background-image` e suas configurações:

```css
main {
    background-image: url("...");
    background-size: contain;
}
```

- **`background-image`**: Define a imagem de fundo
- **`background-size: contain`**: Ajusta a imagem para caber completamente dentro do elemento, mantendo suas proporções
- Outras propriedades como `background-position` e `background-repeat` também podem ser utilizadas

### 47. Margens Colapsadas e Containers
O conceito de containers e o comportamento de margens colapsadas são demonstrados através da estrutura:

- O elemento `main` atua como container principal com dimensões fixas
- O `.container` interno utiliza unidades percentuais para se adaptar ao container pai
- As margens são aplicadas estrategicamente para centralizar o conteúdo (`margin: 64px auto`)

### 48. Importação de CSS
A importação de arquivos CSS é realizada através da regra `@import`:

```css
@import url("./variables.css");
```

Isso permite modularizar o código CSS, separando variáveis e estilos em arquivos diferentes, facilitando a manutenção e organização do projeto.

## 🎨 Extra: Fontes Externas do Google Fonts

Como conteúdo adicional, o projeto demonstra como adicionar fontes externas do Google Fonts:

1. **Preconexão** (para melhor performance):
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

2. **Importação da fonte**:
```html
<link href="https://fonts.googleapis.com/css2?family=Mountains+of+Christmas:wght@400;700&display=swap" rel="stylesheet">
```

3. **Aplicação no CSS**:
```css
h1 {
    font-family: 'Mountains of Christmas', serif;
}
```

A fonte escolhida foi **"Mountains of Christmas"**, que combina perfeitamente com o tema natalino do projeto.

## 🎯 Estrutura do Projeto

```
t2a8-tamanho-relativo-bg-img-imports/
├── index.html          # Estrutura HTML principal
├── styles/
│   ├── main.css        # Estilos principais e importação
│   └── variables.css   # Variáveis CSS (cores)
└── README.md          # Este arquivo
```

## 🚀 Como Visualizar

1. Abra o arquivo `index.html` em seu navegador
2. O projeto exibirá uma página natalina com:
   - Fundo gradiente vermelho
   - Container centralizado com imagem de fundo natalina
   - Texto estilizado com fonte temática
   - Efeito de sobreposição com transparência

## 🎓 Objetivos de Aprendizado

- Compreender o uso de unidades percentuais para layouts responsivos
- Aprender a trabalhar com imagens de background e suas propriedades
- Entender o comportamento de containers e margens
- Dominar a importação e organização de arquivos CSS
- Aplicar fontes externas do Google Fonts em projetos

## 📝 Observações

Este projeto faz parte do programa de aprendizado da **Lab365/Senai** e foi desenvolvido com foco educacional para demonstrar os conceitos abordados na aula.

---

**Desenvolvido na Jornada Dev - Lab365/Senai** 🎓

