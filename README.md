# BSF Microservice Template

## 🧩 Descrição
O **BSF Microservice Template** é um template de microserviço .NET padronizado utilizado pela Bemol Serviços Financeiros.  
Ele gera automaticamente uma estrutura consistente com:

- Solution na raiz  
- Folders `src` e `test`  
- Namespaces padronizados com `RootNamespace`  
- Projetos separados por camadas  
- Padrão ideal para microservices em .NET

---

## 🚀 Instalação do Template

### ✔ 1. Instalar via arquivo ZIP (recomendado)

```bash
dotnet new install .\bsf-microservice-template.zip
```

Linux/Mac:

```bash
dotnet new install ./bsf-microservice-template.zip
```

---

### ✔ 2. Instalar via pasta local

```bash
dotnet new install .\
```

---

## ❌ Como desinstalar o template

```bash
dotnet new uninstall BSF.Microservice.Template
```

Ou:

```bash
dotnet new uninstall C:\Workspace\bsf-microservice-template
```

---

## 🔄 Atualizar o template

```bash
dotnet new uninstall BSF.Microservice.Template
dotnet new install .\bsf-microservice-template.zip
```

---

## 🏗 Criar um novo microserviço

```bash
dotnet new bsf-svc -n NomeDoServico
```

Exemplo:

```bash
dotnet new bsf-svc -n CorrespondentBankOperations
```

---

## 📁 Estrutura Gerada

```
CorrespondentBankOperations/
  CorrespondentBankOperations.sln
  src/
    Domain/
    Infrastructure.Data/
    Infrastructure.Adapter/
    Presentation.Application/
  test/
    CorrespondentBankOperations.Test/
```

---

## 🧠 Como funciona a substituição de nomes

Tudo que contém `ProjectTemplate` será substituído pelo nome informado:

```
dotnet new bsf-svc -n CorrespondentBankOperations
```

→ Gera:

- `CorrespondentBankOperations.Domain`
- `CorrespondentBankOperations.Infrastructure.Data`
- `CorrespondentBankOperations.Presentation.Application`
- `CorrespondentBankOperations.Test`
- `CorrespondentBankOperations.sln`

---

## 🛠 Comandos úteis

Listar templates:

```bash
dotnet new list
```

Ajuda:

```bash
dotnet new bsf-svc --help
```

Forçar criação:

```bash
dotnet new bsf-svc -n NomeDoServico --force
```

---

## 🧪 Testar o template

```bash
mkdir teste-template
cd teste-template
dotnet new bsf-svc -n TesteService
```

Verifique:

✔ Solution correta  
✔ `src` e `test`  
✔ Namespaces corretos  
✔ Test com prefixo correto  

---

## 📩 Suporte
Em caso de dúvidas, consulte o time responsável.
