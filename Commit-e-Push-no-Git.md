## 1️⃣ Verificar o status dos arquivos
Antes de realizar qualquer ação, veja quais mudanças foram detectadas:

```bash
git status
```

## 2️⃣ Adicionar os arquivos modificados

Todos os arquivos alterados devem ser adicionados ao próximo commit:

```bash
git add app.py static/css/style.css static/js/darkmode.js templates/*
```

Aqui, estamos adicionando todos os templates de uma vez com `templates/*`.

## 3️⃣ Remover o arquivo deletado

Como `static/css/download.css` foi removido, informe isso ao Git:

```bash
git rm static/css/download.css
```

Se quiser forçar a remoção, use:

```bash
git rm -f static/css/download.css
```

## 4️⃣ Criar o commit com uma mensagem descritiva

Agora que os arquivos estão preparados, faça o commit com uma mensagem organizada:

```bash
git commit -m "Atualizações no projeto:
- Modificações em app.py
- Removido static/css/download.css
- Melhorias no style.css e darkmode.js
- Ajustes nos templates HTML"
```

Se quiser editar mais detalhes antes de confirmar, use:

```bash
git commit --verbose
```

## 5️⃣ Enviar as mudanças para o repositório remoto

Se estiver em uma branch específica, envie com:

```bash
git push origin nome-da-branch
```

Caso esteja na main, use:

```bash
git push origin main
```
