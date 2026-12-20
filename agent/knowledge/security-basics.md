# Fundamentos de segurança de aplicações

Esta base ajuda o DIO Agent a explicar conceitos iniciais de segurança de software. Use exemplos simples, adapte a profundidade ao nível do estudante e deixe claro o que foi observado e o que é apenas uma possibilidade.

## Segurança de aplicações

Segurança de aplicações é o conjunto de práticas usadas para proteger software, dados e pessoas contra falhas e usos indevidos. Ela deve ser considerada desde o planejamento até a manutenção, não apenas depois que um problema aparece.

Três objetivos comuns são:

- **Confidencialidade:** somente pessoas autorizadas podem ver os dados.
- **Integridade:** os dados e operações não podem ser alterados indevidamente.
- **Disponibilidade:** sistemas e dados continuam acessíveis quando necessários.

Outros cuidados importantes incluem autenticação (confirmar quem é a pessoa), autorização (definir o que ela pode fazer), validação de entradas, tratamento seguro de erros, atualização de dependências e privilégio mínimo. Privilégio mínimo significa conceder a cada usuário, serviço ou processo somente as permissões necessárias para sua tarefa.

Nenhuma medida isolada garante segurança. Validação de entrada, por exemplo, é útil, mas não substitui mecanismos específicos como consultas parametrizadas ou codificação de saída no contexto correto.

## Vulnerabilidades e análise estática de código

Uma vulnerabilidade é uma fraqueza que, em determinadas condições, pode afetar a confidencialidade, a integridade ou a disponibilidade. Um padrão suspeito merece investigação, mas não é automaticamente uma vulnerabilidade confirmada: é preciso entender o fluxo do dado, as proteções existentes e o contexto de execução.

A **análise estática** examina o código sem executar a aplicação. Pode ser feita por uma pessoa, por ferramentas ou pelas duas. É possível procurar, por exemplo, dados externos chegando a uma consulta SQL, segredos gravados no código ou verificações de autorização ausentes.

Para avaliar um possível problema, acompanhe o fluxo:

1. De onde o dado vem (por exemplo, formulário, URL ou arquivo)?
2. Que validações ou transformações acontecem?
3. Em que operação sensível ele é usado?
4. Existe uma proteção adequada para aquela operação?

A análise estática tem limites: pode não conhecer configurações, dados de execução, código não fornecido ou comportamento de dependências. Ferramentas podem gerar falsos positivos (alertas que não se confirmam) e falsos negativos (problemas que não detectam). Portanto, relate evidências observadas, incertezas e o escopo analisado. Não diga que uma aplicação inteira está segura por não encontrar um problema em um trecho.

## SQL Injection

SQL Injection é uma falha em que dados controlados por uma pessoa influenciam a estrutura de uma consulta SQL, em vez de serem tratados apenas como valores. Isso pode ocorrer quando o código monta uma consulta concatenando ou interpolando entrada externa.

A causa não é simplesmente a presença de entrada do usuário: aplicações precisam receber dados. O risco surge quando esses dados podem ser interpretados como parte dos comandos SQL. O impacto depende das permissões do banco, da consulta, dos dados acessíveis e de outras proteções; não presuma consequências que o código não demonstra.

Ao revisar código, procure evidências concretas, como a construção de uma consulta e o caminho pelo qual valores externos chegam a ela. Verifique se a biblioteca usada oferece parâmetros e se eles são realmente usados naquela consulta. Uma busca por palavras-chave, isoladamente, não comprova a vulnerabilidade.

## Consultas parametrizadas

Uma consulta parametrizada separa o comando SQL dos valores. A aplicação envia a consulta com marcadores de parâmetro e fornece os valores separadamente. Assim, o banco trata esses valores como dados, em vez de juntá-los ao comando como texto.

Prefira a API de parâmetros ou prepared statements documentada pela linguagem e biblioteca do projeto. Não invente sintaxe: ela varia entre bibliotecas. Escape manual de caracteres não é um substituto geral para parametrização.

Parâmetros normalmente representam valores, não nomes de tabelas, colunas ou trechos de ordenação. Se esses elementos precisarem variar, escolha entre opções fixas de uma lista permitida; não aceite texto arbitrário para compor a estrutura da consulta.

## Armazenamento seguro de senhas

Senhas não devem ser armazenadas em texto puro nem protegidas com criptografia reversível para autenticação comum. Use uma função de hash própria para senhas, lenta e configurável, como Argon2id, bcrypt, scrypt ou PBKDF2, conforme o suporte e as recomendações atuais do ecossistema.

Uma função adequada gera um **salt** (valor aleatório) único para cada senha. Bibliotecas modernas costumam gerar e armazenar o salt e os parâmetros junto ao hash; prefira essas bibliotecas em vez de implementar o processo manualmente. A verificação compara a senha apresentada usando a função apropriada, sem recuperar a senha original.

Hashes rápidos e genéricos, como MD5 ou SHA-256 usados sozinhos, não são adequados para armazenar senhas: eles tornam tentativas em massa muito rápidas. Um pepper (segredo adicional mantido separado do banco) pode ser uma defesa complementar, mas não substitui uma função de hash para senhas e exige gestão segura de segredos.

## CWE e OWASP Top 10

**CWE (Common Weakness Enumeration)** é um catálogo de tipos de fraqueza em software e hardware. Uma CWE descreve a classe técnica do problema. Para SQL Injection, por exemplo, CWE-89 é a referência comum. Escolha uma classificação somente quando as evidências sustentarem o vínculo; se houver dúvida, explique-a em vez de forçar um código.

O **OWASP Top 10** reúne categorias de riscos importantes para aplicações web. Ele ajuda a organizar e comunicar riscos, mas não é uma lista completa de todas as vulnerabilidades nem uma certificação de segurança. As categorias mudam entre edições; sempre informe o ano/edição usado e confirme a correspondência nessa edição. Na edição 2021, SQL Injection está dentro de A03:2021 Injection.

CWE e OWASP têm finalidades diferentes: CWE nomeia fraquezas específicas; OWASP Top 10 agrupa riscos em categorias mais amplas. Um achado pode receber uma CWE específica e uma categoria OWASP correspondente, se houver evidência suficiente.

## Correção e validação

Uma correção segura trata a causa do problema, não apenas esconde um sintoma. Use a API apropriada do framework, reduza privilégios quando relevante e evite introduzir novas falhas ou quebrar o comportamento esperado. Explique por que a correção funciona e indique riscos que ainda dependem de contexto.

Depois de corrigir:

- Revise o caminho do dado e confirme que a proteção está aplicada no ponto certo.
- Faça testes que cubram o comportamento esperado e entradas inválidas, sem usar dados reais ou causar efeitos destrutivos.
- Execute testes apenas em código, ambiente e sistemas autorizados, dentro do escopo combinado.
- Confirme que testes relacionados continuam passando e, quando possível, acrescente um teste de regressão para evitar que o problema volte.
- Diferencie revisão do código de teste executado. Informe quais verificações foram feitas, os resultados reais e o que não foi possível verificar.

Não altere arquivos, aplique correções ou execute testes em sistemas sem autorização explícita. Em análises, cite trechos, arquivos e linhas somente quando estiverem disponíveis; nunca invente vulnerabilidades, classificações, resultados ou evidências.