# App Jogo da Velha

Aplicativo mobile desenvolvido em **.NET MAUI** que implementa o clássico jogo da velha em uma grade 3×3.

## Sobre o aplicativo

O app permite que dois jogadores alternem entre **X** e **O** ao tocar nos botões da grade. A interface foi construída com XAML, utilizando `Grid` para organizar os nove botões e estilos visuais com gradiente.

### Funcionalidades

- Grade 3×3 interativa com alternância automática entre X e O
- Verificação de vitória na primeira linha (implementação parcial)
- Preenchimento de matriz bidimensional a partir dos cliques na grade
- Alerta visual ao detectar vitória (`DisplayAlert`)

### Estrutura do projeto

```
AppJogoDaVelha/
├── MainPage.xaml(.cs)      # Tela principal do jogo
├── AppShell.xaml(.cs)      # Navegação Shell
├── MauiProgram.cs          # Configuração do app
├── Platforms/              # Código específico por plataforma
└── Resources/              # Fontes, ícones, estilos e splash
```

## Tecnologias utilizadas

- .NET MAUI (.NET 10)
- XAML e code-behind (C#)
- `Grid`, `Button`, `LinearGradientBrush`
- Matrizes bidimensionais e `foreach` em coleções visuais

## Como compilar e executar

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Workload MAUI instalada: `dotnet workload install maui`
- Visual Studio 2022 (17.12+) com suporte a MAUI **ou** VS Code com extensões .NET

### Comandos

```bash
# Compilar
dotnet build AppJogoDaVelha.slnx

# Executar no Windows
dotnet run --project AppJogoDaVelha/AppJogoDaVelha.csproj -f net10.0-windows10.0.19041.0

# Executar no Android (com emulador ou dispositivo conectado)
dotnet build AppJogoDaVelha/AppJogoDaVelha.csproj -t:Run -f net10.0-android
```

No Visual Studio, abra o arquivo `AppJogoDaVelha.slnx`, selecione o alvo (Windows Machine, Android Emulator, etc.) e pressione **F5**.

## Conteúdos aprendidos

- Introdução ao ecossistema **.NET MAUI** e criação de projetos multiplataforma
- Construção de interfaces com **XAML**: layouts, estilos e recursos visuais
- Uso do controle **Grid** para posicionar elementos em linhas e colunas
- Tratamento de **eventos de clique** em botões com code-behind
- Manipulação de **estruturas de dados** (matriz `string[,]`) para representar o estado do jogo
- Iteração sobre filhos de um layout com `foreach` e pattern matching (`is Button`)
- Uso de `DisplayAlert` para feedback ao usuário
- Depuração com `Debug.WriteLine`

## Observações

O projeto contempla exercícios pendentes indicados no código: verificação completa de vitórias (linhas, colunas e diagonais), detecção de empate e reinício do jogo.
