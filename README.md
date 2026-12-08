# 🛡️ Contos & Câmbios

> 🌐 **[Abrir Aplicação Online — Contos & Câmbios](https://mlopes75.github.io/contos-e-cambios/)**

> **Conversor cambial em tempo real que descongela o Escudo Português e os Contos de ontem frente à inflação do Euro, do Ouro e das principais divisas globais.**

Um webapp leve e reativo desenvolvido em **Flutter Web** para conversão de moedas em tempo real, com letreiro contínuo de cotações (*ticker*), inversão instantânea de moeda base, cotação do grama de ouro (24k) e uma secção dedicada à **Memória do Escudo Português (`PTE`) e aos Contos** — comparando a indexação oficial de 1999 (`1 EUR = 200,482 PTE`) com o valor presumido atual corrigido pela inflação acumulada (+86,96%, referência INE / DECO Proteste).

---

## ✨ Funcionalidades

- **31 Divisas Globais + Escudo (`PTE`) e `CONTO`:** Suporte completo às moedas do Banco Central Europeu (Frankfurter) mais unidades históricas portuguesas com correção monetária automática.
- **Fallback Triplo de Cotações:** Consulta primeiro o pacote `currency_converter` (timeout de 4s), recorre à **API Frankfurter (BCE)** e, em último caso, à **Open ER-API** — garantindo disponibilidade contínua sem chaves de API expostas.
- **Cotação do Ouro (1g · 24k):** Obtém em tempo real o preço da onça troy (`XAU`) via **Gold API**, converte para o valor por grama na moeda selecionada e apresenta o equivalente em Contos.
- **Letreiro de Tendências (*Ticker*):** Barra superior animada que monitoriza pares principais (`EUR/CHF`, `EUR/USD`, `EUR/GBP`, `EUR/BRL`, `CHF/BRL`) comparando o fecho atual com o dia útil anterior (`▲` subida, `▼` descida).
- **Inversão Rápida (`⇄`):** Troca instantaneamente a moeda base e a de destino recalculando a taxa na hora (`1 / taxa`) antes mesmo de sincronizar com a rede.
- **Atualização Automática e Persistência:** Sincroniza em segundo plano a cada **5 minutos** e guarda o estado no `localStorage` do navegador para arranque instantâneo.

---

## 🛠️ Tecnologias e Dependências

- **Flutter SDK** (alvo Web)
- [`http`](https://pub.dev) — Requisições REST para Frankfurter, Open ER-API e Gold API
- [`currency_converter`](https://pub.dev) — Fonte primária de taxas de câmbio
- [`web`](https://pub.dev) — Acesso nativo ao `window.localStorage` no Flutter Web
- [`flutter_launcher_icons`](https://pub.dev) — Geração automática de ícones PWA e Web

---

## 📁 Estrutura do Projeto

```text
lib/
├── main.dart            # Interface Pastel Areia, letreiro animado, ornamentos e modal Sobre
├── cambio_service.dart  # Gestão de estado, localStorage, fallback triplo e cotação do ouro
└── escudo_service.dart  # Cálculo oficial (1999) vs. Escudo Congelado (inflação INE/DECO)
```

---

## 🚀 Como Executar Localmente

### 1. Instalar dependências
```bash
flutter pub get
```

### 2. Gerar ícones Web / PWA
```bash
dart run flutter_launcher_icons
```

### 3. Correr no navegador
```bash
flutter run -d chrome
```

### 4. Gerar build de produção
```bash
flutter build web --release
```
Os ficheiros estáticos prontos para alojamento (Vercel, Netlify, GitHub Pages, Cloudflare Pages) são gerados na pasta `build/web/`.

---

## ⚖️ Aviso Legal

Os valores, cotações cambiais, preços do ouro e cálculos de correção monetária apresentados têm caráter meramente informativo e educativo, não constituindo aconselhamento financeiro, fiscal ou de investimento.

---

> *"Dedicado ao amor por Portugal — acima de esquerdas ou direitas — e à saudade boa dos tempos do Escudo na carteira e do IVA a 5%."*

## 📄 Licença

Copyright (C) 2026 **Marcos Lopes** (`mlopes75`)

Este projeto está licenciado sob a **GNU Affero General Public License v3.0 (AGPL-3.0)** — consulta o ficheiro [LICENSE](LICENSE) para mais detalhes.

> **Resumo da AGPL-3.0:** És livre de usar, estudar, partilhar e modificar este software. Contudo, se distribuíres versões modificadas ou disponibilizares este software através de uma rede/servidor web para outros utilizadores, **és obrigado a disponibilizar o código-fonte completo sob a mesma licença AGPL-3.0**.
