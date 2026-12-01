# Preparação para GitLab DNIT — ControlEquipe

## Escopo e base

- Repositório: `corregedoria-dnit/ControlEquipe`
- Branch-base adotada: `main`
- Commit de referência: `2f9c19f2350aed479a5a6863e65707083ec2d1fd`
- Esta preparação preserva o código funcional existente e não executa alterações no banco.

## Estrutura encontrada em main

```text
/
├── README.md
└── index.html
```

## Situação técnica identificada

- A aplicação está concentrada em `index.html`.
- A interface usa Vue 2 e Bootstrap por CDN.
- O navegador inicializa o cliente Supabase diretamente e realiza leitura, inclusão, atualização e exclusão na tabela `equipe`.
- A aplicação também usa a funcionalidade Realtime do Supabase para sincronização entre abas/usuários.
- Não foram encontrados backend/API próprio, scripts SQL, Dockerfile, `.gitlab-ci.yml`, gerenciador de dependências, testes automatizados ou configuração de servidor web neste repositório.
- A configuração atual contém endereço e chave publicável do projeto Supabase. Esses valores não devem ser reaproveitados no ambiente DNIT.

## Destino dos arquivos no GitLab

| Arquivo no GitHub | Caminho no projeto GitLab | Tratamento |
|---|---|---|
| `index.html` | `/index.html` | Código principal; precisa substituir as chamadas Supabase pela API institucional antes da homologação integrada. |
| `README.md` | `/README.md` | Levar e atualizar com instruções de execução, arquitetura e variáveis de ambiente. |

## Integração a definir

Como o banco será criado pelo aplicativo institucional próprio, a aplicação deverá consumir um serviço/API autorizado, em vez de acessar diretamente o Supabase ou o banco.

Para preservar as funcionalidades existentes, o contrato da API deverá cobrir pelo menos:
- listar membros/equipe;
- consultar e gravar dados cadastrais, preferências, períodos de férias, processos e observações;
- atualizar o status de uma tarefa/processo;
- excluir registros;
- informar como a atualização de dados será sincronizada entre usuários, já que o Realtime atual é específico do Supabase.

Também será necessário definir autenticação, autorização por perfil, CORS, URL-base por ambiente, auditoria e tratamento de erros.

## Esteira e implantação

A esteira definitiva ainda não foi criada. Não há build Node no repositório; o arquivo atual é HTML servido diretamente e depende de bibliotecas CDN. A configuração de CI/CD e o servidor de publicação devem ser escolhidos conforme o padrão homologado pela CGTI/DNIT.

O código pode ser espelhado no GitLab para controle de versão e análise, mas não deve ser promovido para homologação integrada ou produção até que:
1. a API institucional esteja disponível e documentada;
2. as chamadas de leitura e escrita sejam migradas;
3. a autenticação e as permissões sejam validadas;
4. o mecanismo de sincronização seja definido;
5. os testes de regressão sejam executados.

Não versionar credenciais, senhas, tokens nem URLs de conexão com banco.
