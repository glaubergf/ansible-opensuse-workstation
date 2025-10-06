<!---
# ================================================================
Projeto:    ansible-opensuse-workstation
---
Descrição:  Automatiza o update do sistema atual e prepara para o 
upgrade de versão do Leap 15.6 para 16.0
---
Autor:      Glauber GF (mcnd2)
Criado em:  2025-10-01
Atualizado: 2025-10-03
# ================================================================
--->

# Configurar o openSUSE Leap com Ansible

![Image](https://github.com/glaubergf/ansible-opensuse-workstation/blob/main/images/opensuse16.0.png)

![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)

## 📜 Sobre o Projeto

Este projeto utiliza o **Ansible** para automatizar a configuração do **openSUSE Leap 15.6** (*upgrade de release*) poupando tempo e trabalho manual.

## 🪄 O que ele realiza

- Atualiza todos os pacotes do sistema.
- Backup dos repositórios atuais.
- Localiza os repositórios de terceiros e desabilita.
- Mostra o versão atual do sistema.
- Atualiza os repositórios par a nova versão.
- Localiza os repositórios de update e desabilita.
- Executa o upgrade do sistema.
- Salva a saida do upgrade em arquivo.
- Reinicia o sistema para aplicar as mudanças.

## 🧩 Tecnologias Utilizadas

![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white&style=for-the-badge)  
- [Ansible](https://www.ansible.com/) — Automação de configuração e provisionamento.  

![openSUSE](https://img.shields.io/badge/openSUSE-73BA25?logo=opensuse&logoColor=white&style=for-the-badge)
- [openSUSE](https://en.opensuse.org/) — Sistema operacional do guest.  

## 💡 Motivação

Com o lançamento da nova release do openSUSE Leap 16.0, e com a nova ferramenta para upgrade, o *opensuse-migration-tool*, com toda essa facilidade manual, tentei por em uma automação com o Ansible e não foi possível, nem chamando um script em shell não deu certo pois tem a necessidade de uma interação no que parece o ncurses, com isso, foi desenvolvi em modo hardcore mesmo com o comando *zypper dup* com toda preparação do ambientes antes.

## 🛠️ Pré-requisitos

- ✅ Ansible instalado no host.
- ✅ Usuário com permissão de root no guest.
- ✅ SSH configurado para acesso ao guest.
- ✅ Python versão ≥ 3.7 para os módulos recentes (community.general.zypper etc.) no guest.

## 📂 Estrutura do Projeto

```
ansible-opensuse-workstation
├── group_vars
│   └── all.yml
├── images
│   ├── opensuse15.6.png
│   └── opensuse16.0.png
├── notes
│   └── python-version.txt
├── roles
│   └── dup
│       ├── tasks
│       │   ├── dup.yml
│       │   └── main.yml
│       └── vars
│           └── main.yml
├── ansible.cfg
├── hosts
├── LICENSE
├── main.yml
└── README.md
```

## 🚀 Tasks por Role em ordem de execução

- ✅ **dup**
```
- Garantir que o sistema esteja atualizado antes do upgrade
- Backup dos repositórios atuais
- Localizar todos os repositórios no sistema
- Inicializar lista de repositórios de terceiros
- Montar lista de repositórios de terceiros (id, name, url)
- Mostrar repositórios de terceiros detectados (id, name, url)
- Desabilitar repositórios de terceiros antes do upgrade
- Detectar versão atual do openSUSE Leap
- Mostrar versão atual detectada
- Encontrar arquivos .repo no host remoto
- Atualizar arquivos .repo da versão atual para Leap {{ leap_target }}
- Localizar todos os repositórios no sistema
- Inicializar lista de repositórios de update
- Montar lista de repositórios de update (id, name, url)
- Mostrar repositórios de update detectados (id, name, url)
- Desabilitar repositórios de update herdados
- Executar zypper dup para Leap {{ leap_target }}
- Mostrar resultado do upgrade
- Salvar resultado do upgrade em um arquivo
- Reiniciar o sistema após upgrade para aplicar mudanças
```

## 📄 Ordem de execução das Roles

- **Atualizar release openSUSE Leap 15.6 / Leap 16.0** → dup

## ▶️ Fluxo de Funcionamento

1. Clonar o repositório.

```
git clone https://github.com/glaubergf/ansible-opensuse-workstation.git
cd ansible-opensuse-workstation
```

2. Editar o inventário (hosts) e variáveis conforme o ambiente.

3. Executar o playbook completo. Comente a linha no arquivo *main.yml* caso não queira que alguma role seja executada.

```
ansible-playbook -i hosts main.yml
```

4. Executar role específica (ex: dup).

```
ansible-playbook -i hosts main.yml -t dup
```

## 🤝 Contribuições

Contribuições são bem-vindas!

## 📜 Licença

Este projeto está licenciado sob os termos da **[GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html)**.

### 🏛️ Aviso Legal

```
Copyright (c) 2025

Este programa é software livre: você pode redistribuí-lo e/ou modificá-lo
sob os termos da Licença Pública Geral GNU conforme publicada pela
Free Software Foundation, na versão 3 da Licença.

Este programa é distribuído na esperança de que seja útil,
mas SEM NENHUMA GARANTIA, nem mesmo a garantia implícita de
COMERCIALIZAÇÃO ou ADEQUAÇÃO A UM DETERMINADO FIM.

Veja a Licença Pública Geral GNU para mais detalhes.
```
