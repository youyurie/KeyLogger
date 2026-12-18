# Keylogger simples em Python (Lab)

> **Nota:** Projeto desenvolvido para fins exclusivamente educacionais em ambiente controlado.

## O que é e para que serve
Um **keylogger** é um tipo de software que registra as teclas pressionadas pelo usuário no teclado.

Neste laboratório, o objetivo é **compreender como funciona a captura de eventos de teclado e o envio periódico de registros** em um ambiente de testes, além de estudar como detectar e prevenir esse tipo de ameaça.

## Funcionamento no Laboratório
- **Linguagem:** Python
- **Comportamento:** captura as teclas digitadas durante a execução em ambiente de teste e realiza o envio automático dos registros por e-mail em intervalos regulares (a cada 30 segundos).

## Defesas e Cuidados

### Como se proteger de Keyloggers
- **Antivírus / EDR:** soluções de segurança monitoram APIs e hooks de captura de teclado e processos desconhecidos tentando enviar dados pela rede.
- **Autenticação Multifator (MFA):** mesmo que uma senha seja capturada, o MFA reduz drasticamente o risco de acesso indevido.
- **Gerenciadores de senhas:** o preenchimento automático evita a digitação manual de credenciais sensíveis.
- **Princípio do menor privilégio:** evitar executar scripts ou programas de origem desconhecida com permissões elevadas.
- **Monitoramento de rede e processos:** verificar conexões de saída incomuns (como envios SMTP periódicos) e processos suspeitos em segundo plano.

### Cuidados no Laboratório
- Executar apenas em **máquina virtual isolada** e nunca em sistemas de terceiros.
- Não armazenar credenciais reais de e-mail diretamente no código-fonte (evitar exposição ao subir para o GitHub).
