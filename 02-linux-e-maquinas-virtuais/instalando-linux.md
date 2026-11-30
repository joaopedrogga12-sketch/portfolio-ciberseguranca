# 🐧 Instalando o Linux

**Plataforma:** DIO  
**Bootcamp:** Santander Cibersegurança do Zero à Prática

## 📝 Conteúdos estudados

- [x] Distribuições utilizadas no curso.
- [x] Realizando o download do VirtualBox.
- [x] Instalando o VirtualBox.
- [x] Criando máquinas virtuais.
- [x] Instalando o Linux Ubuntu em MV.
- [x] Desligando máquina virtual — salvar estado.
- [x] Criando uma conta na AWS.
- [x] AWS — criando uma máquina virtual em nuvem (EC2).
- [x] Utilizando o WSL.
- [x] Questionário.

## 📈 Status

🟢 Curso concluído — 100%.

---

## 📖 Aula 01 — Distribuições utilizadas no curso

### 🎯 Objetivo da aula

Conhecer a distribuição Linux utilizada nas próximas atividades de instalação e virtualização.

### 💡 O que aprendi

Nesta aula introdutória, conheci o Ubuntu Server como distribuição utilizada no curso e a proposta de estudar Linux em máquinas virtuais.

Como complemento, a virtualização permite preparar um ambiente de estudos separado do sistema operacional principal.

### 📌 Status

Conteúdo introdutório registrado. Instalação e criação de máquinas virtuais ainda não documentadas como atividades realizadas pessoalmente.

---

## 📖 Aula 02 — Realizando o download do VirtualBox

### 🎯 Objetivo da aula

Compreender o conceito de virtualização e conhecer o VirtualBox como ferramenta para preparar máquinas virtuais.

### 🖥️ O que é uma máquina virtual?

Uma máquina virtual é um ambiente computacional criado por software que disponibiliza recursos de hardware virtualizados. Nesse ambiente, é possível instalar um sistema operacional e executar aplicativos utilizando parte dos recursos do computador físico.

### ⚙️ Conceitos de virtualização

- **Host:** computador e sistema operacional que hospedam a máquina virtual.
- **Guest:** sistema operacional convidado executado na máquina virtual.
- **VirtualBox:** software de virtualização que permite criar e gerenciar máquinas virtuais.
- **Recursos virtualizados:** processamento, memória RAM, armazenamento e outros dispositivos disponibilizados à máquina virtual.

### 💻 Demonstração da aula

O professor apresentou o site oficial do VirtualBox para iniciar a preparação do ambiente de virtualização.

### 💡 O que aprendi

Compreendi que é possível instalar um sistema operacional e outros programas dentro de uma máquina virtual, utilizando recursos do computador físico. Aprendi que o VirtualBox permite preparar um ambiente separado do sistema operacional principal para estudar Linux.

### 🔐 Relação com a cibersegurança

Como complemento, máquinas virtuais podem ser utilizadas para montar laboratórios de testes em ambientes controlados. O isolamento depende das configurações adotadas e não é absoluto.

### 📌 Status

Conteúdo estudado — demonstração registrada. Download e instalação pessoal ainda não confirmados.

---

## 📖 Aula 03 — Instalando o VirtualBox

### 💡 O que aprendi

Acompanhei a demonstração de instalação do VirtualBox, preparando o ambiente de virtualização para a criação de máquinas virtuais e a posterior instalação do Ubuntu Server.

### 📌 Status

Videoaula estudada — demonstração registrada. Instalação pessoal ainda não confirmada.

---

## 📖 Aula 04 — Criando máquinas virtuais

### 🎯 Objetivo da aula

Compreender o processo de criação e preparação de uma máquina virtual no VirtualBox para instalar o Linux.

### 💻 Demonstração prática

O professor demonstrou a criação e inicialização de uma máquina virtual destinada ao Ubuntu, utilizando o VirtualBox. Também abordou a utilização de comandos no prompt de comando do Windows (CMD).

### ⚙️ Conceitos complementares

- Seleção do sistema operacional convidado.
- Configuração de memória RAM e recursos de processamento.
- Preparação do armazenamento virtual.
- Inicialização da máquina virtual.

### 💡 O que aprendi

Compreendi como o VirtualBox permite criar e preparar uma máquina virtual utilizando recursos do computador físico para executar um sistema operacional convidado.

### 📌 Status

Videoaula estudada — demonstração do professor registrada. Os comandos específicos, os valores das configurações e a execução pessoal não foram confirmados.

---

## 📖 Aula 05 — Instalando o Linux Ubuntu em MV

### 🎯 Objetivo da aula

Compreender a instalação e configuração inicial do Ubuntu Server em uma máquina virtual no VirtualBox.

### 💻 Demonstração prática

O professor demonstrou a instalação do Ubuntu Server em uma máquina virtual hospedada no Windows, incluindo a seleção do idioma, as opções de instalação e a inicialização do sistema.

Na tela de inicialização, foram apresentados registros do cloud-init, a geração de chaves de identificação do servidor SSH e a solicitação de usuário e senha no terminal.

### 💡 O que aprendi

Compreendi que uma máquina virtual permite instalar e configurar um sistema operacional convidado sem substituir o sistema operacional principal. Aprendi sobre as opções iniciais de instalação e o acesso ao Ubuntu Server por meio do terminal.

### 📌 Status

Videoaula estudada — demonstração do professor registrada. Instalação pessoal e configurações específicas ainda não confirmadas.

---

## 📖 Aula 06 — Desligando máquina virtual — Salvar Estado

### 🎯 Objetivo da aula

Compreender como desligar, iniciar e preservar o estado de uma máquina virtual corretamente.

### 💻 Demonstração prática

