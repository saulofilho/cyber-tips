# ❌ Dicas Técnicas de Segurança — Windows

## 🪟 Windows

### Dica #01
**Não desative o UAC (Controle de Conta de Usuário)**

🧠 Desativar o UAC pode permitir que programas maliciosos rodem com privilégios de administrador sem avisar o usuário.

---

### Dica #02
**Não rode `del /f /s /q C:\*.*`**

🧠 Esse comando deleta todos os arquivos do sistema. Pode inutilizar o Windows completamente.

---

### Dica #03
**Não execute arquivos `.exe` baixados de fontes duvidosas**

🧠 Mesmo que “pareçam inofensivos”, podem instalar trojans, keyloggers ou ransomwares.

---

### Dica #04
**Não desative o Windows Defender sem ter uma proteção substituta**

🧠 Desativar o antivírus embutido deixa o sistema vulnerável a ameaças básicas.

---

### Dica #05
**Não execute `reg delete HKLM\SOFTWARE /f`**

🧠 Esse comando remove chaves críticas do registro e pode tornar o Windows instável ou inutilizável.

---

### Dica #06
**Não edite o `hosts` manualmente para 'burlar' sites**

🧠 Alterações manuais podem ser usadas por malware para redirecionar tráfego para sites maliciosos.

---

### Dica #07
**Não use a conta 'Administrador' como usuário principal**

🧠 Você deve usar uma conta padrão e elevar privilégios apenas quando necessário.

---

### Dica #08
**Não desligue atualizações automáticas por completo**

🧠 Você pode perder patches de segurança críticos.

---

### Dica #09
**Não compartilhe a pasta `C:\Windows` em rede**

🧠 Isso pode dar acesso ao sistema inteiro.

---

### Dica #10
**Não instale drivers genéricos de sites não oficiais**

🧠 Drivers modificados podem conter rootkits ou malwares.
