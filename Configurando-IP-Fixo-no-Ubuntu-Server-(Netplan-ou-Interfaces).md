Para definir um **IP fixo (estático) no Ubuntu Server via terminal**, o método depende da versão do Ubuntu e se ele usa o **Netplan** (Ubuntu 18.04+, padrão) ou o `/etc/network/interfaces` (versões mais antigas ou personalizadas).

## 🛠️ Passos para Ubuntu Server com Netplan (18.04+)

1. **Liste o nome da interface de rede:**

```bash
ip link
```
Geralmente é algo como `enp0s3`, `ens160`, ou `eth0`.

2. **Edite o arquivo de configuração do Netplan:**

```bash
sudo vim /etc/netplan/ip-fixo.yaml
```

Ou pode ser outro nome (`*.yaml`) na pasta `/etc/netplan/`.

3. **Configure o IP fixo no YAML (exemplo):**

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 10.220.0.100/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
      routes:
        - to: 0.0.0.0/0
          via: 10.220.0.1
```
> Substitua `enp0s3` pelo nome da sua interface, e o IP/gateway conforme sua rede.

4. **Altere as permissões para que somente o root possa ler e escrever no arquivo:**

```bash
sudo chmod 600 /etc/netplan/ip-fixo.yaml
```

5. **Aplicar as configurações:**

```bash
sudo netplan apply
```
**Ou com segurança em servidor remoto:**

```bash
sudo netplan try
```

6. **Verifique se está com IP fixo:**

```bash
ip a | grep enp0s3
```

## 🔍 Como saber se o sistema usa Netplan?

```bash
ls /etc/netplan/
```
Se houver arquivos `.yaml`, o sistema usa **Netplan**. Caso contrário, pode estar usando o método antigo via `/etc/network/interfaces`.

## 🧪 Verificar o IP atual

```bash
ip a
```

## 📜 Para sistemas antigos (**sem Netplan**)

Se o Ubuntu usa `/etc/network/interfaces`, faça assim:

1. **Edite o arquivo:**

```bash
sudo nano /etc/network/interfaces
```

2. **Exemplo de configuração:**

```bash
auto enp0s3
iface enp0s3 inet static
  address 192.168.1.100
  netmask 255.255.255.0
  gateway 192.168.1.1
  dns-nameservers 8.8.8.8 1.1.1.1
```

3. **Reinicie o serviço de rede:**

```bash
sudo systemctl restart networking
```