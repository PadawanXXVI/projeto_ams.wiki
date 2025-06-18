# 📲 README específico do Streamlit

Este documento complementa a Wiki principal com instruções detalhadas sobre a execução da interface interativa com Streamlit.

---

## 🚀 Como executar

### 1. Ative seu ambiente virtual

```bash
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/macOS
```

### 2. Instale o Streamlit

```bash
pip install streamlit
```

### 3. Execute o aplicativo

```bash
streamlit run app.py
```

O navegador abrirá automaticamente com o endereço `http://localhost:8501`

---

## 📂 Requisitos

- Python 3.11+
- Arquivo `modelo_evasao.pickle` no mesmo diretório
- Arquivo `app.py` com o código da interface

---

## 📌 Observações

- O modelo precisa ter sido treinado com as mesmas codificações usadas na interface.
- O aplicativo não recebe CSV, apenas simula entrada manual por formulário.

---

[🔙 Voltar para Interface com Streamlit](Interface-com-Streamlit)