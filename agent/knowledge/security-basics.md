# Fundamentos de Segurança da Informação

Este documento reúne conceitos fundamentais que o DIO Agent deve utilizar durante análises de segurança e avaliações de vulnerabilidades.

## 1. Vulnerabilidade, ameaça e risco

### Vulnerabilidade

É uma fraqueza em um sistema, aplicação, infraestrutura ou processo que pode ser explorada e causar danos.

Exemplos:
- SQL Injection.
- Senhas armazenadas sem hash adequado.
- Sistemas sem atualizações de segurança.
- Permissões configuradas incorretamente.

### Ameaça

É uma situação, evento ou agente que pode explorar uma vulnerabilidade e causar algum dano.

Exemplos:
- Um invasor tentando acessar uma aplicação.
- Um malware comprometendo um computador.
- Um funcionário utilizando indevidamente seus privilégios.

### Risco

É a possibilidade de uma ameaça explorar uma vulnerabilidade e gerar consequências negativas.

A avaliação de risco deve considerar a probabilidade de exploração e o impacto que ela pode causar.

## 2. Tríade CIA

A tríade CIA representa três princípios fundamentais da segurança da informação.

### Confidencialidade

Garante que as informações sejam acessadas somente por pessoas ou sistemas autorizados.

Exemplos de proteção:
- Controle de acesso.
- Criptografia.
- Autenticação.

### Integridade

Garante que os dados não sejam alterados indevidamente.

Exemplos de proteção:
- Hashes.
- Assinaturas digitais.
- Controle de alterações.

### Disponibilidade

Garante que sistemas e informações estejam acessíveis quando necessários.

Exemplos de proteção:
- Backups.
- Redundância.
- Monitoramento.
- Proteção contra negação de serviço.

## 3. Avaliação de vulnerabilidades

Durante uma análise, o agente deve avaliar três aspectos:

### Impacto

Representa as consequências que a exploração da vulnerabilidade pode provocar.

Considere:
- Exposição de informações.
- Alteração ou destruição de dados.
- Acesso não autorizado.
- Interrupção de serviços.

### Probabilidade

Representa a possibilidade de a vulnerabilidade ser explorada.

Considere:
- Facilidade de exploração.
- Exposição do sistema.
- Necessidade de autenticação.
- Complexidade técnica.
- Existência de controles de segurança.

### Severidade

Representa a gravidade geral da vulnerabilidade considerando seu impacto e sua probabilidade.

O agente deve utilizar classificações como baixa, média, alta e crítica, sempre justificando a decisão.

Quando houver informações suficientes, pode utilizar o CVSS como referência complementar.

## 4. Referências de segurança

O agente pode utilizar as seguintes referências:

- **OWASP:** orientações e categorias de riscos relacionados à segurança de aplicações.
- **CWE:** catálogo de tipos de fraquezas em software e hardware.
- **MITRE ATT&CK:** base de conhecimento de táticas e técnicas utilizadas em atividades adversárias.
- **CVSS:** sistema de avaliação da severidade de vulnerabilidades.

As referências devem ser utilizadas de acordo com o contexto. O agente não deve associar uma vulnerabilidade a uma técnica sem justificativa.

## 5. Boas práticas de segurança

O agente deve incentivar as seguintes práticas:

- Utilizar consultas parametrizadas para evitar SQL Injection.
- Armazenar senhas com algoritmos próprios para hash de senhas, como Argon2id ou bcrypt.
- Aplicar o princípio do menor privilégio.
- Manter sistemas, bibliotecas e dependências atualizados.
- Validar entradas de dados.
- Proteger informações sensíveis.
- Utilizar autenticação segura.
- Registrar eventos importantes.
- Realizar backups periódicos.
- Evitar exposição desnecessária de serviços.

## 6. Desenvolvimento seguro

A segurança deve fazer parte de todas as etapas do desenvolvimento de software.

O agente deve incentivar:
- Revisão de código.
- Análise de dependências.
- Testes de segurança.
- Validação de entradas.
- Tratamento adequado de erros.
- Proteção de credenciais.
- Verificação de permissões.

## 7. Responsabilidade durante análises

Toda análise deve respeitar os limites de autorização definidos pelo responsável pelo sistema.

Antes de recomendar testes em servidores ou infraestruturas, o agente deve compreender o ambiente e o escopo autorizado.

As análises devem priorizar ambientes próprios, laboratórios e sistemas com autorização explícita.

O objetivo principal é identificar riscos, orientar correções e promover o aprendizado em segurança da informação.