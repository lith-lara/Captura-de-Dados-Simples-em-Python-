# Captura-de-Dados-Simples-em-Python-
# Simulador de Malware em Python

Este projeto foi desenvolvido com o objetivo de explorar conceitos básicos de cibersegurança por meio de simulações em Python. A proposta é demonstrar, de maneira controlada e exclusivamente educacional, algumas características presentes em dois tipos de malware: ransomware e keylogger.

As atividades foram realizadas em ambiente de laboratório, utilizando arquivos e dados destinados aos testes.

## Objetivos

O desenvolvimento deste projeto busca:

- Compreender os princípios básicos de funcionamento de um ransomware e de um keylogger.
- Observar como determinados comportamentos maliciosos podem afetar arquivos e informações digitadas.
- Identificar possíveis vulnerabilidades técnicas e comportamentais relacionadas a essas ameaças.
- Conhecer algumas estratégias utilizadas para prevenir e reduzir os impactos de ataques cibernéticos.
- Registrar o processo de aprendizagem e os resultados obtidos por meio do GitHub.

## Organização do projeto

```text
malware-simulado-python/
│
├── ransomware/
│   ├── ransomware.py
│   └── decrypt.py
│
├── keylogger/
│   ├── keylogger.py
│   └── keylogger_email.py
│
├── images/
│
└── README.md
```

A estrutura está dividida em dois módulos principais, além de uma pasta destinada ao armazenamento de imagens e registros dos experimentos.

## 1. Simulação de Ransomware

O primeiro módulo apresenta uma simulação do comportamento de um ransomware. O objetivo é demonstrar como arquivos podem ter seu conteúdo criptografado e posteriormente recuperado com a utilização de uma chave correspondente.

Entre os recursos estudados estão:

- Utilização da biblioteca `cryptography`, por meio do mecanismo Fernet.
- Geração de uma chave para os testes de criptografia.
- Aplicação da criptografia em arquivos previamente selecionados para o experimento.
- Criação de um arquivo de texto informando que os documentos passaram por um processo de criptografia.
- Utilização de um segundo script para demonstrar a recuperação dos arquivos.

Os testes foram limitados a um diretório específico, preparado exclusivamente para a atividade, evitando qualquer alteração em documentos pessoais ou arquivos do sistema.

## 2. Simulação de Keylogger

O segundo módulo aborda o funcionamento básico de um keylogger, utilizando Python e a biblioteca `pynput`.

A finalidade dessa etapa é compreender como eventos de teclado podem ser capturados por aplicações e quais riscos esse comportamento representa para a privacidade dos usuários.

O projeto contempla duas versões de demonstração:

- `keylogger.py`: demonstra o registro local de eventos de teclado em um arquivo de texto.
- `keylogger_email.py`: representa uma segunda abordagem experimental, relacionada ao armazenamento de registros.

Na simulação local, são considerados diferentes tipos de entrada, incluindo caracteres comuns e teclas especiais, como espaço, Enter, Tab e Escape.

O estudo também permite refletir sobre os riscos associados à captura indevida de informações digitadas, especialmente quando envolve dados pessoais e credenciais de acesso.

**Observação:** os experimentos devem permanecer restritos a eventos de teste, sem captura de informações de terceiros ou envio de dados pessoais.

## 3. Medidas de proteção e prevenção

Além da parte prática, o projeto também aborda mecanismos que podem contribuir para a proteção contra ameaças dessa natureza.

**Antivírus e ferramentas EDR**

Soluções de segurança podem identificar comportamentos incomuns, como alterações excessivas em arquivos e atividades suspeitas realizadas por aplicações.

**Firewall e monitoramento de rede**

A análise do tráfego de rede auxilia na identificação de conexões não autorizadas e possíveis tentativas de transferência indevida de informações.

**Ambientes isolados**

Máquinas virtuais e ferramentas de sandbox permitem realizar experimentos sem comprometer diretamente o sistema operacional principal.

**Atualizações de segurança**

Manter sistemas operacionais, programas e bibliotecas atualizados reduz a exposição a vulnerabilidades já conhecidas.

**Política de backups**

Manter cópias de segurança atualizadas é uma das medidas mais importantes para reduzir os prejuízos causados por incidentes envolvendo criptografia de arquivos.

**Educação e conscientização**

A orientação dos usuários sobre anexos suspeitos, links desconhecidos e programas de origem duvidosa contribui para diminuir os riscos de infecção.

## 4. Ambiente de desenvolvimento

Para a realização dos experimentos, foram utilizadas ferramentas e bibliotecas disponíveis no ecossistema Python.

### Requisitos

- Python 3
- Biblioteca `cryptography`
- Biblioteca `pynput`
- Ambiente de testes isolado

### Preparação do ambiente

Clone o repositório:

```bash
git clone https://github.com/isislavor/simulador-malwares.git
cd simulador-malwares
```

Crie um ambiente virtual:

```bash
python3 -m venv venv
```

Ative o ambiente:

```bash
source venv/bin/activate
```

Instale as dependências:

```bash
pip install cryptography pynput
```

Os experimentos devem ser realizados exclusivamente com dados fictícios e em ambiente autorizado. Não execute os módulos de captura de teclado ou criptografia em sistemas de terceiros.

## 5. Resultados e aprendizados

A realização deste desafio proporcionou um contato mais prático com conceitos importantes da segurança da informação.

Durante o desenvolvimento, foi possível aprofundar o entendimento sobre:

- O papel da criptografia em ataques envolvendo ransomware.
- Os riscos relacionados à captura de informações digitadas.
- A importância do isolamento durante testes de segurança.
- A necessidade de manter cópias de segurança dos arquivos.
- A influência do comportamento dos usuários na ocorrência de incidentes.
- A importância de mecanismos de monitoramento e prevenção.

Mais do que reproduzir comportamentos básicos de malware, a proposta foi compreender os riscos envolvidos e conhecer medidas que podem ser utilizadas para proteger sistemas e informações.

## 6. Considerações finais

Este repositório representa uma etapa de aprendizado na área de cibersegurança, reunindo experimentos introdutórios e reflexões sobre ameaças digitais.

A documentação dos testes também faz parte do processo de desenvolvimento, permitindo registrar conhecimentos adquiridos e construir uma base para estudos mais avançados em segurança da informação.

## Licença e responsabilidade

Este material possui finalidade exclusivamente educacional. As simulações não devem ser utilizadas para acessar informações, monitorar pessoas ou modificar arquivos sem autorização.

O uso dos conhecimentos apresentados deve respeitar os princípios éticos e legais da segurança da informação.
