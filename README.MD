# 🌌 Efeito Parallax

Um projeto elegante demonstrando o efeito parallax moderno usando HTML5 e CSS3 puro.

## ✨ Sobre o Projeto

Este repositório apresenta uma implementação sofisticada de efeito parallax para páginas web, utilizando apenas tecnologias nativas (`index.html` e `styles.css`). Perfeito para desenvolvedores que desejam aprender sobre técnicas avançadas de CSS ou integrar este efeito visual impressionante em projetos estáticos.

## 🚀 Recursos

- **Efeito parallax responsivo** sem dependência de JavaScript
- **Performance otimizada** com CSS puro
- **Design moderno** com gradientes e transições suaves
- **Totalmente customizável** e fácil de estender
- **Compatibilidade** com navegadores modernos
- **Código limpo** e bem documentado

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica moderna
- **CSS3** - Animações, gradientes e transformações
- **Imagens Pexels** - Fotografias de alta qualidade

## 📋 Pré-requisitos

Apenas um navegador moderno. Para desenvolvimento local com hot reload:

```bash
# Instalar globalmente (opcional)
npm install -g live-server

# Ou usar via npx
npx live-server .
```

## 🎯 Como Usar

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/parallax.git
   cd parallax
   ```

2. **Abra no navegador**:
   - Dê duplo clique em `index.html`
   - Ou use um servidor local: `live-server`

3. **Explore o efeito** rolando a página e observando as camadas de fundo

## 📁 Estrutura do Projeto

```
parallax/
├── index.html          # Estrutura HTML com 3 seções parallax
├── styles.css          # Estilos CSS com animações e efeitos
├── README.md           # Documentação do projeto
└── .github/            # Configurações do GitHub
```

## 🎨 Personalização

### Alterar Imagens de Fundo
Edite as classes `.parallax1`, `.parallax2`, `.parallax3` no `styles.css`:

```css
section.module.parallax1 {
    background-image: url(sua-imagem-1.jpg);
}

section.module.parallax2 {
    background-image: url(sua-imagem-2.jpg);
}

section.module.parallax3 {
    background-image: url(sua-imagem-3.jpg);
}
```

### Adicionar Novas Seções
1. Duplicar a estrutura HTML no `index.html`
2. Criar nova classe `.parallax4` no CSS
3. Ajustar o conteúdo e imagens conforme necessário

### Modificar Velocidade do Efeito
Altere o `background-attachment` e ajuste as alturas das seções:

```css
section.module.parallax {
    height: 100vh; /* Ajuste para controlar a velocidade */
    background-attachment: fixed; /* Mantém para efeito parallax */
}
```

## 🌐 Demonstração

O projeto inclui 3 seções parallax com:
- **Seção 1**: Paisagem natural com montanhas
- **Seção 2**: Cidade urbana moderna  
- **Seção 3**: Estrada com perspectiva profunda

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:

- 🐛 Reportar bugs
- 💡 Sugerir melhorias
- 📝 Melhorar a documentação
- 🎨 Adicionar novos recursos

**Como contribuir**:
1. Fork este repositório
2. Crie uma branch (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -m 'Adicionando nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a **MIT License** - sinta-se livre para usar, modificar e distribuir conforme necessário.

## 👨‍💻 Autor

**Lucas Sena**  
Desenvolvedor Frontend apaixonado por criar experiências web incríveis.

---

⭐ **Se este projeto foi útil, deixe uma estrela!**
