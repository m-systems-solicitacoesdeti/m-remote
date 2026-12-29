# Roteiro do MVP do M-Remote

Plano em etapas, do piloto pequeno até o uso amplo. Cada etapa só avança depois de aprovada na anterior.

## Etapa 1: base e documentação

- Definir nome, arquitetura e regras de segurança.
- Preparar o repositório público com documentação inicial.
- Desenhar o painel para computador e celular, com dados de exemplo.
- Definir a rota do servidor com custo zero, em máquina própria sempre ligada.

Estado: em andamento.

## Etapa 2: servidor do piloto

- Confirmar IP público sem CGNAT no local escolhido.
- Subir o servidor de identificação e relay na máquina sempre ligada.
- Configurar endereço dinâmico gratuito, quando o IP não for fixo.
- Redirecionar somente as portas necessárias e fechar o restante no firewall.
- Restringir o relay por chave e testar de fora da rede local.

## Etapa 3: piloto em poucas máquinas

- Instalar o agente em 2 máquinas de teste.
- Testar acesso sem supervisão, inclusive depois de reiniciar.
- Testar mouse, teclado e qualidade da imagem.
- Testar a conexão pelo celular.
- Conferir lista de máquinas, status, favoritos, recentes e histórico.
- Manter a ferramenta de acesso atual instalada como reserva durante todo o piloto.

Critério de aprovação: conectar de forma estável, sem ajuda de quem está no local, e com histórico registrado corretamente.

## Etapa 4: painel e logins

- Login separado para cada pessoa da equipe.
- Máquinas organizadas por grupo ou local, com nome amigável.
- Favoritos e recentes separados por login.
- Busca de máquinas e status online ou offline.
- Histórico de acessos consultável pelo administrador.

## Etapa 5: aplicativos com a marca M-Remote

- Aplicativo para computador com instalador próprio e configuração automática.
- Aplicativo para celular, começando pela plataforma mais usada pela equipe.
- Compilação automática com GitHub Actions e publicação nas releases.
- Publicação do código-fonte correspondente, conforme a licença AGPL 3.0 quando o núcleo for derivado de código sob essa licença.
- Chave de assinatura guardada como segredo, fora do repositório.

## Etapa 6: expansão

- Instalar nas demais máquinas, em grupos pequenos.
- Treinar a equipe de suporte no uso e nas regras de segurança.
- Definir rotina de atualização do agente e do servidor.
- Avaliar recursos seguintes: transferência de arquivos, copiar e colar entre máquinas, vários monitores, conversa e áudio.

## Fora do MVP

- Cadastro aberto de usuários.
- Cobrança ou planos pagos.
- Suporte a qualquer sistema operacional sem teste prévio no piloto.
- Remoção da ferramenta reserva antes da aprovação do piloto.
