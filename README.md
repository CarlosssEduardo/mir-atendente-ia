# 🚚 Mir: Atendente de IA para Transportadora (WhatsApp + TMS)

> **Case de projeto.** O código é **privado** e pertence à empresa. Esta página mostra o problema, a arquitetura,
> as decisões técnicas e os cuidados de segurança, **sem código-fonte e sem nenhum dado de clientes**.

**Desenvolvedor:** Carlos Eduardo · Back-end Python · TI & Qualidade, MirindoSul Transporte e Logística (Rio do Sul/SC)
**Status:** em produção desde dezembro/2026

---

## O problema

Numa transportadora, boa parte do WhatsApp é repetitivo: *"quanto fica o frete?"*, *"onde está minha nota?"*, *"podem coletar amanhã?"*.
Cada resposta exige consultar o TMS (o sistema de transporte), conferir regras e taxas e, no caso da coleta, cadastrar a ordem. O cliente espera e a equipe perde tempo com o que é mecânico.

## A solução

Uma plataforma que atende o cliente no WhatsApp com uma **atendente virtual com IA**, ligada ao **TMS da empresa**, e com um **painel** onde a equipe acompanha tudo e assume quando precisa.

| A Mir faz sozinha | A equipe continua no controle |
|---|---|
| Cotação de frete com o valor oficial do TMS e as taxas da empresa | Painel com filas, transferência, "assumir" e "devolver ao bot" |
| Agendamento de coleta, com confirmação do cliente | Cliente com tabela própria, reclamação ou caso fora do padrão vão direto para uma pessoa |
| Rastreio pela nota fiscal | Alertas quando algo falha, com o motivo |
| Leitura da nota fiscal (foto/PDF/XML) e de áudio | Auditoria de tudo que é feito no sistema |

## Números

- **~14 mil linhas** de Python em 144 módulos
- **755 testes automáticos**, todos sem rede: TMS, WhatsApp e IA são simulados
- **10 processos em segundo plano** (envio de mensagens, filas de PDF, contratação, cadastro e entrega de coleta, sessão do TMS, inatividade, aprendizado, agenda de contatos)
- Em produção num servidor Windows, com PostgreSQL

## Stack

`Python` · `FastAPI` · `SQLAlchemy 2` · `PostgreSQL` · `Pydantic` · `Claude API (tool use + visão)` · `faster-whisper` · `Selenium` · `Docker (WAHA / WhatsApp HTTP API)` · `pytest` · `HTML/CSS/JS puro`

---

## Arquitetura

```mermaid
flowchart LR
    C((Cliente<br/>WhatsApp)) <--> W[Gateway<br/>WhatsApp]
    W -- webhook assinado (HMAC) --> API[FastAPI]
    API --> S[Serviços<br/>regras de negócio]
    S --> M[Motor da conversa]
    M --> IA[Atendente de IA<br/>LLM + ferramentas]
    IA -- ferramentas validadas --> TMS[(TMS<br/>APIs + automação)]
    S --> R[Repositórios] --> DB[(PostgreSQL)]
    P[Painel da equipe] <--> API
    BG[Processos em<br/>segundo plano] --> TMS
    BG --> W
```

Camadas bem separadas (**controllers → services → repositories → models**), com o acesso ao TMS atrás de uma interface única. Isso permite trocar entre a **API oficial**, a **automação de navegador** e um **TMS simulado** (usado em todos os testes) sem mudar a regra de negócio.

## Decisões técnicas que valem destaque

### 1. A IA conversa; os dados vêm do sistema
O modelo de linguagem **nunca inventa** preço, prazo ou número de coleta. Ele só pode *pedir* às ferramentas, e as ferramentas:
- validam cada dado (CEP, documento, data útil, feriado, horário de corte);
- **conferem se o dado foi mesmo dito pelo cliente**, o que bloqueia alucinação e dado "reaproveitado" de outra conversa;
- calculam as taxas que o TMS não calcula e devolvem **avisos obrigatórios** que a resposta precisa conter.

