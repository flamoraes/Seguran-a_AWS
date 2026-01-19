# RELATÓRIO DE IMPLEMENTAÇÃO DE MEDIDAS DE SEGURANÇA

Data: 19/01/2025
Empresa: Abstergo Industries
Responsável: Flaviano Lima de Moraes

## Introdução
Este relatório apresenta o processo de implementação de ferramentas segurança AWS na empresa Abstergo Industries, realizado por Flaviano Lima de Moraes. O objetivo do projeto foi elencar 3 medidas de segurança em conjunto dos serviços da AWS, com a finalidade de realizar aumentar a segurança na empresa.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 medidas de segurança. A seguir, serão descritas as etapas da implementação:

Medida 1: Implementação de MFA (Multi-Factor Authentication) no IAM
- Foi configurado o uso obrigatório de autenticação multifator (MFA) para todos os usuários do IAM, garantindo que o acesso ao console AWS exigisse uma segunda camada de verificação.
- A política de segurança foi atualizada para impedir login sem MFA, reduzindo riscos de acesso indevido em caso de credenciais comprometidas.
- Usuários receberam instruções para registrar dispositivos físicos ou aplicativos autenticadores, como AWS MFA ou Google Authenticator.

Medida 2: Criação e Aplicação de Políticas IAM com Princípio do Menor Privilégio
- Foram revisadas todas as permissões existentes e substituídas por políticas personalizadas seguindo o princípio do menor privilégio.
- Cada função e usuário passou a ter acesso apenas aos recursos estritamente necessários para suas atividades.
- Perfis de acesso foram reorganizados utilizando IAM Roles para serviços e aplicações, reduzindo o uso de chaves de acesso permanentes.

Medida 3: Ativação e Configuração do AWS CloudTrail e AWS Config
- O AWS CloudTrail foi ativado em todas as regiões, garantindo auditoria completa de ações realizadas na conta AWS.
- Logs foram direcionados para um bucket S3 com políticas de retenção e proteção contra exclusão acidental.
- O AWS Config foi configurado para monitorar mudanças na infraestrutura e validar conformidade com regras internas, permitindo identificar configurações inseguras ou alterações não autorizadas.


## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado o fortalecimento significativo da postura de segurança, garantindo maior proteção contra acessos indevidos, maior visibilidade sobre atividades internas e maior controle sobre configurações críticas da infraestrutura. As medidas adotadas — MFA obrigatório, políticas de menor privilégio e monitoramento contínuo com CloudTrail e AWS Config — contribuem diretamente para reduzir riscos operacionais, aumentar a conformidade com boas práticas e proporcionar um ambiente mais confiável para o crescimento da empresa.