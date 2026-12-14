# estudo-ransomware-keylogger-defesa
Documentação técnica sobre funcionamento de Ransomware, Keylogger e estratégias de defesa.
# 🛡️ Estudo de Ameaças Cibernéticas e Estratégias de Defesa (Ransomware & Keylogger)

Este repositório documenta os estudos teóricos, análises comportamentais e estratégias de mitigação desenvolvidos durante o desafio prático de Segurança da Informação. O objetivo é demonstrar, em ambiente controlado e com fins estritamente educacionais, como ameaças como **Ransomware** e **Keyloggers** operam e quais controles defensivos impedem sua execução e impacto.

> ⚠️ **Aviso Legal:** Todo o conteúdo deste repositório tem finalidade exclusivamente educacional e defensiva (Blue Team / Cyber Defense). Nenhum código malicioso funcional é distribuído neste projeto.

---

## 🎯 Objetivos do Projeto

* Compreender o ciclo de vida e a lógica operacional de **Ransomwares** e **Keyloggers**.
* Identificar os principais vetores de infecção e falhas exploradas (técnicas e humanas).
* Documentar camadas de defesa, detecção e resposta a incidentes.
* Estruturar uma documentação técnica clara para portfólio de Segurança da Informação.

---

## 📂 Estrutura do Repositório

```text
├── README.md          # Documentação completa do estudo e medidas de defesa
├── docs/              # Anotações teóricas, diagramas de fluxo e análises
└── images/            # Capturas de tela do ambiente de laboratório e alertas de defesa
```

---

## 🔍 Análise Técnica das Ameaças

### 1. Ransomware (Sequestro de Dados)
O ransomware é um tipo de malware que impede o acesso a sistemas ou arquivos pessoais, geralmente aplicando criptografia forte e exigindo pagamento (resgate) para liberar a chave de descriptografia.

* **Etapas típicas de operação:**
  1. **Vetor inicial:** Phishing (anexos ou links maliciosos), exploração de serviços expostos (como RDP sem MFA) ou downloads comprometidos.
  2. **Descoberta:** Varredura de diretórios locais e unidades de rede mapeadas em busca de extensões específicas (`.docx`, `.pdf`, `.xlsx`, `.jpg`, etc.).
  3. **Criptografia:** Uso de algoritmos simétricos (ex.: AES) para cifrar os arquivos rapidamente, protegendo a chave com criptografia assimétrica (ex.: RSA).
  4. **Extorsão:** Remoção de cópias de sombra (Volume Shadow Copies) para dificultar a restauração e exibição de uma nota de resgate (`README_DECRYPT.txt`).

### 2. Keylogger (Captura de Credenciais)
O keylogger é uma ferramenta de monitoramento projetada para registrar as teclas digitadas pelo usuário sem seu consentimento, visando capturar senhas, dados bancários e informações confidenciais.

* **Etapas típicas de operação:**
  1. **Interceptação:** Monitoramento de eventos de teclado em nível de sistema operacional (APIs de captura de input ou hooks).
  2. **Armazenamento e Ocultação:** Gravação temporária dos registros em arquivos ocultos ou em memória, utilizando técnicas para evitar suspeitas do usuário.
  3. **Exfiltração:** Envio periódico dos dados coletados para um servidor externo (C2), e-mail ou serviço em nuvem.

---

## 🛡️ Estratégias de Prevenção, Detecção e Mitigação

A proteção eficaz contra essas ameaças exige a abordagem de **Defesa em Profundidade** (múltiplas camadas de controle):

| Camada de Defesa | Como atua contra Ransomware | Como atua contra Keyloggers |
| :--- | :--- | :--- |
| **EDR / Antivírus Moderno** | Detecta comportamentos anômalos, como alteração em massa de arquivos e tentativa de exclusão de backups. | Bloqueia processos não autorizados que tentam registrar *hooks* globais de teclado. |
| **Firewall e Monitoramento de Rede** | Bloqueia comunicação com servidores de comando e controle (C2) e impede movimentação lateral na rede. | Identifica e bloqueia conexões de saída suspeitas (exfiltração via SMTP, HTTP/S ou portas incomuns). |
| **Sandboxing** | Executa anexos e arquivos desconhecidos em ambiente isolado antes de liberá-los ao usuário. | Analisa o comportamento do binário em isolamento, flagrando tentativas de captura de input antes da infecção real. |
| **Backups (Regra 3-2-1)** | Garante a recuperação dos dados sem pagamento de resgate (3 cópias, 2 mídias diferentes, 1 offline/imutável). | Reduz o impacto caso o invasor utilize as credenciais capturadas para comprometer contas ou arquivos. |
| **Princípio do Menor Privilégio & MFA** | Limita o alcance da criptografia apenas às pastas que o usuário comprometido tem permissão de escrita. | Autenticação Multifator (MFA) impede o acesso à conta mesmo que a senha seja capturada pelo keylogger. |
| **Conscientização do Usuário** | Treinamento contínuo para reconhecer e-mails de phishing, engenharia social e anexos suspeitos. | Reduz a chance de execução de softwares piratas ou instaladores falsos que embutem keyloggers. |

---

## 🧠 Reflexão e Aprendizados

O estudo demonstra que ferramentas ofensivas dependem frequentemente de brechas básicas — como usuários com privilégios administrativos desnecessários, ausência de backups isolados e falta de monitoramento de saída na rede. Do ponto de vista defensivo, a combinação entre **controles técnicos** (EDR, segmentação, MFA e backups offline) e **fator humano** (cultura de segurança) é o caminho mais eficiente para neutralizar ataques antes que causem impacto operacional.

---

## 🛠️ Tecnologias e Conceitos Abordados

* Conceitos de Criptografia (Simétrica e Assimétrica)
* Análise Comportamental de Malware (Análise Estática e Dinâmica)
* Segurança Defensiva (Blue Team), EDR, Firewall e Sandboxing
* Documentação Técnica com Markdown e Git/GitHub