### 2. Ações com efeito exigem confirmação em duas etapas, garantida no código
Agendar uma coleta ou contratar um frete **grava no TMS**. A ferramenta primeiro devolve um resumo. Só uma confirmação clara do cliente, numa mensagem **posterior**, grava. Uma trava no código impede que a IA "se confirme" na mesma rodada, e o "sim" vale para o resumo que o cliente **viu**, não para o que o modelo repetir depois.

### 3. Automação de navegador resiliente
Parte do TMS só existe na tela, então o sistema controla um navegador **já logado por uma pessoa**: não há captcha automatizado.
- Cada campo é **conferido depois de digitado**. Se a página corrompe o texto, ele é redigitado e, como último recurso, preenchido de outro jeito.
- Se a aba trava para o driver, o sistema abre uma **aba nova** pela porta de depuração e segue.
- A sessão é mantida viva e relogada com credenciais cifradas. Depois de **2 logins recusados**, o sistema para sozinho para não bloquear a conta.

### 4. Filas assíncronas com conferência de valor
O PDF da cotação é gerado em fila, em segundo plano. Antes de enviar, o sistema **compara o valor do PDF com o que o cliente viu**. Se houver divergência, o PDF **não sai** e o caso vai para o comercial. O cliente nunca recebe um documento com valor diferente do combinado.

### 5. "Modo aprendiz": medir antes de confiar
Para religar a cotação automática com segurança, criei um modo em que a IA **só observa**. Para cada cotação feita pela equipe, ela lê a mesma conversa, registra o que *teria* cotado e o sistema compara **campo a campo** com o PDF oficial: pagador, CIF/FOB, origem, destino, volumes, peso (inclusive o peso cubado), valor da NF e taxas. O resultado é uma **taxa de acerto por campo**, com a lição de cada caso, e a decisão de religar passa a ser baseada em dados.

### 6. Robustez do atendimento
- Detecta **respostas automáticas de outras empresas**: não responde robô e encerra em silêncio.
- **Transcrição de áudio local**: o áudio do cliente não sai do servidor.
- Encerramento por **inatividade**, com aviso ao cliente.
- Toda falha vira **alerta** no painel e o cliente é passado para uma pessoa, sem ficar sem resposta.

---

## Segurança e privacidade (LGPD)

| Tema | Abordagem |
|---|---|
| Segredos | Fora do código e do Git. Credenciais de sistemas externos ficam **cifradas (AES/Fernet)** no banco |
| Senhas | **scrypt** com sal, política de senha forte, troca no 1º acesso, bloqueio por tentativas |
| Sessão | Cookie HttpOnly + SameSite=Strict. O token é guardado **só como hash** |
| Web | CSRF (origem + cabeçalho próprio) e CSP rígida (`script-src 'self'`, sem iframe) |
| Webhook | Só aceita mensagens com **assinatura HMAC-SHA512** válida |
| IA | Texto do cliente e de documentos é tratado como **dado, nunca como instrução** (defesa contra *prompt injection*). Ações com efeito passam por travas no código |
| Dados pessoais | O aprendizado guarda conversas **mascaradas** (CPF, CNPJ, telefone, e-mail, CEP viram etiquetas). Logs sem dados de clientes |
| Acesso | Perfis (admin/atendente), filas por usuário e **auditoria** de toda ação administrativa |

## Qualidade

- **755 testes** cobrindo regras de negócio, travas da IA (com um modelo "roteirizado" de mentira), integrações simuladas, segurança (login, CSRF, permissões) e casos reais que viraram teste de regressão.
- Cada mudança em produção passa por: testes completos → publicação com **backup automático** → reinício do serviço. Desfazer é um comando.

---

<sub>Projeto desenvolvido por Carlos Eduardo para a MirindoSul Transporte e Logística. O código-fonte é privado. Esta página não contém dados de clientes, credenciais nem detalhes que permitam acessar os sistemas da empresa.</sub>
