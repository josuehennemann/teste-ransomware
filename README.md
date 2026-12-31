# teste-ransomware

Estudo introdutório sobre **ransomware** e **keyloggers**: o que são, como atuam, que danos causam e como se defender.

> Este documento é conceitual e tem finalidade educacional e defensiva. Não contém código nem instruções para construir malware.

## Sumário

1. [Conceitos básicos](#1-conceitos-básicos)
2. [Ransomware](#2-ransomware)
3. [Keylogger](#3-keylogger)
4. [Como os dois se relacionam](#4-como-os-dois-se-relacionam)
5. [Defesa](#5-defesa)
6. [Resposta a incidentes](#6-resposta-a-incidentes)
7. [Aspectos legais e éticos](#7-aspectos-legais-e-éticos)
8. [Reflexões](#8-reflexões)
9. [Para aprofundar](#9-para-aprofundar)

## 1. Conceitos básicos

**Malware** é qualquer software criado para causar dano, espionar ou obter acesso indevido. Uma forma útil de comparar os dois tipos deste estudo é pela tríade da segurança da informação:

| Aspecto | Ransomware | Keylogger |
|---|---|---|
| Objetivo | Extorquir a vítima | Capturar o que é digitado |
| Pilar mais afetado | Disponibilidade (e confidencialidade, quando há vazamento) | Confidencialidade |
| Visibilidade | Acaba se anunciando, pois precisa cobrar o resgate | Procura permanecer oculto |
| Dano percebido | Imediato | Tardio, muitas vezes só após uma fraude |
| Uso legítimo da técnica | Nenhum como extorsão, embora a criptografia em si seja legítima | Existe em casos restritos, com transparência e base legal |

## 2. Ransomware

### 2.1 O que é

Ransomware é um malware que bloqueia o acesso a dados ou sistemas e exige pagamento para restaurá-lo. As formas mais conhecidas são:

- **Locker:** bloqueia a tela ou o dispositivo, geralmente sem alterar os arquivos.
- **Crypto:** cifra os arquivos da vítima. É a forma mais associada ao termo hoje.
- **Dupla extorsão:** além de cifrar, copia os dados e ameaça publicá-los.
- **Tripla extorsão:** acrescenta outra pressão, como ataques de indisponibilidade ou contato com clientes da vítima.
- **Extorsão sem cifragem:** apenas rouba os dados e ameaça divulgá-los.

Há também os **wipers**, que podem se passar por ransomware, mas cujo objetivo é destruir os dados, sem recuperação real.

### 2.2 Etapas típicas de um ataque

Em ataques contra organizações, a cifragem costuma ser o **último** passo:

1. **Acesso inicial:** phishing, credenciais roubadas, acesso remoto exposto ou falhas sem correção.
2. **Reconhecimento:** o invasor identifica sistemas, contas e dados valiosos.
3. **Ampliação do acesso:** busca privilégios maiores e alcança outras máquinas.
4. **Roubo de dados:** copia informações para usar na extorsão.
5. **Sabotagem da recuperação:** tenta inutilizar backups e defesas.
6. **Impacto:** cifra os dados e apresenta a cobrança.

Cada etapa anterior ao impacto é uma oportunidade de detecção.

### 2.3 Por que é difícil recuperar os arquivos

Em geral, os ataques combinam dois tipos de criptografia: a simétrica, rápida, para os arquivos, e a assimétrica, para proteger as chaves usadas. A chave necessária para reverter o processo fica com o atacante. Quando isso é bem implementado, quebrar a cifra é inviável. A recuperação sem backup depende de erros dos criminosos, de chaves apreendidas ou de ferramentas publicadas por pesquisadores.


## 3. Keylogger

### 3.1 O que é

Keylogger é um programa ou dispositivo que registra as teclas digitadas. Quando malicioso, busca senhas, dados bancários, conversas e documentos. Muitas variantes também capturam telas, área de transferência e formulários.

### 3.2 Tipos

- **Software em nível de usuário:** atua como um programa comum, aproveitando recursos do sistema operacional.
- **Software em nível de kernel:** opera com privilégios elevados e é mais difícil de detectar.
- **Baseado em navegador:** por meio de extensões maliciosas ou scripts em páginas comprometidas.
- **Hardware:** dispositivo físico entre o teclado e o computador, ou embutido no próprio teclado. O antivírus normalmente não o enxerga.

### 3.3 Como chega à vítima

Os caminhos mais comuns são anexos de phishing, programas piratas, instaladores falsos, extensões não confiáveis e acesso físico ao equipamento. Frequentemente é um módulo de um malware maior, como trojans bancários e *infostealers*.

### 3.4 Usos legítimos e seus limites

Registrar entradas de teclado pode fazer parte de pesquisas de usabilidade, perícia autorizada ou recursos de acessibilidade. O que separa uso legítimo de espionagem é a combinação de **consentimento, transparência, finalidade e proporcionalidade**, não a tecnologia. Instalar um keylogger no aparelho de parceiro, colega ou funcionário sem conhecimento é uma violação grave de privacidade.

### 3.5 Possíveis sinais

- Processos, extensões ou programas de inicialização desconhecidos.
- Permissões de acessibilidade ou monitoramento de entrada concedidas a aplicativos inesperados.
- Conexões de rede incomuns.
- Alertas de login que o usuário não reconhece.
- Adaptadores estranhos conectados ao teclado.

A ausência de sinais não garante que o equipamento esteja limpo.

## 5. Defesa

Nenhuma medida basta sozinha. A ideia é ter camadas, para que a falha de uma seja contida por outra.

| Medida | Ransomware | Keylogger |
|---|---|---|
| Backup isolado e testado | Essencial para recuperar | Não impede a captura |
| Autenticação multifator | Dificulta o acesso inicial | Reduz o valor da senha roubada |
| Atualizações em dia | Fecham falhas conhecidas | Fecham falhas conhecidas |
| Menor privilégio | Limita o alcance | Dificulta a instalação profunda |
| EDR ou antivírus | Pode detectar a cifragem em massa | Pode detectar captura suspeita |
| Segmentação de rede | Contém a propagação | Ajuda a limitar o envio de dados |
| Gerenciador de senhas | Evita reutilização | Reduz a digitação de senhas |
| Conscientização | Reduz o sucesso do phishing | Reduz o sucesso do phishing |

## 6. Resposta a incidentes

### Em caso de ransomware

1. Isolar os equipamentos da rede, evitando desligá-los sem orientação, pois a memória pode conter evidências.
2. Acionar a equipe de segurança e os responsáveis jurídicos.
3. Preservar registros, a nota de resgate e amostras de arquivos cifrados.
4. Identificar a extensão do ataque e a porta de entrada.
5. Verificar a integridade dos backups antes de conectá-los.
6. Consultar se existe ferramenta gratuita de recuperação, por exemplo no projeto No More Ransom.
7. Comunicar as autoridades e, quando aplicável, a ANPD e os titulares dos dados.
8. Reconstruir a partir de fontes confiáveis e corrigir a causa inicial.

Pagar não garante a recuperação nem a exclusão dos dados roubados, além de financiar novos ataques e poder trazer riscos legais.

### Em caso de keylogger

1. Parar de usar o equipamento para qualquer acesso sensível.
2. **A partir de outro dispositivo confiável**, trocar as senhas e encerrar as sessões ativas.
3. Ativar ou refazer a autenticação multifator.
4. Preservar evidências, se houver intenção de investigar ou denunciar.
5. Reinstalar o sistema, se houver dúvida sobre a limpeza, e inspecionar o hardware.
6. Acompanhar contas bancárias e avisar as instituições envolvidas.

Trocar as senhas no equipamento infectado apenas entrega as novas ao atacante.

## 7. Reflexões

**A criptografia é neutra, o uso não.** A mesma matemática que protege conversas e transações sustenta a extorsão. Enfraquecê-la prejudicaria principalmente quem depende dela para se proteger.

**O ransomware faz barulho, o keylogger faz silêncio.** O primeiro choca pelo impacto visível. O segundo talvez seja mais inquietante, porque a vítima segue sua rotina sem saber que está sendo observada. O dano que não se vê costuma receber menos atenção do que merece.

**Os ataques exploram mais a rotina do que a genialidade.** Senhas reutilizadas, correções adiadas e backups nunca testados aparecem repetidamente nos incidentes. O básico bem executado vale mais do que uma ferramenta sofisticada mal administrada.

**Culpar o usuário é uma explicação incompleta.** Pessoas cometem erros, e isso é previsível. Se um único clique derruba uma organização, a falha também está na arquitetura que permitiu que ele tivesse tanto alcance.

**A decisão de pagar é um dilema real.** É fácil condenar o pagamento em teoria. Para um hospital parado, a escolha envolve vidas. O melhor momento para enfrentar esse dilema é antes do ataque, investindo para não depender dele.

**Conhecer o ataque serve à defesa.** Entender como essas ameaças funcionam permite reconhecer sinais e priorizar proteções. Para isso, compreender o comportamento já ensina muito, sem necessidade de criar uma ferramenta capaz de causar dano.

### Conclusão

Ransomware e keyloggers atacam coisas diferentes: um retira o acesso ao que é nosso, o outro retira o controle sobre o que é privado. A resposta a ambos passa menos por uma solução única e mais por preparo: reduzir as portas de entrada, limitar o alcance de uma invasão, detectar cedo e conseguir se recuperar.