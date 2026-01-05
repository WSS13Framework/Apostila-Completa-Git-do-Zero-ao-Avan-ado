# APOSTILA DE LINUX + SYSTEMD + AUTOMATIZAÇÃO
## Prática, avançada e com exercícios guiados

---

## MÓDULO 1 — Fundamentos Essenciais de Linux para Automatizadores

### 1.1 Estrutura básica de diretórios

- `/home` → seus arquivos
- `/etc` → configurações do sistema
- `/var/log` → logs
- `/usr/bin` → comandos do sistema
- `/tmp` → arquivos temporários

### 1.2 Comandos essenciais

**Navegação e manipulação:**
- `ls`, `cd`, `pwd`, `mkdir`, `rm`
- `cp`, `mv`, `touch`

**Permissões:**
- `chmod`, `chown`

**Processamento de texto:**
- `grep`, `sed`, `awk`

**Gerenciamento de processos:**
- `ps`, `kill`, `top`

---

## MÓDULO 1 — EXERCÍCIOS

### Exercício 1: Criação de estrutura de pastas
```bash
# Crie uma pasta chamada automacao dentro do seu home
mkdir ~/automacao
```

### Exercício 2: Criação de arquivos
```bash
# Dentro dela, crie 3 arquivos
touch ~/automacao/a.log ~/automacao/b.log ~/automacao/c.log
```

### Exercício 3: Permissões
```bash
# Dê permissão de execução no arquivo b.log
chmod +x ~/automacao/b.log
```

### Exercício 4: Busca com grep
```bash
# Pesquise dentro da pasta /etc a palavra "network"
grep -R "network" -n /etc 2>/dev/null
```

### Exercício 5: Substituição com sed
```bash
# Use sed para substituir "hello" por "world" dentro de um arquivo
echo "hello world" > ~/automacao/teste.txt
sed -i 's/hello/ola/' ~/automacao/teste.txt
cat ~/automacao/teste.txt
```

---

## MÓDULO 2 — MASTERCLASS EM SYSTEMD

### 2.1 Criando um serviço do zero

**Estrutura básica de um arquivo .service:**

```ini
[Unit]
Description=Meu Serviço
After=network.target

[Service]
ExecStart=/usr/bin/python3 /caminho/bot.py
WorkingDirectory=/caminho
Restart=always
User=seu_usuario

[Install]
WantedBy=multi-user.target
```

### 2.2 Comandos principais

```bash
systemctl start serviço       # Inicia o serviço
systemctl stop serviço        # Para o serviço
systemctl restart serviço     # Reinicia o serviço
systemctl daemon-reload       # Recarrega configurações
systemctl enable serviço      # Habilita na inicialização
systemctl status serviço      # Verifica status
journalctl -u serviço -f      # Acompanha logs em tempo real
```

### 2.3 Sandbox SystemD (Segurança)

```ini
ProtectSystem=yes    # Protege /usr, /boot, /efi
ProtectHome=yes      # Protege /home
PrivateTmp=yes       # /tmp privado
NoNewPrivileges=yes  # Sem escalação de privilégios
```

**Limites de recursos:**
```ini
LimitMEMLOCK=64M
LimitNOFILE=1024
CPUQuota=50%
MemoryLimit=512M
```

---

## MÓDULO 2 — EXERCÍCIOS

### Exercício 1: Script de relógio

Crie o script:
```bash
nano ~/automacao/relogio.sh
```

Conteúdo:
```bash
#!/bin/bash
while true; do
   date
   sleep 2
done
```

Dê permissão de execução:
```bash
chmod +x ~/automacao/relogio.sh
```

### Exercício 2: Criar serviço SystemD

Crie o arquivo de serviço:
```bash
sudo nano /etc/systemd/system/relogio.service
```

Conteúdo (substitua USER pelo seu usuário):
```ini
[Unit]
Description=Relogio de Teste

[Service]
ExecStart=/home/USER/automacao/relogio.sh
Restart=always
User=USER

[Install]
WantedBy=multi-user.target
```

### Exercício 3: Ativar e monitorar

```bash
# Recarregue as configurações
sudo systemctl daemon-reload

# Inicie o serviço
sudo systemctl start relogio

# Veja o status
sudo systemctl status relogio

# Acompanhe os logs
journalctl -u relogio -f
```

**Para parar:**
```bash
sudo systemctl stop relogio
```

---

## MÓDULO 3 — AMBIENTES VIRTUAIS PYTHON (VENV)

### 3.1 Criando um venv

```bash
python3 -m venv venv
```

### 3.2 Ativando

```bash
source venv/bin/activate
```

