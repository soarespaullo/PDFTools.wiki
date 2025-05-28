# 🗑️ Limpeza Automática de Arquivos - PDFTools

Este repositório contém um **script Python** para realizar a **limpeza automática** das pastas `uploads` e `results`, removendo arquivos antigos que passaram do tempo limite definido.

## 🔹Objetivo

Evitar o acúmulo de arquivos temporários, mantendo o sistema **organizado** e **eficiente**.

## 🛠️ Configuração e Instalação

### 1️⃣ Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```
## 📜 Código do Script de Limpeza

Aqui está o código Python responsável pela remoção dos arquivos:

```python
import os
import time

# Definição das pastas
UPLOAD_FOLDER = "/var/www/PDFTools/uploads"
RESULT_FOLDER = "/var/www/PDFTools/results"

# Tempo limite para exclusão (10 minutos)
TEMPO_LIMITE = 10 * 60  # 10 minutos em segundos

def limpar_pasta(pasta):
    agora = time.time()
    
    for arquivo in os.listdir(pasta):
        caminho = os.path.join(pasta, arquivo)
        
        if os.path.isfile(caminho):  # Verifica se é um arquivo
            tempo_modificacao = os.path.getmtime(caminho)

            if agora - tempo_modificacao > TEMPO_LIMITE:
                os.remove(caminho)
                print(f"🗑️ Arquivo removido: {caminho}")

# Executa a limpeza nas pastas
limpar_pasta(UPLOAD_FOLDER)
limpar_pasta(RESULT_FOLDER)
```

## 🔄 Automação com Cron (Linux)

Para que o script seja executado automaticamente a cada 10 minutos, siga os passos:

1️⃣ Editar o crontab:

```bash
crontab -e
```

2️⃣ Adicionar a linha para rodar o script:

```bash
*/10 * * * * /usr/bin/python3 /var/www/PDFTools/limpar_arquivos.py
```

Isso faz com que o script rode a cada 10 minutos.

## ⚙️ Permissões Necessárias

Antes de configurar o cron, é importante garantir que o arquivo tem permissões corretas:

```bash
chmod +x /var/www/PDFTools/limpar_arquivos.py
```

Se quiser restringir o acesso

```bash
chmod 700 /var/www/PDFTools/limpar_arquivos.py
```

## ✅ Testando Manualmente

Para testar a limpeza manualmente, execute:

```bash
python3 /var/www/PDFTools/limpar_arquivos.py
```

## 📌 Considerações Finais

✔ Mantém as pastas limpas automaticamente ✔ Evita acúmulo de arquivos desnecessários ✔ Melhora a organização e eficiência da aplicação