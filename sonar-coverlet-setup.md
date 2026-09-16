# SonarQube & Coverlet Setup

Foi finalizada a configuração para analisar a cobertura de código com SonarQube usando o Coverlet. 
Abaixo está o resumo das alterações e como você deve proceder para rodar as análises na sua máquina.

## O que foi alterado

- **[docker-compose.yml](../repo/docker-compose.yml)**: 
  - Adicionado o serviço do SonarQube na porta `9000`.
  - Adicionados os respectivos `volumes` para não perder dados entre restarts.
- **[run-sonar.ps1](../repo/run-sonar.ps1)**:
  - Criado um novo script em PowerShell responsável por coordenar a execução das análises.
  - Ele se encarrega de instalar o scanner globalmente (`dotnet-sonarscanner`), rodar o `dotnet test` com Coverlet habilitado (`opencover` format), e enviar os relatórios pro SonarQube.

## Como Validar na Prática

Siga os passos abaixo no seu terminal para começar a monitorar a cobertura.

### 1. Iniciar o SonarQube

Suba o novo container com o docker-compose:
```powershell
docker-compose up -d sonarqube
```
> [!NOTE]
> O SonarQube pode levar alguns instantes (1 a 2 minutos) até estar totalmente pronto.

### 2. Primeiro Acesso e Geração do Token

1. Acesse **[http://localhost:9000](http://localhost:9000)**
2. Entre com usuário **`admin`** e senha **`admin`** (ele vai pedir para você trocar a senha no primeiro acesso).
3. Vá em "My Account" -> "Security" -> "Generate Tokens" e crie um novo token.
4. (Opcional) Crie o projeto manualmente e configure-o, ou deixe que o próprio script crie ao enviar (com a project key `SIAES.API`).

### 3. Rodar a Cobertura de Testes

De posse do token gerado, abra o PowerShell na raiz do repositório (`tech-challenge/repo/`) e rode o script:

```powershell
.\run-sonar.ps1 -SonarToken "SEU_TOKEN_AQUI"
```

O script fará o build da aplicação, executará seus UnitTests e IntegrationTests, irá gerar um report e publicá-lo diretamente no seu SonarQube.
Após a mensagem de sucesso no console, você poderá recarregar o dashboard `http://localhost:9000` para conferir suas métricas de cobertura de código!
