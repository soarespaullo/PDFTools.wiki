# 📜 Passo a Passo: Uso do Script de Instalação PDFTools com Certificado SSL

Este script oferece uma solução automatizada para configurar rapidamente o ambiente necessário para o `PDFTools`, incluindo a instalação das dependências do sistema, a configuração do Apache e a obtenção de um certificado `SSL` válido para o seu domínio.

## 🛠️ Pré-Requisitos

1. **Sistema Operacional**: O script foi desenvolvido para sistemas baseados em **Ubuntu** ou outras distribuições Debian.
2. **Permissões de Sudo**: O script requer permissões de `sudo` para instalar pacotes e configurar o servidor Apache.
3. **Domínio**: É necessário um domínio configurado que aponte para o seu servidor. O domínio deve estar configurado corretamente para que o Certbot funcione.
4. **E-mail**: O e-mail que você fornecer será utilizado para notificações relacionadas ao certificado SSL.

---

## 🚀 Passos para usar o script

### 1. **🔽 Baixar o Script**

Primeiro, baixe ou crie o arquivo do script em seu servidor:

```bash
wget https://raw.githubusercontent.com/soarespaullo/PDFTools/refs/heads/main/PDFTools.sh
```

## 2. ⚙️ Dar Permissão de Execução ao Script

Depois de salvar o arquivo, altere as permissões para garantir que o script seja executável:

```bash
chmod +x PDFTools.sh
```

## 3. ▶️ Executar o Script

Agora, execute o script com o comando:

```bash
sudo ./PDFTools.sh
```

## 4. 📝 Interagir com o Menu

O script exibe um menu interativo com as seguintes opções:

- **Instalar dependências do sistema:** Instala as dependências necessárias para o `PDFTools` e o servidor `Apache`.

- **Configurar e instalar o PDFTools:** Clona o repositório do `PDFTools`, cria o ambiente virtual, instala os pacotes `Python` e configura o `Apache`.

- **Instalar certificado SSL:** Instala o Certbot, obtém e configura o certificado SSL para o domínio e habilita a renovação automática do certificado.

- Sair: Encerra o script.

Você pode selecionar a opção desejada digitando o número correspondente e pressionando ENTER.

## 5. ✏️ Alterar Domínio e E-mail (se necessário)

No script, as variáveis `DOMINIO` e `EMAIL` estão predefinidas. Se precisar alterar:

- **DOMINIO**: O domínio para o qual o certificado `SSL` será gerado.

- **EMAIL**: O e-mail que será utilizado para notificações do `Certbot`.

Edite o script diretamente, alterando as seguintes linhas:

```bash
DOMINIO="dominio.com"  # Substitua pelo seu domínio real
EMAIL="seu_email@dominio.com"  # Substitua pelo seu e-mail real
```

## 6. 🔄 Renovação Automática do Certificado

O Certbot configurará a renovação automática do certificado `SSL`. O script adiciona um serviço no `systemd` para garantir que o certificado seja renovado automaticamente antes de expirar.

## ⚠️ Observações

- O script foi projetado para funcionar em servidores (`Ubuntu/Debian`). Se estiver usando uma distribuição diferente, algumas dependências podem precisar ser ajustadas.

- O `Certbot` configurará automaticamente o `SSL` para o domínio especificado. Certifique-se de que o domínio já esteja configurado corretamente no `Apache` antes de executar a opção 3 do menu.

- A opção de instalar o certificado `SSL` funciona com `Apache`. Caso esteja utilizando outro servidor web, ajustes adicionais podem ser necessários.

## ✅ Conclusão

Este script simplifica o processo de configuração do `PDFTools` e a instalação do certificado `SSL` no `Apache`. Ao seguir as etapas descritas, você terá seu ambiente pronto para rodar o `PDFTools` com suporte a `HTTPS` de maneira rápida e prática.

Se tiver algum problema, verifique as mensagens de erro fornecidas pelo script e consulte a documentação do `Certbot` ou do `Apache` para mais detalhes.