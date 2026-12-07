[English](README.md) | [Português](README.pt.md)

![PHP](https://img.shields.io/badge/PHP-%20^8.3-777BB4)
![PHPStan-Level](https://img.shields.io/badge/PHPStan-Level%209-224488)
![License](https://img.shields.io/badge/License-MIT-777)

# View Contract

Um contrato de view mínimo e agnóstico de engine para PHP. Ele fornece três
interfaces independentes para resolução de views por alias, compartilhamento
global de dados e renderização unificada, permitindo que qualquer template engine
(Twig, Blade, Plates, Latte, Mustache etc.) se integre sem esforço.

## ✨ Recursos

- **Resolução de views por alias**
  Use identificadores curtos como `admin:index` mapeados para caminhos reais do
  filesystem.

- **Dados globais compartilhados**
  Injete variáveis disponíveis para todas as views durante o ciclo de vida da
  requisição.

- **Design agnóstico de engine**
  Funciona com qualquer engine de renderização — PHP nativo, Twig, Blade, Plates,
  Latte, Mustache ou engines customizadas.

- **Contratos independentes**
  `ViewManagerInterface`, `AliasManagerInterface` e `ViewEngineInterface` têm
  cada um seu papel — sem herança entre eles, então uma implementação depende
  apenas das capacidades que usa.

- **API mínima**
  Cinco métodos em três contratos: `alias()`, `resolveAlias()`, `share()`,
  `render()` e o `render()` da engine.

- **Amigável a frameworks**
  Projetado para ser embutido em qualquer framework PHP ou microframework.

---

## 🧩 Contratos

| Contrato | Papel | Métodos |
|----------|------|---------|
| `ViewManagerInterface` | o conceito de camada de view | `render()`, `share()` |
| `AliasManagerInterface` | capacidade de namespace de views | `alias()`, `resolveAlias()` |
| `ViewEngineInterface` | a engine de renderização | `render()` |

`stougeiro/view`, por exemplo, implementa `ViewManagerInterface` e
`AliasManagerInterface`; a engine é uma implementação separada de
`ViewEngineInterface`. Um consumidor que apenas registra namespaces de views pode
depender somente de `AliasManagerInterface` — ele nunca precisa saber como a
renderização funciona.

## 📦 Instalação

Instale via Composer:

```bash
composer require stougeiro/view-contract
```

## 🔧 Implementações

Abaixo está uma lista de implementações conhecidas mantidas pela comunidade.

- `stougeiro/view`
  Repositório: https://github.com/stougeiro/view

---

## 🧠 Por quê?

A maioria dos sistemas de view em PHP é fortemente acoplada a uma engine ou
framework específico.
Este pacote fornece um contrato unificado que permite aos desenvolvedores:
- trocar engines de renderização sem alterar o código da aplicação
- organizar views usando aliases limpos em vez de caminhos fixos
- depender apenas da capacidade que usam — renderização, aliases ou engine —
  mantendo implementações intercambiáveis
- compartilhar dados globais de forma previsível e independente de framework
- construir camadas de view customizadas com boilerplate mínimo

Se você quer uma camada de view simples, elegante e agnóstica de engine — este
contrato é a fundação.

---

## 🤝 Contribuições

Contribuições são bem-vindas.
Sinta-se à vontade para abrir issues ou enviar pull requests.

<br>

[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" width="170"/>](https://www.buymeacoffee.com/stougeiro)
