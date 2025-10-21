# SistemaLoja

Bem-vindo ao SistemaLoja! Este projeto é um sistema de gerenciamento de loja desenvolvido em C# com .NET, focado em operações essenciais para lojas de pequeno e médio porte.

## Funcionalidades
- **Cadastro de Produtos**: Gerencie produtos com informações detalhadas.
- **Cadastro de Categorias**: Organize produtos por categorias.
- **Cadastro de Clientes**: Mantenha o registro dos clientes da loja.
- **Pedidos e Itens de Pedido**: Realize vendas, registre pedidos e seus itens.
- **Repositórios**: Camada de persistência para produtos e pedidos.
- **Conexão com Banco de Dados**: Gerencie a conexão e operações SQL.

## Integrantes do Projeto
- Victor Aranda - RM 99667
- Felipe Cortez - RM 99750

## Estrutura do Projeto
```
SistemaLoja/
├── Categoria.cs           # Modelo de categoria de produto
├── Cliente.cs             # Modelo de cliente
├── DatabaseConnection.cs  # Gerenciamento da conexão com o banco
├── Pedido.cs              # Modelo de pedido
├── PedidoItem.cs          # Modelo de item do pedido
├── PedidoRepository.cs    # Repositório de pedidos
├── Produto.cs             # Modelo de produto
├── ProdutoRepository.cs   # Repositório de produtos
├── Program.cs             # Ponto de entrada do sistema
├── SistemaLoja.csproj     # Projeto .NET
```

## Como Executar
1. **Pré-requisitos**:
   - .NET 9.0 SDK instalado
   - Banco de dados configurado (veja `Setup.sql` para estrutura inicial)
2. **Build**:
   ```powershell
   dotnet build SistemaLoja.csproj
   ```
3. **Execução**:
   ```powershell
   dotnet run --project SistemaLoja.csproj
   ```

## Banco de Dados
- O script `Setup.sql` contém a estrutura inicial do banco de dados.
- Configure a string de conexão em `DatabaseConnection.cs` conforme seu ambiente.

## Contribuição
1. Fork este repositório
2. Crie uma branch (`git checkout -b feature/nome-da-feature`)
3. Faça suas alterações
4. Envie um Pull Request

## Licença
Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## Contato
Dúvidas ou sugestões? Abra uma issue ou envie um e-mail para o mantenedor do projeto.

---
SistemaLoja © 2025