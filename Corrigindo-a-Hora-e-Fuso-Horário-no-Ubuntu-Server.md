Se o seu servidor Ubuntu está com a hora errada, isso pode causar problemas em logs, arquivos gerados e apps que dependem do horário correto.

---

## 🕵️‍♂️ 1. Verificar o fuso horário atual

**Acesse seu Ubuntu Server via terminal e rode:**

```bash
timedatectl
```
**Você verá uma saída parecida com:**

```bash
           Local time: dom 2025-05-25 15:00:00 UTC
           Universal time: dom 2025-05-25 15:00:00 UTC
                 RTC time: dom 2025-05-25 15:00:00
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

**Note o campo `Time zone` para ver qual fuso horário está configurado.**

 ## 📜 2. Listar os fusos horários disponíveis

```bash
timedatectl list-timezones
```

**Você pode navegar pela lista ou filtrar, por exemplo:**

```bash
timedatectl list-timezones | grep Sao
```

## 🌎 3. Ajustar o fuso horário do servidor

**Escolha o fuso correto para sua região. Exemplo para São Paulo:**

```bash
sudo timedatectl set-timezone America/Sao_Paulo
```

## ✅ 4. Confirmar a mudança

```bash
timedatectl
```

**A saída deve mostrar o novo fuso horário:**

```bash
Time zone: America/Sao_Paulo (BRT, -0300)
```

## 🔄 5. (**Opcional**): Sincronizar o horário com **NTP**

Para garantir que a hora esteja sempre correta, certifique-se que o serviço NTP está ativo:

```bash
sudo timedatectl set-ntp true
```

Verifique o status:

```
timedatectl status
```

## 🔧 6. Reiniciar serviços (**se necessário**)

```bash
sudo systemctl restart apache2
```
