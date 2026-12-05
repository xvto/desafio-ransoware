# Simulação de Criptografia de Arquivos (AES-CTR) e Análise Defensiva — Desafio DIO

> **Aviso Legal:** Este projeto foi desenvolvido exclusivamente para fins educacionais em ambiente controlado e isolado (Kali Linux), como parte dos estudos em Cibersegurança e Operações Defensivas (Blue Team / SOC) na Digital Innovation One (DIO).

## Sobre o Projeto

Este laboratório demonstra, de forma prática e controlada, o mecanismo técnico utilizado por ameaças do tipo ransomware para indisponibilizar arquivos locais por meio de criptografia simétrica, seguido pela análise dos rastros deixados no sistema e pelas medidas de detecção e mitigação sob a perspectiva de um analista SOC.

O fluxo implementado utiliza Python e a biblioteca `pyaes` (modo `AESModeOfOperationCTR`) para realizar a leitura binária de um arquivo alvo, aplicar a cifra com chave simétrica de 128 bits (16 bytes), remover o arquivo original e gerar uma cópia cifrada com extensão alterada, permitindo posteriormente a reversão completa mediante a mesma chave.

---

## Estrutura do Repositório

```text
desafio-ransoware/
├── evidências/                # Capturas de tela demonstrando cada etapa da execução no terminal
├── decrypter.py               # Script de decifragem e restauração da integridade do arquivo
├── encrypter.py               # Script de cifragem do arquivo alvo (AES-CTR) e remoção do original
├── relatorio_financeiro.txt   # Arquivo de exemplo utilizado nos testes controlados
```` 
# Laboratório de Criptografia AES-CTR e Análise Defensiva (Blue Team / SOC)

## 1. Objetivo do Laboratório

Demonstrar, em ambiente controlado, o funcionamento de um processo de criptografia e descriptografia de arquivos utilizando o algoritmo AES no modo CTR. O laboratório também aborda a perspectiva defensiva de um analista Blue Team / SOC, identificando comportamentos associados a ataques de ransomware.

## 2. Fluxo de Execução do Laboratório

### 2.1 Preparação do Ambiente (Kali Linux)

Instalação da dependência `pyaes` utilizando o gerenciador de pacotes da distribuição:

```bash
sudo apt install python3-pyaes
```

Alternativamente, pode ser utilizado um ambiente virtual isolado (`venv`).

### 2.2 Cifragem — `encrypter.py`

O script realiza as seguintes operações:

1. Leitura do conteúdo de `relatorio_financeiro.txt` em modo binário (`rb`).
2. Exclusão do arquivo original do sistema de arquivos utilizando `os.remove`.
3. Aplicação do algoritmo AES no modo CTR, utilizando uma chave simétrica de 16 bytes.
4. Gravação do conteúdo cifrado no arquivo `relatorio_financeiro.txt.locked`.

### 2.3 Decifragem — `decrypter.py`

O processo de recuperação realiza as seguintes operações:

1. Leitura do arquivo `relatorio_financeiro.txt.locked`.
2. Reversão do fluxo criptográfico utilizando a mesma chave simétrica e os parâmetros necessários.
3. Remoção do arquivo cifrado `.locked`.
4. Recriação de `relatorio_financeiro.txt` com seu conteúdo original.

## 3. Análise Defensiva — Perspectiva Blue Team / SOC

Compreender a mecânica do código permite identificar comportamentos que podem indicar atividades semelhantes às realizadas por um ransomware em ambientes corporativos.

### 3.1 Indicadores de Comprometimento (IoCs) e Comportamentos Suspeitos

- **Alteração de extensão em massa:** criação sequencial de arquivos com extensões anômalas, como `.locked`, acompanhada da exclusão dos arquivos originais.
- **Elevação de entropia:** arquivos de texto e documentos corporativos passam a apresentar alta entropia após a cifragem, podendo indicar transformação criptográfica dos dados.
- **Execução anômala de interpretadores:** processos `python3` executados em diretórios de usuários ou servidores de arquivos, realizando operações intensivas de leitura, exclusão (`unlink`/`remove`) e escrita binária.

### 3.2 Mapeamento MITRE ATT&CK

| Técnica | Descrição |
|---|---|
| T1486 — Data Encrypted for Impact | Criptografia de dados para impactar a disponibilidade das informações e impedir o acesso legítimo aos arquivos. |

### 3.3 Detecção e Monitoramento (SIEM / EDR)

Possíveis estratégias de detecção:

- Monitorar picos anormais de criação, alteração e exclusão de arquivos em curtos intervalos de tempo.
- Identificar processos não autorizados executando scripts em diretórios críticos.
- Correlacionar a execução de interpretadores, como Python, com alterações em arquivos corporativos.
- Monitorar alterações de extensão e padrões de escrita em massa.
- Investigar alertas de comportamento suspeito por meio da árvore de processos do EDR.

### 3.4 Resposta a Incidentes e Contenção

Diante de evidências consistentes de atividade maliciosa:

1. Isolar o endpoint comprometido da rede, conforme os procedimentos de resposta a incidentes da organização.
2. Investigar possíveis conexões com compartilhamentos de rede via SMB.
3. Preservar evidências, incluindo logs, processos, hashes e arquivos suspeitos.
4. Identificar a extensão do comprometimento e verificar possíveis outros endpoints afetados.
5. Acionar a equipe responsável pela resposta a incidentes.

### 3.5 Recuperação e Mitigação

- **Regra 3-2-1:** manter três cópias dos dados, em dois tipos de mídia, com uma cópia externa.
- **Backups imutáveis:** utilizar mecanismos WORM (Write Once, Read Many) ou outras soluções que impeçam alterações não autorizadas nas cópias de segurança.
- **Menor privilégio:** restringir permissões de escrita e execução em diretórios compartilhados.
- **Controle de aplicações:** implementar políticas para restringir a execução de scripts e aplicações não autorizadas.
- **Testes de recuperação:** validar periodicamente a integridade e a capacidade de restauração dos backups.

## 4. Aprendizados e Competências Desenvolvidas

Com este laboratório, foram explorados conceitos importantes para a atuação em segurança da informação:

- Funcionamento da criptografia simétrica AES.
- Diferenças práticas entre cifragem e decifragem.
- Manipulação de arquivos em Python.
- Identificação de comportamentos associados a ransomware.
- Análise de Indicadores de Comprometimento (IoCs).
- Mapeamento de atividades para o MITRE ATT&CK.
- Estratégias de detecção utilizando SIEM e EDR.
- Conceitos de contenção, recuperação e mitigação de incidentes.

## 5. Conclusão

O laboratório demonstrou como operações de criptografia de arquivos podem ser utilizadas para comprometer a disponibilidade de dados, comportamento característico de ataques de ransomware.

Sob a perspectiva Blue Team / SOC, o exercício reforça a importância do monitoramento contínuo, da correlação de eventos, da identificação de comportamentos anômalos e da resposta rápida a incidentes.

A compreensão dessas técnicas permite que um analista desenvolva uma visão mais aprofundada sobre como atividades maliciosas acontecem e como podem ser detectadas, investigadas e mitigadas em ambientes corporativos.

---

**Ambiente:** Kali Linux  
**Linguagem:** Python 3  
**Biblioteca:** pyaes  
**Algoritmo:** AES-CTR  
**Classificação:** Laboratório educacional de Segurança da Informação — Blue Team / SOC  
**MITRE ATT&CK:** T1486 — Data Encrypted for Impact

> **Aviso:** Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente controlado e com arquivos de teste.
