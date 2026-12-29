# M-Remote

Sistema próprio de acesso remoto, em desenvolvimento, para conectar e dar suporte a computadores de forma controlada, com servidor de conexão sob controle de quem opera o sistema.

> Estado atual: MVP em preparação e piloto planejado. Ainda não há versão pública para uso em produção. Este repositório guarda a documentação inicial e, nas próximas etapas, o código e as versões para baixar.

## O que o M-Remote pretende fazer

- Acesso remoto com controle de mouse e teclado.
- Acesso sem supervisão nas máquinas autorizadas, inclusive depois de reiniciar.
- Lista de máquinas organizada por grupo ou local, com nome amigável.
- Status online ou offline de cada máquina.
- Login separado para cada pessoa da equipe de suporte.
- Histórico de acessos, com quem acessou, qual máquina, data, horário e duração.
- Busca de máquinas pelo nome.
- Uso no computador e no celular.

## Uso no celular

O celular faz parte do produto desde o MVP, não é item para depois:

- Campo para conectar pelo ID da máquina.
- Acessos recentes e histórico.
- Máquinas favoritas, separadas por login.
- Busca de máquinas.
- Status online ou offline, nome amigável e identificação da máquina.
- Menu de ações por máquina.
- Navegação inferior simples, com conexão, conversa, compartilhamento de tela e configurações.

## Arquitetura resumida

O M-Remote é dividido em peças simples:

1. **Agente na máquina atendida**: roda no computador que será acessado e permite a conexão autorizada.
2. **Aplicativo de quem acessa**: usado no computador e no celular pela equipe de suporte.
3. **Servidor de identificação e relay**: ajuda as máquinas a se encontrarem e, quando a conexão direta não é possível, retransmite a sessão.
4. **Painel**: lista as máquinas, mostra status, favoritos, recentes e histórico, com login separado por pessoa.

Detalhes em [docs/arquitetura.md](docs/arquitetura.md).

## Servidor com custo zero

A rota inicial do piloto é custo zero e sem cadastro de cartão: o servidor de identificação e relay roda em uma máquina própria, sempre ligada, usando a internet já existente.

Para isso funcionar, é preciso confirmar antes:

- IP público de verdade, sem CGNAT.
- Redirecionamento somente das portas necessárias no roteador.
- Endereço dinâmico gratuito para acompanhar a troca de IP, quando o IP não é fixo.
- Firewall fechado por padrão e relay restrito por chave, para não virar relay aberto na internet.

Se essa rota não funcionar em um local, alternativas pagas ou em nuvem só entram com decisão expressa de quem mantém o projeto. Nada é contratado automaticamente.

## Papel do GitHub

O GitHub é a casa do código do M-Remote:

- Guarda o código e a documentação.
- Compila as versões com GitHub Actions, dentro dos limites gratuitos.
- Publica as versões para baixar na área de releases.
- Pode hospedar uma página simples de apresentação.

O GitHub não mantém o servidor de identificação e relay rodando 24 horas. Esse servidor continua na máquina própria sempre ligada.

## Licença

Parte do núcleo de acesso remoto pode ser derivada de código aberto licenciado sob a **AGPL 3.0**. Nesse caso, o código-fonte correspondente de qualquer versão modificada e distribuída será publicado neste repositório, conforme a licença exige, com os avisos de origem e de licença mantidos.

Antes de distribuir qualquer versão, confira a licença de cada componente incluído nela.

## Segurança

Nunca publique neste repositório:

- Senhas de máquinas ou de usuários.
- Chaves privadas, tokens ou códigos de acesso.
- Arquivos de configuração reais de qualquer local atendido.
- IDs reais de máquinas, endereços internos ou dados de clientes.

Use somente exemplos fictícios na documentação e nos testes. Veja [docs/seguranca.md](docs/seguranca.md).

## Roteiro

O plano do MVP e do piloto está em [docs/roteiro-mvp.md](docs/roteiro-mvp.md).
