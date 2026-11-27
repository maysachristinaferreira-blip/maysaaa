# 🔐 Projeto de Criptografia Simétrica em Python

Este repositório demonstra como proteger mensagens e dados sensíveis utilizando criptografia simétrica em **Python**, com o módulo **Fernet** da biblioteca oficial `cryptography`.

## 🧠 Como funciona

* **Geração de Chave (`gerar_chave`):** Cria uma chave criptográfica única e segura, salva localmente no arquivo `segredo.key`.
* **Criptografia (`criptografar_texto`):** Transforma um texto legível (como uma mensagem ou dados de uma pesquisa) em um *token* criptografado ilegível sem a chave.
* **Descriptografia (`descriptografar_texto`):** Utiliza a mesma chave secreta para restaurar a mensagem original com integridade garantida.
* **Segurança no Git:** O arquivo `.gitignore` está configurado para bloquear o envio do arquivo `segredo.key` ao repositório público.

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Cryptography (`fernet`):** Implementação padrão da indústria para criptografia simétrica autenticada (AES-128 em modo CBC com HMAC-SHA256).

## 🚀 Como executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/criptografia-python.git](https://github.com/seu-usuario/criptografia-python.git)
   cd criptografia-python
