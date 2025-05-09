## Python

workshop ディレクトリ直下 (.env.sample ファイルと同じ階層) にファイル: `.env` を追加し、以下の内容を追記します。

```
MODEL_DEPLOYMENT_NAME="gpt-4o"
BING_CONNECTION_NAME="groundingwithbingsearch"
PROJECT_CONNECTION_STRING="eastus2.api.azureml.ms;1b3190c4-138d-4ddf-8b9c-832ec58ddf2b;rg-cogbot-46-event;agent-workshop-cogbot46"
AZURE_TENANT_ID=1982bd18-2869-4bf4-aef9-ea424e027cba
AZURE_CLIENT_ID=a0d69c2a-16b3-4f2f-b15d-c5efbcee9b46
AZURE_CLIENT_SECRET=GFA8Q~ABr9pfEwbSl1YX6jueET4sIhJzzlQ-4ciH
```

## C#

ワークスペースのルートからディレクトリの移動

```
cd AgentWorkshop.Client/
```

secrets の登録をするために以下のコマンドをセット:

```
dotnet user-secrets set "ConnectionStrings:AiAgentService" "eastus2.api.azureml.ms;1b3190c4-138d-4ddf-8b9c-832ec58ddf2b;rg-cogbot-46-event;agent-workshop-cogbot46" --project "AgentWorkshop.Client.csproj" 
dotnet user-secrets set "Azure:ModelName" "gpt-4o" --project "AgentWorkshop.Client.csproj"
dotnet user-secrets set "AZURE_TENANT_ID" "1982bd18-2869-4bf4-aef9-ea424e027cba" --project "AgentWorkshop.Client.csproj" 
dotnet user-secrets set "AZURE_CLIENT_ID" "a0d69c2a-16b3-4f2f-b15d-c5efbcee9b46" --project "AgentWorkshop.Client.csproj" 
dotnet user-secrets set "AZURE_CLIENT_SECRET" "GFA8Q~ABr9pfEwbSl1YX6jueET4sIhJzzlQ-4ciH" --project "AgentWorkshop.Client.csproj" 
```

Program.cs を変更

```csharp
// AIProjectClient projectClient = new(projectConnectionString, new DefaultAzureCredential());

var credentials = new ClientSecretCredential(
    configuration["AZURE_TENANT_ID"],
    configuration["AZURE_CLIENT_ID"],
    configuration["AZURE_CLIENT_SECRET"]
);

AIProjectClient projectClient = new(projectConnectionString, credentials);
```

