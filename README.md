# 📱 Mobile Web Automation: Global Context & Accessibility

Este repositório apresenta um framework de automação de testes para **Web Mobile**, focado em cenários avançados de **Internacionalização (i18n)**, **Geolocalização** e **Acessibilidade (Dark Mode)** utilizando **Playwright** e **Python**.

## 🚀 Objetivo do Projeto
Diferente de automações básicas, este projeto foca em validar como aplicações globais (Amazon, GitHub) se comportam em diferentes contextos de usuário, garantindo que regras de negócio, moedas e layouts sejam aplicados corretamente conforme a localização e preferência do sistema.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python 3.14+
* **Framework de Teste:** Pytest
* **Motor de Automação:** Playwright (Chromium)
* **Emulação:** iPhone 13 / iPhone 13 Pro

## 🧪 Cenários de Teste Implementados

### 1. Validação de Internacionalização e Moeda (Amazon USA)
* **Contexto:** Simulação de um usuário em **Nova York (EUA)** acessando via iPhone.
* **O que foi testado:** * Alteração automática do catálogo para o mercado americano.
    * Validação de preços exibidos em **Dólar (US$)**.
    * Verificação da flag de entrega para o ZIP Code de Manhattan.
* **Técnica:** Manipulação de `geolocation`, `locale` e `timezone`.

### 2. Acessibilidade e Experiência do Usuário (GitHub Dark Mode)
* **Contexto:** Simulação de preferência de sistema **Modo Escuro (Dark Scheme)**.
* **O que foi testado:** * Resposta do CSS da página ao tema do sistema operacional.
    * Integridade do layout em dispositivos móveis.
* **Técnica:** Emulação de `color_scheme='dark'`.

## 📸 Evidências
As capturas de tela automáticas são geradas na pasta `/screenshots` a cada execução, comprovando o sucesso dos seletores e da renderização.

## ⚙️ Como Executar
1. Clone o repositório:
   ```bash
   git clone [https://github.com/Alexsan2/QA-Mobile-Global-Automation.git](https://github.com/Alexsan2/QA-Mobile-Global-Automation.git)# pytest--v--s
