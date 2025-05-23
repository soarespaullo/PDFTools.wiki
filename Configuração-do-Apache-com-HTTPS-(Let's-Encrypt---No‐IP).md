## 📁 Arquivos de VirtualHost

✅ 1. Arquivo: `/etc/apache2/sites-available/PDFTools.conf` (HTTP – porta 80)

```apache
<VirtualHost *:80>
    ServerName meusite.com

    # Redireciona todo tráfego HTTP para HTTPS
    Redirect permanent / https://meusite.com/
</VirtualHost>
```
✅ 2. Arquivo: `/etc/apache2/sites-available/PDFTools-ssl.conf` (HTTPS – porta 443)

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName meusite.com

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/meusite.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/meusite.com/privkey.pem

    WSGIDaemonProcess PDFToolsSSL python-path=/var/www/PDFTools:/var/www/PDFTools/venv/lib/python3.10/site-packages
    WSGIProcessGroup PDFToolsSSL
    WSGIScriptAlias / /var/www/PDFTools/app.wsgi

    <Directory /var/www/PDFTools>
        Require all granted
    </Directory>

    Alias /static /var/www/PDFTools/static
    <Directory /var/www/PDFTools/static/>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/PDFToolsSSL_error.log
    CustomLog ${APACHE_LOG_DIR}/PDFToolsSSL_access.log combined
</VirtualHost>
</IfModule>
```

✅ **IMPORTANTE:** o nome `PDFToolsSSL` em `WSGIDaemonProcess` e `WSGIProcessGroup` deve ser diferente do nome usado em qualquer outro `VirtualHost`. Isso resolve o erro de **“nome duplicado”**.

## 🔧 Como aplicar

1. Salve os dois arquivos:

- `/etc/apache2/sites-available/PDFTools.conf`

- `/etc/apache2/sites-available/PDFTools-ssl.conf`

🔐 Habilitando HTTPS com Let's Encrypt

2. Desative qualquer configuração anterior com nome repetido:

```bash
sudo a2dissite 000-default.conf
sudo a2dissite default-ssl.conf
```
3. Ative os novos arquivos:

```bash
sudo a2ensite PDFTools.conf
sudo a2ensite PDFTools-ssl.conf
```
## 🛠️ Preparando o Ambiente

4. Habilite os módulos necessários (caso ainda não tenha):

```bash
sudo a2enmod ssl
sudo a2enmod wsgi
```
## 🧪 Testando o Servidor Apache

5. Teste a configuração:

```bash
sudo apachectl configtest
```
Se mostrar `Syntax OK`, então:

6. Reinicie o Apache:

```bash
sudo systemctl restart apache2
```

## 🔎 Verificar

Acesse:

✅ `http://meusite.com` → deve redirecionar para HTTPS

✅ `https://meusite.com` → app Flask deve carregar com certificado válido