### 3.3 Instalando pacotes

```bash
pip install pandas numpy requests
```

### 3.4 Executando Python do venv sem ativar

```bash
/caminho/completo/venv/bin/python script.py
```

### 3.5 Desativando

```bash
deactivate
```

### 3.6 Exportando dependências

```bash
pip freeze > requirements.txt
```

### 3.7 Instalando de requirements.txt

```bash
pip install -r requirements.txt
```

---

## MÓDULO 3 — EXERCÍCIOS

### Exercício 1: Criar venv

```bash
cd ~/automacao
python3 -m venv venv
```

### Exercício 2: Ativar e instalar pandas

```bash
source venv/bin/activate
pip install pandas
```

### Exercício 3: Script Python com pandas

Crie o arquivo:
```bash
nano ~/automacao/teste_pandas.py
```

Conteúdo:
```python
import pandas as pd

df = pd.DataFrame({
    "nome": ["João", "Maria", "Pedro"],
    "idade": [25, 30, 35],
    "cidade": ["SP", "RJ", "BH"]
})

print(df)
print(f"\nMédia de idade: {df['idade'].mean()}")
```

### Exercício 4: Executar usando venv

```bash
# Método 1: com venv ativado
source ~/automacao/venv/bin/activate
python teste_pandas.py

# Método 2: sem ativar
~/automacao/venv/bin/python ~/automacao/teste_pandas.py
```

---

## MÓDULO 4 — DIAGNÓSTICO E SOLUÇÃO DE PROBLEMAS

### 4.1 Erros comuns

#### ❌ ModuleNotFoundError
**Causa:** Pacote não instalado no ambiente correto

**Solução:**
```bash
# Verifique qual Python está usando
which python3

# Instale no venv correto
~/automacao/venv/bin/pip install nome_pacote
```

#### ❌ Permission denied
**Causa:** Falta de permissões de execução

**Solução:**
```bash
chmod +x arquivo.sh
# ou
chmod 755 arquivo.sh
```

**No SystemD:** Verifique sandbox e User=

#### ❌ Service restart loop
**Causa:** Erro interno fazendo o serviço crashar

**Solução:**
```bash
# Veja os logs
journalctl -u nome_servico -f -n 50

# Teste o script manualmente
/caminho/completo/script.sh
```

### 4.2 Comandos essenciais de troubleshooting

```bash
# Ver últimas linhas do log
journalctl -u serviço -e

# Acompanhar log em tempo real
journalctl -u serviço -f

# Ver últimas N linhas
journalctl -u serviço -n 50

# Buscar palavra em logs
journalctl -u serviço | grep -i erro

# Ver logs de sistema
tail -f /var/log/syslog

# Status detalhado do serviço
systemctl status serviço -l
```

---

## MÓDULO 4 — EXERCÍCIOS

### Exercício 1: Simular erro de importação

Crie script com erro:
```bash
nano ~/automacao/script_erro.py
```

Conteúdo:
```python
import pacote_que_nao_existe

print("Este print nunca será executado")
```

Execute manualmente:
```bash
python3 ~/automacao/script_erro.py
```

### Exercício 2: Criar serviço com erro

```bash
sudo nano /etc/systemd/system/teste_erro.service
```

Conteúdo:
```ini
[Unit]
Description=Teste de Erro

[Service]
ExecStart=/usr/bin/python3 /home/USER/automacao/script_erro.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Exercício 3: Diagnosticar

```bash
sudo systemctl daemon-reload
sudo systemctl start teste_erro

# Veja o erro
journalctl -u teste_erro -n 30

# Corrija instalando o módulo ou ajustando o código
sudo systemctl stop teste_erro
```

---

## MÓDULO 5 — AUTOMATIZAÇÃO AVANÇADA

### 5.1 Executando comandos em loop

```bash
# Executa comando a cada 1 segundo
watch -n1 comando

# Exemplo: monitorar processos Python
watch -n2 'ps aux | grep python'
```

### 5.2 Scripts com log automático

```bash
# Redireciona stdout e stderr para arquivo
./script.sh >> log.txt 2>&1

# Com timestamp
./script.sh 2>&1 | while IFS= read -r line; do echo "$(date '+%Y-%m-%d %H:%M:%S') $line"; done >> log.txt
```

### 5.3 Variáveis de ambiente

```bash
# Definir variável
export TOKEN=abc123
export API_KEY=xyz789

# Usar no script
echo $TOKEN

# Tornar permanente (adicione no ~/.bashrc)
echo 'export TOKEN=abc123' >> ~/.bashrc
```

### 5.4 Cron jobs

```bash
# Editar crontab
crontab -e

