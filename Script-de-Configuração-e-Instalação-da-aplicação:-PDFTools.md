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

# Cores ANSI para saída colorida
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
CYAN='\033[0;36m'
NC='\033[0m' # Sem cor (reset)

APP_DIR="/var/www/PDFTools"
REPO_URL="https://github.com/soarespaullo/PDFTools.git"
VENV_DIR="$APP_DIR/venv"
REQUIREMENTS="$APP_DIR/requirements.txt"
APACHE_CONF_SRC="$APP_DIR/PDFTools.conf"
APACHE_CONF_DST="/etc/apache2/sites-available/PDFTools.conf"

echo -e "${CYAN}📥 Verificando a existência do diretório $APP_DIR...${NC}"
if [ ! -d "$APP_DIR" ]; then
  echo -e "${YELLOW}Diretório não encontrado. Clonando repositório...${NC}"
  sudo git clone "$REPO_URL" "$APP_DIR" > /dev/null 2>&1
  echo -e "${GREEN}Repositório clonado com sucesso.${NC}"
else
  echo -e "${GREEN}Diretório já existe. Pulando clone.${NC}"
fi

echo -e "${CYAN}📁 Criando pastas uploads e results em $APP_DIR (se não existirem)...${NC}"
sudo mkdir -p "$APP_DIR/uploads" "$APP_DIR/results"

echo -e "${CYAN}📦 Criando ambiente virtual em $VENV_DIR...${NC}"
python3 -m venv "$VENV_DIR"

echo -e "${CYAN}🐍 Ativando o ambiente virtual...${NC}"
source "$VENV_DIR/bin/activate"

if [ -f "$REQUIREMENTS" ]; then
  echo -e "${CYAN}⬇️ Instalando pacotes do requirements.txt (saída oculta)...${NC}"
  pip install --upgrade pip > /dev/null 2>&1
  pip install -r "$REQUIREMENTS" > /dev/null 2>&1
  echo -e "${GREEN}Dependências instaladas com sucesso.${NC}"
else
  echo -e "${RED}⚠️ Arquivo requirements.txt não encontrado em $REQUIREMENTS. Abortando instalação de pacotes.${NC}"
  exit 1
fi

echo -e "${CYAN}🔐 Ajustando permissões da aplicação...${NC}"
sudo chown -R www-data:www-data "$APP_DIR"
sudo chmod -R 755 "$APP_DIR"

if [ -f "$APACHE_CONF_SRC" ]; then
  echo -e "${CYAN}📄 Copiando $APACHE_CONF_SRC para $APACHE_CONF_DST...${NC}"
  sudo cp "$APACHE_CONF_SRC" "$APACHE_CONF_DST"
  echo -e "${GREEN}Arquivo de configuração Apache copiado.${NC}"
else
  echo -e "${YELLOW}⚠️ Arquivo $APACHE_CONF_SRC não encontrado. Ignorando configuração Apache.${NC}"
fi

echo -e "${CYAN}🔧 Habilitando site PDFTools e desabilitando 000-default.conf...${NC}"
sudo a2ensite PDFTools.conf > /dev/null 2>&1
sudo a2dissite 000-default.conf > /dev/null 2>&1

echo -e "${CYAN}🔄 Reiniciando o Apache para aplicar as mudanças...${NC}"
sudo systemctl restart apache2

echo -e "${GREEN}✅ Ambiente configurado e Apache configurado com sucesso!${NC}"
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