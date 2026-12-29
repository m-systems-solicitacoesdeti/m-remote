# Arquitetura do M-Remote

Documento resumido da arquitetura prevista para o MVP. Ele descreve o desenho do sistema, sem endereços, chaves ou configurações reais.

## Peças do sistema

### 1. Agente na máquina atendida

- Roda no computador que será acessado.
- Inicia junto com o sistema, para permitir acesso sem supervisão nas máquinas autorizadas.
- Captura a tela e recebe comandos de mouse e teclado da sessão autorizada.
- Usa uma identidade própria da máquina, gerada na instalação.
- Não deve aceitar conexão sem autenticação válida.

### 2. Aplicativo de quem acessa

- Usado no computador e no celular pela equipe de suporte.
- Mostra a lista de máquinas, status, favoritos e acessos recentes.
- Permite conectar pelo ID ou tocando em uma máquina da lista.
- Cada pessoa entra com seu próprio login.

### 3. Servidor de identificação e relay

- Ajuda o aplicativo e o agente a se encontrarem na internet.
- Quando a conexão direta entre as duas pontas não é possível, retransmite a sessão pelo relay.
- Roda em máquina própria, sempre ligada, na rota inicial de custo zero.
- Fica atrás de firewall, com somente as portas necessárias redirecionadas.
- O relay deve aceitar somente clientes autorizados por chave, nunca ficar aberto para qualquer pessoa na internet.

### 4. Painel

- Lista as máquinas por grupo ou local, com nome amigável e status online ou offline.
- Guarda favoritos e acessos recentes separados por login.
- Registra o histórico de acessos: quem acessou, qual máquina, data, horário e duração.
- Contas são criadas e liberadas pelo administrador do sistema. Não há cadastro aberto.

## Fluxo de uma conexão

1. A pessoa da equipe entra no aplicativo com seu login.
2. Escolhe uma máquina da lista, dos favoritos, dos recentes ou informa o ID.
3. O servidor de identificação ajuda as duas pontas a se encontrarem.
4. Se a conexão direta falhar, a sessão passa pelo relay.
5. A máquina atendida só aceita a sessão depois da autenticação.
6. Ao encerrar, o acesso fica registrado no histórico.

## O que fica fora do GitHub

- O servidor de identificação e relay rodando. Ele fica na máquina própria sempre ligada.
- Senhas, chaves privadas, tokens e configurações reais.
- Dados de máquinas e de pessoas atendidas.

O GitHub guarda código, documentação e versões para baixar nas releases. A compilação das versões pode ser feita com GitHub Actions, dentro dos limites gratuitos.

## Licença do núcleo

Se o núcleo de acesso remoto for derivado de código aberto sob AGPL 3.0, o código-fonte correspondente de cada versão modificada e distribuída é publicado neste repositório, com avisos de origem e licença mantidos.
