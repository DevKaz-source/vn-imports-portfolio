# Validação da edição de portfólio

## Saneamento em 08/12/2026

Linux, Node.js **24.22.3** e npm **11.21.3**, em diretórios locais sem serviços comerciais.

| Verificação            | Antes, em `8f5fada`                                                                                  | Depois, na branch de saneamento                                     |
| ---------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Lint e TypeScript      | Aprovados                                                                                            | Aprovados                                                           |
| Vitest                 | 34 aprovados; os dois novos testes de regressão falharam contra o código original                    | 36 aprovados, em 5 arquivos, incluindo a migração SQL de referência |
| Build                  | A compilação terminou, mas o comando saiu com status 1 no controle de segurança do Next.js 16.4.3    | Aprovado com Next.js 16.4.5                                         |
| Auditoria npm completa | 21 registros no relatório npm (15 críticos, 3 altos, 3 moderados, contando dependências transitivas) | 0 informados; também 0 na auditoria somente de produção             |
| Playwright             | Não repetido na linha de base, que não passou em `npm run build`                                     | 5 aprovados com Chromium 153.0.8010.0                               |
| Scanner de publicação  | Aprovado                                                                                             | Aprovado; o scanner não certifica ausência de segredos              |

As duas regressões são: recuperação de um pedido demo antigo que ainda tinha pagamento local em `created` e corrida entre remoção de produto e reserva de estoque. Novos pedidos gravam reserva, pedido e identificador demonstrativo em uma transação de arquivo. Repetições de pedidos legados corrigem somente o estado local quando ainda está pendente. A remoção verifica referências na mesma transação que altera catálogo e histórico. Nenhuma mudança foi feita no caminho comercial de referência.

Em [main](https://github.com/DevKaz-source/vn-imports-portfolio/actions/runs/40723028377) e no [PR #9](https://github.com/DevKaz-source/vn-imports-portfolio/actions/runs/46828366874), o GitHub informou nas anotações que a conta estava bloqueada por faturamento e não iniciou o job. São ocorrências históricas, distintas do erro local de build. O [CI do PR #10](https://github.com/DevKaz-source/vn-imports-portfolio/actions/runs/48182167378) e seu [run de push](https://github.com/DevKaz-source/vn-imports-portfolio/actions/runs/48182149264) voltaram a registrar o mesmo bloqueio, sem executar os testes remotos. O proprietário precisa confirmar a situação da conta no GitHub antes de usar selos de CI. [Runners hospedados padrão em repositórios públicos são gratuitos](https://docs.github.com/en/actions/concepts/billing-and-usage); o aviso não estabelece cobrança devida.

Os testes de navegador gravam capturas em `test-results/`, sem sobrescrever as imagens de divulgação versionadas. A demo continua restrita a um processo local com dados fictícios. Não foram validados Windows, armazenamento concorrente entre processos, hospedagem pública da aplicação, nem serviços financeiros ou de frete comerciais. Para divulgação, prefira capturas ou vídeo; confirme direitos sobre a identidade visual.

## Histórico de validação

Verificação local realizada em **28/10/2026**, em Linux, com Node.js 24.22.1, Next.js 16.4.3 e Chromium 153.0.8010.0.

| Verificação                              | Resultado                                                                    |
| ---------------------------------------- | ---------------------------------------------------------------------------- |
| Instalação com `npm ci`                  | Concluída com o lockfile versionado                                          |
| Scanner de publicação                    | Nenhum arquivo privado ou padrão comum de credencial nos arquivos rastreados |
| Credenciais locais geradas               | Nenhuma ocorrência nos arquivos selecionados para publicação                 |
| Auditoria npm, incluindo desenvolvimento | 0 vulnerabilidades informadas                                                |
| ESLint e TypeScript                      | Aprovados                                                                    |
| Vitest                                   | 34 testes aprovados, em 5 arquivos                                           |
| Build de produção                        | Aprovado                                                                     |
| Playwright                               | 5 cenários aprovados                                                         |

Os cenários de navegador cobrem vitrine em desktop e mobile, produto, sacola, checkout demonstrativo, acesso privado ao pedido e administração com upload e estoque. Incluem verificações automatizadas de acessibilidade com axe nas telas exercitadas; isso não substitui uma avaliação manual completa.

Os quatro testes específicos desta edição verificam a recusa do modo comercial, a restrição de hospedagem com arquivos locais, a ausência de consulta externa de CEP e o bloqueio do webhook comercial. As capturas do README mostram apenas o catálogo ilustrativo; a captura desktop usa o enquadramento inicial da página para manter o arquivo leve.

O relatório de dependências está em [audit-portfolio.json](audit-portfolio.json). A auditoria representa o banco de avisos disponível na data da execução, não uma garantia permanente. O aviso de descontinuação do ESLint 9 permanece; a versão é mantida por compatibilidade com os plugins instalados.

Não foram testados pagamentos reais, serviços comerciais externos ou instalação no Windows. O CI configurado em `.github/workflows/quality.yml` executa suas próprias verificações; consulte a aba Actions para o resultado de cada commit.
