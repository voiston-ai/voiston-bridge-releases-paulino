# Voiston Bridge — Paulino releases

Pacotes de release (.zip) da versão do Voiston Bridge para o Clinux do Instituto de Olhos Eduardo Paulino. Aqui não há código-fonte, só a hospedagem dos arquivos (o código fica no repositório privado `voiston-bridge`).

## Instalação em máquina nova

Jeito mais simples: baixe e abra o instalador de duplo clique
[`VoistonBridgeSetup-Paulino.exe`](https://github.com/voiston-ai/voiston-bridge-releases-paulino/releases/download/instalador/VoistonBridgeSetup-Paulino.exe).

Ou, no PowerShell, com o usuário do Windows que vai usar o Bridge e internet até o github.com:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Enum]::ToObject([Net.SecurityProtocolType], 3072); (New-Object Net.WebClient).DownloadFile('https://github.com/voiston-ai/voiston-bridge-releases-paulino/releases/latest/download/install.ps1', "$env:TEMP\install-bridge.ps1"); powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\install-bridge.ps1" -Client Paulino
```

Os dois baixam a versão mais recente, instalam em `%LOCALAPPDATA%\VoistonBridge\app`, ligam o início automático e abrem o Bridge. Quem já tem o Bridge se atualiza sozinho.

## Requisitos no Instituto

1. **Clinux** aberto normalmente; o card aparece quando a ficha do paciente ("Pacientes - Editar") está aberta.
2. **Firewall / antivírus:** liberar o `VoistonBridge.exe` para HTTPS (443) em `api.voiston.ai`, `app.voiston.ai`, `identitytoolkit.googleapis.com` (login) e, para atualizar, `api.github.com`, `github.com` e `objects.githubusercontent.com`.
3. **Login do Voiston:** cada médico configura o login uma vez (botão direito no ícone > "Configurar login do Voiston"). A conta precisa ser do Instituto Paulino.
