## ⚙️ Script de Configuração e Instalação: `configurar_ambiente.sh` + `instalar_dependencias.sh`

**Script Shell** completo `(instalação e configuração)` que você pode usar para instalar todos os pacotes necessários no seu Ubuntu Server LTS para rodar a aplicação **PDFTools** com `Apache + mod_wsgi` + todas as bibliotecas gráficas, `PDF` e `OCR`:

## 📄 instalar_dependencias.sh

```bash
#!/bin/bash

echo "🚀 Iniciando a instalação das dependências do sistema para PDFTools..."

# Atualiza os repositórios
sudo apt update

# Instala pacotes necessários
sudo apt install -y \
apache2 \
libapache2-mod-wsgi-py3 \
python3-venv \
build-essential \
libffi-dev \
libssl-dev \
libfreetype6-dev \
libharfbuzz-dev \
libfribidi-dev \
libjpeg-dev \
liblcms2-dev \
libopenjp2-7-dev \
libwebp-dev \
libtiff-dev \
zlib1g-dev \
libpango-1.0-0 \
libpangocairo-1.0-0 \
libcairo2 \
libgdk-pixbuf2.0-dev \
libxml2-dev \
libxslt1-dev \
fonts-liberation \
fonts-freefont-ttf \
poppler-utils \
ghostscript \
libgl1 \
tesseract-ocr

echo "✅ Instalação concluída com sucesso!"
```

## ✅ Como usar

1. **Salve esse conteúdo em um arquivo:**

```bash
vim instalar_dependencias.sh
```

2. **Dê permissão de execução:**

```bash
chmod +x instalar_dependencias.sh
```

3. **Execute o script:**

```bash
./instalar_dependencias.sh
```

## 📄 configurar_ambiente.sh

```bash
#!/bin/bash

APP_DIR="/var/www/PDFTools"
REPO_URL="https://github.com/soarespaullo/PDFTools.git"
VENV_DIR="$APP_DIR/venv"
REQUIREMENTS="$APP_DIR/requirements.txt"
APACHE_CONF_SRC="$APP_DIR/PDFTools.conf"
APACHE_CONF_DST="/etc/apache2/sites-available/PDFTools.conf"

# Verifica se a pasta do app existe, se não, faz o clone do repo
if [ ! -d "$APP_DIR" ]; then
  echo "📥 Pasta $APP_DIR não encontrada. Clonando repositório..."
  sudo git clone "$REPO_URL" "$APP_DIR"
fi

# Cria as pastas uploads e results se não existirem
echo "📁 Criando pastas uploads e results em $APP_DIR (se não existirem)..."
sudo mkdir -p "$APP_DIR/uploads" "$APP_DIR/results"

echo "📦 Criando ambiente virtual em $VENV_DIR..."
python3 -m venv "$VENV_DIR"

echo "🐍 Ativando o ambiente virtual..."
source "$VENV_DIR/bin/activate"

# Verifica se o requirements.txt existe antes de instalar
if [ -f "$REQUIREMENTS" ]; then
  echo "⬇️ Instalando pacotes do requirements.txt..."
  pip install --upgrade pip
  pip install -r "$REQUIREMENTS"
else
  echo "⚠️ Arquivo requirements.txt não encontrado em $REQUIREMENTS. Abortando instalação de pacotes."
  exit 1
fi

echo "🔐 Ajustando permissões da aplicação..."
sudo chown -R www-data:www-data "$APP_DIR"
sudo chmod -R 755 "$APP_DIR"

# Copiar o arquivo de configuração Apache
if [ -f "$APACHE_CONF_SRC" ]; then
  echo "📄 Copiando $APACHE_CONF_SRC para $APACHE_CONF_DST..."
  sudo cp "$APACHE_CONF_SRC" "$APACHE_CONF_DST"
else
  echo "⚠️ Arquivo $APACHE_CONF_SRC não encontrado. Ignorando configuração Apache."
fi

echo "🔧 Habilitando site PDFTools e desabilitando 000-default.conf..."
sudo a2ensite PDFTools.conf
sudo a2dissite 000-default.conf

echo "🔄 Reiniciando o Apache para aplicar as mudanças..."
sudo systemctl restart apache2

echo "✅ Ambiente configurado e Apache configurado com sucesso!"
```

## ✅ Como usar

1. **Salve o script:**

```bash
vim configurar_ambiente.sh
```

2. **Torne-o executável:**

```bash
chmod +x configurar_ambiente.sh
```

3. **Execute:**

```bash
./configurar_ambiente.sh
```

## 🔁 Ordem de execução recomendada:

- `./instalar_dependencias.sh`

- `./configurar_ambiente.sh`