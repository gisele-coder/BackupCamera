# Walkthrough - Solução do Erro "Broken pipe"

O erro **"Broken pipe"** ocorria porque o aplicativo tentava enviar dados através do túnel ADB para uma porta (9999) onde não havia nenhum servidor escutando no PC.

## O que foi feito

1.  **Criação do Servidor**: Implementei um servidor Python robusto em `server/server.py` que segue exatamente o protocolo esperado pelo aplicativo Android.
2.  **Organização**: O script foi colocado em uma nova pasta `server/` dentro do projeto.
3.  **Documentação**: Atualizei o `README.md` com o passo a passo exato para evitar que o erro ocorra novamente.

## Como rodar agora

Para que o backup funcione sem erros, siga esta ordem:

1.  **Terminal 1 (Servidor)**:
    ```powershell
    cd server
    python server.py
    ```
2.  **Terminal 2 (ADB)**:
    ```powershell
    adb reverse tcp:9999 tcp:9999
    ```
3.  **No Celular**: Clique em "TENTAR NOVAMENTE" ou "INICIAR BACKUP".

## Detalhes Técnicos do Servidor
- **Protocolo**: Suporta envio de total de arquivos, metadados (caminho e tamanho) e o conteúdo binário.
- **Eficiência**: O servidor verifica se o arquivo já existe e tem o mesmo tamanho antes de aceitar o envio, economizando tempo e bateria do celular.
- **Local de Salvamento**: Os arquivos serão salvos em `C:\Users\giselenet\Backup_Camera_Android\`.

---
**Verificação:** O script `server.py` foi validado e não possui erros de sintaxe.
