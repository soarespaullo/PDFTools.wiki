# 🗑️ Limpeza Automática de Arquivos - PDFTools

O script `limpar_arquivos.py` tem a função de remover arquivos antigos das pastas `uploads` e `results` para evitar acúmulo de dados temporários.

## 🔐 Dar Permissão ao Script

**Antes de rodar automaticamente, conceda permissão de execução:**

```bash
chmod +x /var/www/PDFTools/limpar_arquivos.py
```

**Se quiser restringir o acesso apenas ao usuário dono do arquivo:**

```bash
chmod 700 /var/www/PDFTools/limpar_arquivos.py
```

## ⏳ Configurar Execução Automática `(Cron)`

**Para rodar o script automaticamente a cada 10 minutos, siga os passos:**

## 📝 Edite o Crontab:

```
sudo crontab -e
```

## ⚙️ Adicione a seguinte linha ao final do arquivo:

```bash
*/10 * * * * /usr/bin/python3 /var/www/PDFTools/limpar_arquivos.py
```

**Isso garantirá que o script seja executado a cada 10 minutos sem necessidade de intervenção manual.**

## 🛠️ Testar o Script Manualmente

**Antes de configurar o cron, teste a execução manual para verificar se está funcionando corretamente:**

```bash
python3 /var/www/PDFTools/limpar_arquivos.py
```

## 📜 Resumo do Script

✔ Remove arquivos antigos das pastas `uploads` e `results`. ✔ Evita acúmulo de arquivos temporários, melhorando a organização do servidor. ✔ Executa automaticamente a cada 10 minutos via Cron.