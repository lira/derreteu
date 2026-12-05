# Derreteu.com Static Page

[![GitHub license](https://img.shields.io/github/license/lira/derreteu)](LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/lira/derreteu)](https://github.com/lira/derreteu/commits/master)
[![GitHub repo size](https://img.shields.io/github/repo-size/lira/derreteu)](https://github.com/lira/derreteu)
[![Code of Conduct](https://img.shields.io/badge/Contributor%20Covenant-v2.0-ff69b4)](CODE_OF_CONDUCT.md)

Página estática do **derreteu.com** — o site mais derretido de doido da internet, constantemente fora do ar!

Exibe mensagens de erro humorísticas (503, 500, 1992...) escolhidas aleatoriamente sempre que a página é carregada, com tracking do Google Analytics.

## 🚀 Como usar

Este é um site estático puro (apenas HTML + JavaScript vanilla). Não há dependências para instalar.

### Localmente

Basta abrir o arquivo `src/index.html` no navegador:

```bash
# Abre direto no navegador padrão (macOS)
open src/index.html
```

Ou sirva com qualquer servidor estático, por exemplo com Python:

```bash
cd src
python3 -m http.server 8000
# Acesse http://localhost:8000
```

## 📁 Estrutura

```
derreteu/
├── src/
│   └── index.html        # Página estática com mensagens de erro
├── .travis.yml           # Deploy antigo no Travis CI (S3)
├── CODE_OF_CONDUCT.md    # Código de conduta de contribuidores
├── LICENSE               # Licença MIT
└── README.md             # Este arquivo
```

## 🛠️ Deploy

O deploy está configurado no `.travis.yml` para enviar a pasta `src/` para um bucket S3 (`derreteu.com`) com ACL pública.

Variáveis de ambiente necessárias no CI:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

## 🤝 Contribuindo

Pull requests são bem-vindos! Para mudanças grandes, abra uma issue primeiro para discutir o que você gostaria de mudar.

Por favor, leia o [Código de Conduta](CODE_OF_CONDUCT.md) antes de contribuir.

## 📜 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

Feito com ❤️ e muita derretura por [lira](https://github.com/lira).
