Esse erro ocorre porque o usuário atual não tem permissão para escrever na pasta onde o `pip` está tentando instalar o pacote `(/var/www/PDFTools/venv/...)`. Aqui vão algumas maneiras de resolver, dependendo do seu ambiente:

## ✅ 1. Verifique se está ativado o ambiente virtual
Se você estiver usando um virtualenv, certifique-se de que está ativado:

```
source /var/www/PDFTools/venv/bin/activate
```

Depois disso, tente instalar novamente:

```
pip install nome-do-pacote
```

## ✅ 2. Corrija as permissões da pasta

Se o ambiente virtual estiver ativado corretamente, mas você ainda receber o erro, pode ser que os arquivos foram criados com outro usuário (ex: root).

Para corrigir permissões:

```
sudo chown -R $USER:$USER /var/www/PDFTools/venv/
```
Isso muda o dono da pasta para o usuário atual (assumindo que está logado com o mesmo que vai rodar a aplicação).

## ✅ 3. Evite usar sudo com ambientes virtuais

Não use `sudo pip install dentro do virtualenv`, pois isso quebra permissões e isola mal os pacotes. Só use sudo fora do `virtualenv` e com cuidado.

## ✅ 4. Como último recurso: recrie o venv

```
rm -rf /var/www/PDFTools/venv
python3 -m venv /var/www/PDFTools/venv
source /var/www/PDFTools/venv/bin/activate
pip install -r requirements.txt
```
Se nada funcionar, pode ser mais fácil recriar o ambiente virtual com as permissões corretas: