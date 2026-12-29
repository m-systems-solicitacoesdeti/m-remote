# Segurança do M-Remote

Regras básicas para quem desenvolve, instala ou opera o M-Remote.

## Nunca publicar

Nada disto pode entrar neste repositório, em imagem, em texto ou em anexo:

- Senhas de máquinas, de usuários ou do painel.
- Chaves privadas de servidor, de assinatura de aplicativo ou de acesso.
- Tokens, códigos de verificação e links de acesso.
- Arquivos de configuração reais de qualquer local atendido.
- IDs reais de máquinas.
- Endereços internos, nomes de rede ou dados de clientes e pessoas atendidas.
- Capturas de tela que mostrem IDs, senhas ou dados pessoais.

Na documentação e nos testes, use somente exemplos fictícios, claramente marcados como exemplo.

## Configuração é tratada como senha

Arquivo de configuração que contém chave de acesso vale como senha:

- Guarde em local seguro, com acesso restrito.
- Transfira somente por meio seguro e controlado.
- Não envie por aplicativo de mensagem comum.
- Se uma chave vazar, troque a chave e revise os acessos recentes.

## Servidor de identificação e relay

- Firewall fechado por padrão. Abra somente as portas necessárias.
- Nada de DMZ e nada de painel administrativo exposto na internet.
- Relay restrito por chave, para não ser usado por terceiros.
- Mantenha o sistema da máquina do servidor atualizado.
- Faça backup da configuração e das chaves em local seguro, fora do repositório.
- Acompanhe o histórico de acessos e investigue qualquer acesso desconhecido.

## Contas e permissões

- Cada pessoa da equipe tem seu próprio login. Conta compartilhada não é permitida.
- Contas são criadas e liberadas pelo administrador. Não há cadastro aberto.
- Cada login enxerga somente as máquinas que precisa atender.
- Ao sair uma pessoa da equipe, desative o login dela no mesmo dia.
- Use senhas fortes e, quando disponível, verificação em duas etapas.

## Instalação nas máquinas

- Instale somente a versão oficial publicada nas releases deste projeto.
- Confira a origem do instalador antes de executar.
- Mantenha o agente atualizado, para receber correções de segurança.
- Remova o agente de máquinas que não serão mais atendidas.

## Relato de problema de segurança

Se encontrar uma falha de segurança, não publique os detalhes em local aberto antes da correção. Avise o mantenedor do projeto por canal privado, com uma descrição simples do problema e de como reproduzir, sem incluir senhas ou dados reais.