# Sintaxe: minuto hora dia mês dia_semana comando
# * * * * * comando

# Exemplos:
# A cada minuto
* * * * * /home/user/script.sh

# Todo dia às 8h
0 8 * * * /home/user/backup.sh

# Toda segunda às 9h30
30 9 * * 1 /home/user/relatorio.sh
```

---

## MÓDULO 5 — EXERCÍCIOS

### Exercício 1: Script com variável de ambiente

```bash
nano ~/automacao/check_env.sh
```

Conteúdo:
```bash
#!/bin/bash

if [ -z "$MEU_TOKEN" ]; then
    echo "ERRO: Variável MEU_TOKEN não está definida!"
    exit 1
else
    echo "Token encontrado: $MEU_TOKEN"
fi
```

Torne executável e teste:
```bash
chmod +x ~/automacao/check_env.sh

# Sem variável (deve dar erro)
./check_env.sh

# Com variável
export MEU_TOKEN=123456
./check_env.sh
```

### Exercício 2: Agendar no cron

```bash
crontab -e
```

Adicione (substitua USER):
```
* * * * * /home/USER/automacao/check_env.sh >> /home/USER/automacao/cron.log 2>&1
```

Aguarde 1 minuto e verifique:
```bash
cat ~/automacao/cron.log
```

**Remova depois:**
```bash
crontab -e
# Delete a linha ou comente com #
```

---

## MÓDULO 6 — NETWORK E DIAGNÓSTICO REMOTO

### Comandos essenciais

```bash
# Ver interfaces e IPs
ip a
ip addr show

# Ver rotas
ip route

# Portas e processos escutando
ss -tulpn
netstat -tulpn

# Teste de conectividade
ping google.com
ping -c 4 8.8.8.8

# Download/teste HTTP
curl -v https://google.com
curl -I https://api.exemplo.com

# Trace de rota
traceroute google.com
tracepath google.com

# DNS lookup
nslookup google.com
dig google.com
```

---

## MÓDULO 6 — EXERCÍCIOS

### Exercício 1: Descobrir seu IP

```bash
ip a | grep inet
```

### Exercício 2: Ver processos ouvindo portas

```bash
sudo ss -tulpn
```

### Exercício 3: Testar conectividade

```bash
# Ping
ping -c 4 google.com

# Teste HTTP detalhado
curl -v https://google.com
```

### Exercício 4: Traçar rota

```bash
traceroute google.com
```

### Exercício 5: Testar API

```bash
# GET simples
curl https://api.github.com

# Com headers
curl -H "Accept: application/json" https://api.github.com/users/github
```

---

## DESAFIOS FINAIS

### 🎯 Desafio 1: Bot automatizado com SystemD

Crie um bot Python que:
- Roda em loop infinito
- Registra logs com timestamp
- Usa venv próprio
- Roda como serviço SystemD
- Reinicia automaticamente em caso de erro

### 🎯 Desafio 2: Sistema de monitoramento

Crie um script que:
- Verifica uso de CPU e memória
- Salva em arquivo de log
- Envia alerta se passar de 80%
- Roda via cron a cada 5 minutos

### 🎯 Desafio 3: Deploy completo

Crie um processo completo:
1. Clone um repositório
2. Crie venv
3. Instale dependências
4. Configure serviço SystemD
5. Ative e monitore

---

## REFERÊNCIAS RÁPIDAS

### SystemD Service Template

```ini
[Unit]
Description=Descrição do Serviço
After=network.target

[Service]
Type=simple
User=usuario
WorkingDirectory=/caminho/projeto
ExecStart=/caminho/venv/bin/python /caminho/script.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Cron Syntax

```
┌───────────── minuto (0-59)
│ ┌───────────── hora (0-23)
│ │ ┌───────────── dia do mês (1-31)
│ │ │ ┌───────────── mês (1-12)
│ │ │ │ ┌───────────── dia da semana (0-6, 0=domingo)
│ │ │ │ │
* * * * * comando
```

### Permissões Comuns

```bash
chmod 644 arquivo.txt    # rw-r--r--
chmod 755 script.sh      # rwxr-xr-x
chmod 600 config.ini     # rw-------
chmod 700 pasta/         # rwx------
```

---

## 📚 MATERIAL COMPLEMENTAR

Para aprofundar seus estudos:
- `man systemd.service` - Manual completo do SystemD
- `man cron` - Manual do Cron
- `man bash` - Manual do Bash
- `/usr/share/doc/` - Documentação local dos pacotes

---

**Apostila criada para automatizadores e DevOps**  
*Versão 1.0 - Material de estudo e referência*
