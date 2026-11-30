# 🐧 Introdução ao Sistema Operacional Linux

## 📚 Sobre este módulo

Este espaço será utilizado para documentar meus estudos sobre sistemas operacionais e os fundamentos do Linux, durante minha formação em cibersegurança.

**Curso:** Introdução ao Sistema Operacional Linux  
**Plataforma:** DIO  
**Bootcamp:** Santander Cibersegurança do Zero à Prática

## 🎯 Objetivos

- Compreender o funcionamento dos sistemas operacionais.
- Entender a função do kernel.
- Conhecer o gerenciamento dos recursos de hardware.
- Compreender os fundamentos do Linux.
- Identificar as diferenças entre Linux Desktop e Linux Server.

## 📝 Conteúdos estudados

- [x] O que é um sistema operacional.
- [x] O que é o Linux.
- [x] Diferenças entre o Linux Desktop e Linux Server.
- [x] Materiais de apoio e questionário.

## 📈 Status

🟢 Curso concluído.

---

## 📖 Aula 01 — O que é um sistema operacional

### 🎯 Objetivo da aula

Compreender o conceito de sistema operacional, sua estrutura básica e seu papel no gerenciamento dos recursos de um computador.

### 🖥️ O que é um sistema operacional?

Um sistema operacional é um conjunto de softwares responsável por gerenciar os recursos de hardware e fornecer um ambiente para a execução de aplicações.

Ele facilita a comunicação entre os programas, o usuário e os componentes físicos do computador.

### ⚙️ Principais componentes e recursos

- **CPU:** responsável pelo processamento de instruções e pela realização de operações.
- **Memória RAM:** armazena temporariamente os dados e programas em utilização.
- **I/O (Input/Output):** operações de entrada e saída de dados realizadas por dispositivos como teclados, monitores e unidades de armazenamento.
- **Kernel:** núcleo do sistema operacional, responsável pelo gerenciamento dos recursos e pela comunicação com o hardware.

### 🧠 O papel do kernel

O kernel é um dos componentes fundamentais de um sistema operacional.

Entre suas principais responsabilidades estão:

- Gerenciamento de processos.
- Gerenciamento de memória.
- Controle do acesso ao hardware.
- Gerenciamento de dispositivos de entrada e saída.
- Distribuição dos recursos de processamento.

### 💡 O que aprendi

Nesta aula, compreendi que o sistema operacional é responsável por gerenciar os recursos do computador e permitir a execução de aplicações.

Aprendi sobre a importância da CPU, da memória RAM e dos dispositivos de entrada e saída para o funcionamento de um computador.

Também compreendi que o kernel atua como núcleo do sistema operacional, coordenando a utilização dos recursos de hardware pelos programas.

### 🔐 Relação com a cibersegurança

Compreender o funcionamento dos sistemas operacionais é fundamental para estudar vulnerabilidades, gerenciamento de processos, permissões de acesso e proteção dos recursos computacionais.

### 📌 Status

Aula estudada — anotações registradas.

---

## 📖 Aula 02 — O que é o Linux

### 🎯 Objetivo da aula

Compreender o conceito de Linux, suas principais características, formas de utilização e diferentes distribuições.

### 🐧 O que é o Linux?

Linux é um kernel de código aberto utilizado como base para diferentes distribuições de sistemas operacionais.

Os sistemas baseados em Linux são amplamente utilizados em servidores, ambientes de desenvolvimento de software e infraestrutura tecnológica, além de computadores pessoais.

### 🖥️ Formas de interação com o Linux

O Linux pode ser utilizado por meio de diferentes interfaces:

- **Interface gráfica (GUI):** permite interagir com o sistema utilizando janelas, ícones, menus e aplicativos.
- **Interface de linha de comando (CLI):** permite interagir com o sistema por meio de comandos executados no terminal.

O terminal é especialmente importante para atividades de administração de sistemas, automação e gerenciamento de servidores.

### 📦 O que são distribuições Linux?

Uma distribuição Linux é um sistema composto pelo kernel Linux, ferramentas, aplicativos e outros componentes mantidos por empresas ou comunidades.

