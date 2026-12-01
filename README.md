# 🛡️ Análise de Vulnerabilidades SQLi no Zabbix com NotebookLM

<div align="center">

![Security](https://img.shields.io/badge/Tema-Segurança%20da%20Informação-red?style=for-the-badge&logo=shield)
![NotebookLM](https://img.shields.io/badge/Ferramenta-NotebookLM-blue?style=for-the-badge&logo=google)
![DIO](https://img.shields.io/badge/Plataforma-DIO-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

**Caderno Temático desenvolvido como entrega do Desafio de Projeto da DIO**  
*Utilizando o NotebookLM como ferramenta de IA ativa para curadoria, síntese e organização do conhecimento em Cybersecurity*

</div>

---

## 📋 Índice

- [Contexto e Objetivos](#-contexto-e-objetivos)
- [Curadoria de Fontes](#-curadoria-de-fontes)
- [Engenharia de Prompts e Cicatrizes](#-engenharia-de-prompts-e-cicatrizes)
- [Miniguia de Estudo](#-miniguia-de-estudo-entrega-final)
- [Glossário](#-glossário-de-conceitos)
- [Prompts Reutilizáveis](#-prompts-reutilizáveis)

---

## 🎯 Contexto e Objetivos

Este caderno temático foi desenvolvido como parte de um desafio prático de projeto para a plataforma **DIO**, utilizando o **NotebookLM** como ferramenta de inteligência artificial ativa para curadoria, síntese e organização do conhecimento.

O tema escolhido foca em **Segurança em Aplicações e Infraestrutura**, especificamente na análise de vulnerabilidades de **SQL Injection (SQLi)** que afetaram o ecossistema do **Zabbix** — uma das ferramentas de monitoramento de ativos mais utilizadas no mercado corporativo.

### Objetivo Geral
> Analisar o impacto técnico e operacional de falhas de injeção SQL no ecossistema Zabbix, compreendendo como um vetor SQLi pode escalonar para Execução Remota de Código (RCE) e documentar as melhores práticas de remediação (hardening).

### Público-alvo
| Perfil | Relevância |
|---|---|
| 👨‍💻 Profissionais de AppSec | Análise técnica de vetores de ataque e remediação |
| 🔍 Analistas de SOC | Detecção e resposta a incidentes envolvendo Zabbix |
| 🖧 Administradores de Redes | Hardening e proteção de servidores de monitoramento |
| 🎓 Estudantes de Cybersecurity | Aprendizado prático com CVEs reais e cadeia de exploração |

---

## 📚 Curadoria de Fontes

Para garantir a precisão técnica das análises no NotebookLM, foram selecionadas **fontes abertas oficiais** e **relatórios de inteligência de ameaças**:

### 1. 🔵 Zabbix Security Advisories (Portal Oficial)
Documentação oficial contendo os patches de correção, descrições técnicas de escopo e matriz de severidade **CVSS** para as falhas do sistema.  
🔗 [zabbix.com/security_advisories](https://www.zabbix.com/security_advisories)

### 2. 🟠 NIST National Vulnerability Database (NVD)
Consulta detalhada sobre os registros e vetores de ataque específicos para as CVEs analisadas:
- **CVE-2026-23921** — SQLi via parâmetro `sortfield` na API (crítica, autenticação mínima)
- **CVE-2024-42327** — SQLi na camada de abstração da API Web PHP
- **CVE-2016-10134** — SQLi legada no componente `jsrpc.php` (não autenticada)

🔗 [nvd.nist.gov](https://nvd.nist.gov)

### 3. 🔴 CISA Known Exploited Vulnerabilities Catalog
Relatórios de inteligência demonstrando o impacto real e a **exploração ativa** (*in the wild*) de falhas legadas no componente `jsrpc.php`.  
🔗 [cisa.gov/known-exploited-vulnerabilities-catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

## 🧠 Engenharia de Prompts e "Cicatrizes"

Abaixo estão documentadas as interações estratégicas com o modelo de linguagem no NotebookLM, ilustrando o refinamento iterativo das perguntas para obter respostas técnicas profundas.

### Evolução dos Prompts

#### 🔴 Prompt Inicial — Genérico (Resultado Fraco)
```
"Me resuma as vulnerabilidades do Zabbix que estão nos arquivos."
```
**❌ Problema:** Resposta superficial, listando apenas os anos das falhas sem explicar a raiz do problema no código ou os parâmetros afetados.

---

#### 🟡 Prompt Refinado 1 — Contextualizado com Persona (Resultado Excelente)
```
"Atuando como um analista sênior de segurança de aplicações (AppSec), examine os 
documentos anexados e extraia os parâmetros exatos do Zabbix PHP Frontend que falham 
na sanitização de dados no caso da CVE-2026-23921."
```
**✅ Resultado:** O NotebookLM mapeou com precisão a falha de concatenação dinâmica no arquivo `CApiService.php` associada ao parâmetro de ordenação `sortfield`, identificando o ponto exato de injeção na query SQL.

---

#### 🟢 Prompt Refinado 2 — Cenário Técnico Prático (Resultado Excepcional)
```
"Explique de forma técnica e estruturada em tópicos como um atacante com privilégios 
mínimos de API consegue transformar uma Blind SQLi baseada em tempo no Zabbix em um 
Sequestro de Sessão de Administrador."
```
**✅ Resultado:** O modelo gerou um fluxo completo detalhando a extração bit-a-bit dos hashes e tokens da tabela `sessions`, validando o vetor de escalada de privilégios até RCE.

---

### 🩹 Cicatrizes — Dificuldades e Aprendizados

| # | Desafio Encontrado | Como Resolvi (Troubleshooting) |
|---|---|---|
| 1 | O NotebookLM misturou conceitos da falha de 2016 (`jsrpc.php`) com a lógica da API das falhas recentes (2024/2026) | Apliquei **restrição por CVE** no prompt, instruindo a IA a segmentar as respostas por identificadores CVE e cronologia, separando endpoints públicos (não autenticados) dos endpoints internos que exigem tokens |
| 2 | Respostas iniciais eram muito genéricas sobre SQLi | Adicionei **persona especializada** ("atuando como analista sênior de AppSec") para induzir profundidade técnica |
| 3 | Dificuldade em conectar o SQLi ao impacto operacional real | Usei **prompts de cadeia** — primeiro extraí os dados técnicos, depois pedi a narrativa de ataque completa em etapas |

> 💡 **Lição aprendida:** A qualidade da resposta de uma IA é diretamente proporcional à qualidade e especificidade do prompt. Persona + contexto + restrições = resultados técnicos precisos.

---

## 📝 Miniguia de Estudo (Entrega Final)

### 📂 Resumos Estruturados

#### 1. Anatomia das Falhas Recentes na API

As falhas modernas no Zabbix concentram-se na camada de abstração de dados da API Web, escrita em PHP.

**CVE-2026-23921 — Raiz do Problema (`CApiService.php`):**

```
Requisição da API
       │
       ▼
 CApiService.php
       │
       ├── Parâmetro: sortfield
       │         │
       │         └── ❌ SEM parametrização estrita
       │
       ▼
 Query SQL montada dinamicamente
       │
       ▼
 Banco de Dados (MySQL / PostgreSQL)
       │
       └── SLEEP() / pg_sleep() → Time-based Blind SQLi
```

O atacante (com privilégios mínimos de API) envia payloads SQL estruturados no campo `sortfield`. Como não há parametrização, o comando é concatenado diretamente na query executada pelo banco. Através de funções de atraso condicional (`SLEEP()`, `pg_sleep()`), é possível inferir caractere por caractere os dados da tabela `sessions`.

---

#### 2. A Cadeia Completa de Ataque até RCE

Diferente de sistemas web convencionais onde o roubo de dados é o fim do ataque, no Zabbix o comprometimento do banco quase sempre escala para **Execução Remota de Código**:

```
┌─────────────────────────────────────────────────────────────┐
│                    CADEIA DE ATAQUE                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PASSO 1: Time-based Blind SQLi                             │
│  ├── Payload no campo sortfield                             │
│  ├── Inferência bit-a-bit via SLEEP()                       │
│  └── Extração de tokens da tabela `sessions`                │
│                                                             │
│  PASSO 2: Session Hijacking                                 │
│  ├── Substituição do cookie técnico pelo token Admin        │
│  └── Controle total da interface web do Zabbix              │
│                                                             │
│  PASSO 3: Remote Code Execution (RCE)                       │
│  ├── Acesso à funcionalidade nativa "Scripts"               │
│  ├── Criação de script malicioso (reverse shell)            │
│  └── Execução no servidor com privilégios do usuário zabbix │
│                                                             │
│  RESULTADO: Acesso ao terminal do sistema operacional 🔓    │
└─────────────────────────────────────────────────────────────┘
```

---

#### 3. Hardening Recomendado

| Medida | Descrição | Prioridade |
|---|---|---|
| 🔄 Atualização imediata | Aplicar patches das versões corrigidas pelo Zabbix | 🔴 Crítica |
| 🔒 Parametrização de queries | Garantir uso de prepared statements em toda a API | 🔴 Crítica |
| 🌐 Isolamento de rede | Nunca expor o frontend do Zabbix diretamente à internet | 🔴 Crítica |
| 🛡️ WAF | Implementar regras para detectar payloads no parâmetro `sortfield` | 🟠 Alta |
| 👤 Princípio do menor privilégio | Limitar permissões de usuários de API ao mínimo necessário | 🟠 Alta |
| 📋 Auditoria de logs | Monitorar requisições anômalas com `SLEEP()` na camada de API | 🟡 Média |

---

## 📖 Glossário de Conceitos

| Termo | Definição |
|---|---|
| **Blind SQL Injection** | Ataque onde a aplicação não exibe os dados extraídos diretamente. O atacante faz perguntas "verdadeiro/falso" ao banco e observa mudanças no comportamento da resposta |
| **Time-based Blind SQLi** | Subcategoria de injeção cega onde funções de atraso temporizado (ex: `SLEEP`) são usadas para inferir dados com base no tempo de resposta do servidor |
| **RCE (Remote Code Execution)** | Falha grave que permite executar comandos arbitrários no sistema operacional de uma máquina remota |
| **Session Hijacking** | Técnica de roubo de sessão autenticada para assumir a identidade de outro usuário sem precisar de sua senha |
| **Hardening** | Processo de mapeamento, análise e fechamento de brechas de segurança para reduzir a superfície de ataque |
| **CVSS** | Common Vulnerability Scoring System — sistema padronizado de pontuação de severidade de vulnerabilidades (0 a 10) |
| **Prepared Statements** | Técnica de programação que separa o código SQL dos dados do usuário, prevenindo injeção SQL |
| **WAF** | Web Application Firewall — sistema de proteção que filtra requisições HTTP maliciosas antes de chegarem à aplicação |

---

## 🔄 Prompts Reutilizáveis

Use estes prompts estruturados no seu NotebookLM para revisão ou expansão do conhecimento:

### Para Gestão e Diretoria
```
Analise as notas do caderno e monte um sumário executivo de 3 parágrafos focado 
na diretoria de TI, explicando os riscos financeiros e operacionais de manter um 
servidor Zabbix desatualizado exposto à rede corporativa interna.
```

### Para Configuração de WAF
```
Com base nas técnicas de mitigação citadas no material, descreva passo a passo 
como configurar uma regra de WAF (Web Application Firewall) genérica para 
identificar assinaturas de ataques voltadas para o parâmetro sortfield.
```

### Para Simulação de Cenário
```
Simule um relatório de resposta a incidente (IR Report) para uma organização que 
detectou exploração ativa da CVE-2024-42327 em seu servidor Zabbix, incluindo 
cronologia, impacto estimado e plano de contenção imediata.
```

### Para Comparação Histórica
```
Compare as falhas de 2016 (jsrpc.php) com as falhas de 2024/2026 na API do Zabbix, 
destacando: evolução do vetor de ataque, mudança na necessidade de autenticação e 
impacto na superfície de exposição corporativa.
```

---

## 🔗 Aprofundamento Técnico (Advisory e Mitigação)

Para a análise isolada de causa raiz, matriz exata de versões afetadas, metodologia de verificação controlada em laboratório e regras de detecção/hardening referentes à falha principal abordada neste caderno, consulte o repositório técnico dedicado:

* **[CVE-2026-23921-Zabbix-Analysis](https://github.com/RichJJ98/CVE-2026-23921-Zabbix-Analysis)** — Análise técnica de Blind SQL Injection autenticada na API do Zabbix (`CApiService.php`).

---

## 👨‍💻 Autor

**Joel de Lemos** — Pesquisador de Segurança / AppSec  
**Selo de Pesquisa:** Rich Security Research | **Estúdio & Engenharia:** Nexora Labs

---

<div align="center">

*Caderno temático desenvolvido originalmente como laboratório de curadoria técnica e engenharia de prompts aplicada à cibersegurança.*

</div>
