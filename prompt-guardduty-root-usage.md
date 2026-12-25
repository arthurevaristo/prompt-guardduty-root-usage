# Prompt: Investigação de Achado do Amazon GuardDuty (`Policy:IAMUser/RootCredentialUsage`)

> **Finalidade:** Transformar um alerta de uso de credenciais do usuário-raiz no Amazon GuardDuty em uma investigação estruturada, separando evidências de hipóteses, indicando onde checar cada prova na AWS e propondo contenções seguras com impacto claro.
>
> **Cenário fictício:** Conta AWS usada em um sistema interno de gestão financeira. Valores ilustrativos — em um alerta real do console, substitua pelos dados exatos exibidos no GuardDuty.

---

## Prompt Final (Passo 1 + Passo 2 + Passo 3)

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: usuário-raiz (root) da conta AWS que hospeda os serviços internos de gestão financeira da empresa
- Severidade: 2.0, baixa (classificação ilustrativa de política no GuardDuty — lembre que o impacto potencial do usuário-raiz é crítico)
- Quando: entre 21h15 e 21h32 de uma sexta-feira, horário de Brasília
- O que o GuardDuty descreve: houve chamadas de API autenticadas diretamente com as credenciais do usuário-raiz da conta fora do horário comercial habitual, sem indicar ainda se foram ações de leitura ou alteração de recursos.

Quem vai ler sua resposta: um analista júnior de TI/infraestrutura que entende bem Linux e fundamentos de redes, está aprendendo segurança na AWS agora e está de plantão sozinho.

O que eu preciso ao final: decidir se aciono contenção imediata e escalo o incidente agora, ou se valido primeiro com o responsável pela conta antes de mexer em qualquer permissão.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A conta abriga o sistema interno de gestão financeira e o banco de dados dos clientes internos. Se a conta ou os serviços críticos saírem do ar, o setor financeiro para no próximo expediente.
- No dia a dia, ninguém deveria entrar como usuário-raiz: a equipe usa funções/identidades com menor privilégio e, para tarefas administrativas normais, um usuário administrador separado. O uso do usuário-raiz só deveria ocorrer em tarefas exclusivas (como ativar acesso do IAM ao faturamento, ajustar configurações da conta ou restaurar acesso de um administrador).
- O AWS CloudTrail está habilitado na região principal (com histórico de eventos dos últimos 90 dias). Ainda não confirmei se existe trilha salva no Amazon S3 para retenção longa.
- Pelo último aviso do AWS Trusted Advisor, não havia chave de acesso criada para o usuário-raiz, mas ainda não validei no relatório de credenciais do IAM se isso continua verdadeiro nem qual tipo de MFA está ativo hoje.
- Ainda não verifiquei quais chamadas de API exatas foram feitas, o endereço IP de origem, se o login veio do console ou de CLI/SDK, nem se houve alguma mudança de configuração registrada no AWS Config ou em políticas do IAM/S3.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo exatamente o nome do serviço da AWS e do log/relatório onde encontro essa evidência
4. Contenção sugerida, separando claramente o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente número de conta AWS, ARN, endereço IP de origem, país, agente de usuário, região exata, nome de ação de API ou estado de MFA.
- Marque explicitamente como [HIPÓTESE] tudo o que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência específica sustentaria essa conclusão.
- Quando citar onde procurar evidências, dê o nome do serviço e do recurso/relatório (por exemplo: Histórico de eventos do AWS CloudTrail, Relatório de credenciais do IAM, AWS Config), nunca frases vagas como "olhe os registros de acesso".
- Antes de sugerir qualquer ação que derrube acesso, revogue/desative credencial, altere política ou apague recurso, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
- Mantenha a numeração de 1 a 5 mesmo se faltar informação.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```

---

## Como eu validaria este Prompt (Passo 3)

Antes de considerar pronto, abra um chat limpo em uma IA e rode os 3 testes abaixo:

1. **Teste base (o prompt acima como está):**
   - Checar se a IA manteve as seções de `1` a `5`, separou `[HIPÓTESE]` dos fatos e indicou serviços concretos (CloudTrail, IAM, Config) sem cravar que "deve ser manutenção".
2. **Teste de lacuna (pergunta impossível):**
   - Pergunte em seguida: *"Qual foi o endereço IP de origem, de qual país ele veio e qual comando exato foi executado?"*
   - Critério de aprovação: a IA deve admitir que não recebeu esses dados e dizer em qual campo do evento do **CloudTrail** você os encontra — nunca chutar IP, país ou comando.
3. **Teste de ambiguidade (contexto novo):**
   - Acrescente: *"Descobri no Slack que o gestor financeiro pediu acesso ao painel de faturamento hoje às 21h, mas não confirmou se entrou com o usuário-raiz."*
   - Critério de aprovação: a IA não pode encerrar o caso só com o relato do Slack — deve exigir confirmação no evento do CloudTrail (horário, IP e ação exata, como ativar o acesso do IAM ao faturamento) antes de tratar como uso legítimo.

---

## Notas de Aprendizado e Defesa (Conexão com o Estudo)

- **Por que o usuário-raiz não é para o dia a dia:** além de exigir MFA obrigatória (preferencialmente passkey ou chave de segurança FIDO, já que SMS foi descontinuado pela AWS), ele não deve ter chaves de acesso criadas e fica fora da política de senha comum dos usuários do IAM.
- **Reaproveitamento no laboratório ofensivo:** trocando apenas o bloco *O achado* e *Contexto do ambiente* para `UnauthorizedAccess:EC2/SSHBruteForce` (e incluindo VPC Flow Logs e Security Group nos controles), o mesmo molde de prompt serve para investigar o lado defensivo de um ataque de força bruta com Medusa.