Cada distribuição pode apresentar características diferentes, de acordo com sua finalidade e seu público.

### 📋 Distribuições apresentadas

| Distribuição | Características |
|---|---|
| Debian | Conhecida pela estabilidade e manutenção comunitária. |
| Ubuntu | Voltada à facilidade de utilização em desktops e servidores. |
| Red Hat Enterprise Linux | Direcionada principalmente a ambientes corporativos. |
| Fedora | Conhecida pela adoção de tecnologias mais recentes. |
| SUSE Linux Enterprise | Voltada principalmente a soluções empresariais. |

### 💡 O que aprendi

Nesta aula, compreendi que o Linux é amplamente utilizado em servidores e por desenvolvedores de software.

Aprendi que é possível interagir com o sistema tanto por meio de uma interface gráfica quanto pela execução de comandos no terminal.

Também compreendi que existem diferentes distribuições Linux, que compartilham o mesmo kernel como base, mas possuem ferramentas, características e finalidades distintas.

### 🔐 Relação com a cibersegurança

O conhecimento sobre Linux é importante para diversas atividades de segurança da informação, como:

- Administração e proteção de servidores.
- Gerenciamento de usuários e permissões.
- Monitoramento de sistemas.
- Análise de registros (logs).
- Automação de tarefas de segurança.
- Utilização de ferramentas de análise de vulnerabilidades.

### 📌 Status

Aula estudada — anotações registradas.

### 🌐 Desenvolvimento e código aberto

O kernel Linux é desenvolvido de forma colaborativa por uma comunidade internacional de desenvolvedores, com contribuições de empresas e profissionais de tecnologia.

Seu código-fonte está disponível publicamente, permitindo sua utilização, análise, modificação e distribuição, respeitando os termos de sua licença.

### ⚖️ Diferenças entre Linux e Windows Server

| Característica | Linux | Windows Server |
|---|---|---|
| Código-fonte | Aberto | Proprietário |
| Desenvolvimento | Comunidades e empresas | Microsoft |
| Licenciamento | Varia conforme a distribuição | Licenciamento comercial |
| Interface | Gráfica e terminal | Gráfica e linha de comando |
| Personalização | Ampla possibilidade de personalização | Limitada aos recursos disponíveis |
| Aplicações | Servidores, redes e desenvolvimento | Servidores e ambientes corporativos |

Ambos podem ser utilizados em ambientes corporativos, sendo a escolha dependente das necessidades da infraestrutura e dos serviços utilizados.

Aprendi também que o Linux possui um modelo de desenvolvimento colaborativo e de código aberto, diferentemente do Windows Server, que é um sistema proprietário desenvolvido pela Microsoft.

Compreendi que ambos podem ser utilizados em servidores, apresentando diferentes características, modelos de licenciamento e possibilidades de personalização.

---

## 📖 Aula 03 — Diferenças entre o Linux Desktop e Linux Server

### 🎯 Objetivo da aula

Compreender as diferenças entre Linux Desktop e Linux Server e o modelo cliente-servidor.

| Característica | Linux Desktop | Linux Server |
|---|---|---|
| Finalidade | Uso pessoal e profissional | Fornecimento de serviços |
| Interface | Geralmente gráfica | Geralmente linha de comando |
| Aplicações | Navegadores e editores | Bancos de dados, sites e serviços de rede |

### 🌐 Modelo cliente-servidor

O cliente solicita recursos ou serviços; o servidor recebe e processa as solicitações e disponibiliza os recursos pela rede. Por exemplo, um navegador solicita uma página a um servidor web.

### 💡 O que aprendi

Compreendi que o Linux Desktop é voltado à interação direta com o usuário e o Linux Server geralmente ao fornecimento de serviços. Aprendi como clientes e servidores se comunicam por uma rede.

### 🔐 Relação com a cibersegurança

Esse modelo é importante para compreender controle de acesso, proteção de servidores e monitoramento de comunicações.

### 📌 Status

Aula estudada — anotações registradas.

## 🏁 Conclusão

Compreendi os fundamentos dos sistemas operacionais, o papel do kernel, as distribuições Linux, as interfaces e o modelo cliente-servidor.
