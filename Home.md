Welcome to the pokedex-flutter wiki!

## Primeira aula

### Criação do projeto

- Criar projeto flutter
```
flutter create meu_projeto
```

- Abrir a pasta do projeto
```
cd meu_projeto
```

- Inicializar o Git no projeto
```
git init
```

- Verificar as alterações no projeto
```
git status
```

- Adicionar todos os arquivos alterados no commit
```
git add .
```

- Criar commit
```
git commit -m "Create project"
```

### Montar a estrutura principal

- `data`
  - `repositories`: implementações do contrato dos repositories do projeto
- `domain`
  - `entities`: entidades usadas nas classes de presenter
  - `usecases`: classes de comunicação entre as stores e os repositories
  - `repositories`: contratos de repositorios do projeto
- `presenter`
  - `pages`: telas
  - `stores`: controladores das telas
  - `widgets`: componentes
