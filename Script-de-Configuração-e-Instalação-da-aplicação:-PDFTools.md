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
VENV_DIR="$APP_DIR/venv"
REQUIREMENTS="$APP_DIR/requirements.txt"

echo "📦 Criando ambiente virtual em $VENV_DIR..."
python3 -m venv "$VENV_DIR"

echo "🐍 Ativando o ambiente virtual..."
source "$VENV_DIR/bin/activate"

echo "⬇️ Instalando pacotes do requirements.txt..."
pip install --upgrade pip
pip install -r "$REQUIREMENTS"

# Cria as pastas uploads e results dentro de /var/www/PDFTools
echo "📁 Criando pastas uploads e results em $APP_DIR..."
mkdir -p "$APP_DIR/uploads" "$APP_DIR/results"

echo "🔐 Ajustando permissões da aplicação e pastas..."
sudo chown -R www-data:www-data "$APP_DIR"
sudo chmod -R 755 "$APP_DIR/uploads" "$APP_DIR/results"

echo "✅ Ambiente configurado com sucesso!"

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