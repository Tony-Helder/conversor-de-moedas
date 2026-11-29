# 💱 Conversor de Moedas

Um conversor de moedas simples feito com **HTML, CSS e JavaScript puro**, que usa cotações reais da API pública [Frankfurter](https://frankfurter.dev).

Projeto criado para praticar o básico de desenvolvimento web: estrutura de página, estilo, manipulação do DOM e consumo de API com `fetch`.

## ✨ Funcionalidades

- Converte valores entre 31 moedas (Real, Dólar, Euro, Libra, Iene...)
- Cotações atualizadas, vindas do Banco Central Europeu através da API Frankfurter
- Botão ⇄ para inverter as moedas
- Valores formatados no padrão brasileiro (ex.: `R$ 5,32`)
- Mensagens de erro amigáveis se a internet ou a API falhar
- Funciona no computador e no celular

## 🛠️ Tecnologias

- HTML5
- CSS3 (Flexbox e Grid)
- JavaScript (ES6+, `fetch`, `async/await`, `Intl.NumberFormat`)
- [API Frankfurter](https://frankfurter.dev): gratuita e não precisa de chave

## 🚀 Como rodar

Não precisa instalar nada.

1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/tony-helder/conversor-de-moedas.git
   ```
2. Dê dois cliques no arquivo `index.html`. Tudo está dentro dele, então ele funciona sozinho.
3. Pronto! A página abre no navegador. É preciso estar conectado à internet para buscar as cotações.

Você também pode acessar a versão online pelo GitHub Pages:
👉 `https://Tony-Helder.github.io/conversor-de-moedas/`

## 📁 Estrutura do projeto

```
conversor-de-moedas/
├── index.html   # a página inteira: estrutura (HTML), visual (<style>) e lógica (<script>)
└── README.md    # este arquivo
```

## 🔌 Como a API é usada

Cotação de uma moeda para outra (exemplo: Dólar para Real):
```
GET https://api.frankfurter.dev/v1/latest?base=USD&symbols=BRL
```

Resposta:
```json
{ "amount": 1.0, "base": "USD", "date": "2026-11-27", "rates": { "BRL": 5.32 } }
```

## 💡 Ideias para melhorar

- [ ] Salvar as últimas conversões no navegador (`localStorage`)
- [ ] Mostrar um gráfico da cotação dos últimos 30 dias
- [ ] Adicionar modo escuro
- [ ] Mostrar a bandeira de cada país

## 👤 Autor

Feito por **Tony** ([@Tony-Helder](https://github.com/Tony-Helder)) como projeto de estudo.