O professor demonstrou o desligamento e a retomada de uma máquina virtual no VirtualBox, incluindo a opção de salvar seu estado.

### ⚙️ Formas de encerramento

- **Shutdown:** desligamento ordenado do sistema operacional.
- **Salvar estado:** preserva o estado de execução para retomada posterior.
- **Desligamento forçado:** interrompe a execução abruptamente e pode causar perda de dados.

### 📝 Configurações observadas na máquina virtual do professor

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu 64 bits |
| Memória RAM | 1024 MB |
| Disco virtual | VDI, 20 GB |
| Rede | Modo Bridge |
| Aceleração | VT-x/AMD-V |

### ⌨️ Comando complementar

```bash
sudo shutdown -h now
```

O comando solicita o desligamento imediato e ordenado do Linux. Registrado como referência técnica complementar, não como comando executado pessoalmente.

### 💡 O que aprendi

Compreendi a importância de desligar corretamente uma máquina virtual e a diferença entre encerrar o sistema operacional e salvar seu estado para continuar as atividades posteriormente.

### 📌 Status

Videoaula estudada — demonstração do professor registrada.

---

## 📖 Aula 07 — Criando uma conta na AWS

### 🎯 Objetivo da aula

Conhecer a plataforma Amazon Web Services (AWS) e acompanhar a criação de uma conta para utilização de serviços em nuvem.

### ☁️ Demonstração da aula

O professor apresentou o site da AWS, o processo de criação de conta e as ofertas de utilização gratuita disponíveis na época da gravação.

### 🛠️ Serviços apresentados

| Serviço | Finalidade |
|---|---|
| Amazon EC2 | Instâncias computacionais na nuvem. |
| Amazon S3 | Armazenamento de objetos. |
| Amazon RDS | Bancos de dados relacionais gerenciados. |
| Amazon DynamoDB | Banco de dados NoSQL. |
| AWS Lambda | Execução de código sem gerenciamento direto de servidores. |
| Amazon SageMaker | Recursos para Machine Learning. |

### 💡 O que aprendi

Compreendi que a AWS disponibiliza recursos computacionais na nuvem, permitindo utilizar máquinas virtuais e outros serviços sem depender exclusivamente do hardware local.

### 🔐 Cuidados complementares

Antes de provisionar recursos, é importante verificar as condições vigentes de gratuidade, possíveis cobranças, permissões de acesso e proteção das credenciais. As ofertas exibidas na aula são históricas e não representam necessariamente as condições atuais.

### 📌 Status

Videoaula estudada — demonstração do professor registrada. Criação de conta pessoal e contratação de serviços não confirmadas.

---

## 📖 Aula 08 — AWS: Criando uma máquina virtual em nuvem (EC2)

### 🎯 Objetivo da aula

Compreender como criar e configurar uma instância Linux na infraestrutura de computação em nuvem da AWS.

### 💻 Demonstração prática

O professor apresentou o serviço Amazon EC2 no console da AWS e demonstrou a configuração de uma instância, incluindo a criação de um par de chaves para autenticação remota.

### ⚙️ Configurações observadas

| Configuração | Opção apresentada |
|---|---|
| Serviço | Amazon EC2 |
| Região | Norte da Virgínia |
| Nome do par de chaves | Ubuntu-AWS |
| Algoritmo selecionado | RSA |
| Formato da chave privada | .pem (OpenSSH) |

A interface também apresentou ED25519 como alternativa de algoritmo e .ppk como formato para utilização com PuTTY.

### 💡 O que aprendi

Compreendi que o Amazon EC2 permite criar máquinas virtuais utilizando a infraestrutura da AWS, diferentemente do VirtualBox, que utiliza os recursos do computador local.

Aprendi também sobre a utilização de pares de chaves para autenticação no acesso remoto às instâncias Linux por SSH.

### 🔐 Relação com a cibersegurança

Como complemento técnico, é importante proteger a chave privada, restringir o acesso de rede ao necessário e verificar possíveis cobranças dos recursos provisionados. Chaves privadas não devem ser publicadas em repositórios Git.

### 📌 Status

Videoaula estudada — demonstração do professor registrada. Criação de instância e conexão SSH pessoais não confirmadas.

---

## 📖 Aula 09 — Utilizando o WSL

### 🎯 Objetivo da aula

Compreender como executar um ambiente Linux integrado ao Windows por meio do Windows Subsystem for Linux (WSL).

### 💻 Demonstração prática

O professor apresentou a documentação do WSL e abordou a configuração do hipervisor do Windows pelo CMD. Na captura, a configuração hypervisorlaunchtype aparece como Auto.

### ⌨️ Comando estudado

```cmd
bcdedit /set hypervisorlaunchtype auto
```

Configura a inicialização automática do hipervisor. Deve ser executado com privilégios administrativos quando necessário, podendo exigir reinicialização. A sintaxe foi normalizada como referência técnica a partir das anotações da aula.

### 💡 O que aprendi

Compreendi que o WSL permite utilizar ferramentas e ambientes Linux dentro do Windows sem configurar manualmente uma máquina virtual tradicional. O WSL 2 utiliza virtualização gerenciada pelo sistema.

### 📌 Status

Videoaula estudada — demonstração registrada. Execução pessoal do comando e instalação do WSL não confirmadas.

---

## 🏁 Conclusão dos conteúdos

Estudei três alternativas para executar Linux: máquinas virtuais locais com VirtualBox, instâncias em nuvem com Amazon EC2 e ambientes integrados ao Windows com WSL. Conheci conceitos de virtualização, instalação do Ubuntu Server, desligamento seguro, autenticação SSH e configuração do hipervisor.

Questionário final concluído, conforme confirmação do estudante.
