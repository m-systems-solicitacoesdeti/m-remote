# Compilações futuras com GitHub Actions

Esta pasta guarda, no futuro, as automações de compilação do M-Remote.

Por enquanto ela contém somente este texto. Nenhum workflow está ativo, para não gerar erro nem gasto de minutos gratuitos antes de existir código para compilar.

## O que será automatizado depois

- Compilar o aplicativo para computador a partir de uma versão marcada com tag.
- Compilar o aplicativo para celular, começando pela plataforma mais usada pela equipe.
- Publicar os arquivos gerados na área de releases do repositório.
- Rodar testes automáticos a cada alteração enviada ao repositório.

## Regras para quando os workflows forem criados

- Segredos de compilação e assinatura ficam no cofre de segredos do GitHub Actions, nunca no código.
- Chave de assinatura de aplicativo nunca entra no repositório.
- Workflow novo entra primeiro em teste manual, e só depois passa a rodar sozinho.
- Cada release publicada indica a versão, o que mudou e o código-fonte correspondente, conforme a licença aplicável.
- Se a compilação falhar, nenhuma versão parcial é publicada como oficial.
