Sua configuração Apache está definindo arquivos específicos para os logs da aplicação **PDFTools**:

- 🛑 Log de erros: `/var/log/apache2/PDFTools_error.log`

- 📈 Log de acessos: `/var/log/apache2/PDFTools_access.log`


## 🛑 1. Acessar os logs de erro.

Os **logs** de erro são essenciais para identificar problemas na aplicação, como exceções `Python`, erros de `mod_wsgi`, etc

- 📄 Ver as últimas 50 linhas:

```bash
sudo tail -n 50 /var/log/apache2/PDFTools_error.log
```

- 🔄 Acompanhar em tempo real (útil para debugging):

```bash
sudo tail -f /var/log/apache2/PDFTools_error.log
```

- 🔍 Filtrar por erros:

```bash
sudo grep -i "error" /var/log/apache2/PDFTools_error.log
```

- 🐍 Filtrar tracebacks (exceções Python):

```
sudo grep "Traceback" /var/log/apache2/PDFTools_error.log
```

## 📈 Analisar o log de acessos.

Mostra detalhes das requisições feitas à aplicação.

- 📄 Ver últimas 50 linhas:

```bash
sudo tail -n 50 /var/log/apache2/PDFTools_access.log
```

- 🔄 Acompanhar em tempo real:

```bash
sudo tail -f /var/log/apache2/PDFTools_access.log
```

- 📊 Contar requisições que deram erro 500:

```bash
sudo grep " 500 " /var/log/apache2/PDFTools_access.log | wc -l
```

## ⚠️ Dicas importantes

- 🔐 Permissões: Use sudo para acessar logs em `/var/log/apache2/`.

- 🔄 Rotação de logs: Logs antigos podem estar compactados com `.gz`.

- ⚙️ Configuração: Se mudar os arquivos de log, ajuste os comandos.

- 🕵️ Debug: Combine logs de erro e acesso para identificar problemas rapidamente.
