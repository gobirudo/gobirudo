<img align="right" src="https://komarev.com/ghpvc/?username=gobirudo&label=VISITAS&style=for-the-badge&color=ff2bd6">

<p align="center">
  <img src="./banner.svg" alt="Juan Gobira - Infra de dia, DevOps de madrugada" width="100%">
</p>

<h2 align="center">Juan Gobira · Analista de Infraestrutura 🛠️ se aventurando em DevOps 🚀</h2>

<p align="center">
  <a href="https://dashgamer.gobirudo.online"><img src="https://img.shields.io/badge/Dashboard_Gamer-no_ar-ff2bd6?style=for-the-badge&logo=nginx&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/juan-gobira-17810610a/"><img src="https://img.shields.io/badge/LinkedIn-conectar-0A66C2?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Inglês-intermediário-B22234?style=flat-square">
  <img src="https://img.shields.io/badge/Francês-intermediário-0055A4?style=flat-square">
</p>

---

## 🎸 Sobre mim

Sou analista de infraestrutura com **4+ anos no ecossistema Microsoft**: AD, Entra ID, M365, GPO, virtualização e backup. Passei pelo suporte na **Caldic** e pela infra na **ZoomHolding**, segurando servidor, usuário e política no lugar.

Agora estou **migrando pro mundo DevOps**: tudo que eu fazia clicando, quero ver virando código, pipeline e deploy automático.

- 🎮 **Gamer** de carteirinha. Criei até um site pra minha coleção: o [Dashboard Gamer](https://dashgamer.gobirudo.online).
- 🤘 **Rock** no fone enquanto o playbook roda.
- 🛹 **Skate**: cai, levanta, tenta de novo. Igual pipeline vermelho.
- 🍥 **Anime** pra recarregar o mana depois de um deploy de sexta.

---

## 🏆 Conquistas

<p align="center">
  <a href="https://learn.microsoft.com/pt-br/users/juangobirabozeo-0097/transcript">
    <img src="./conquistas.svg" alt="Certificações AZ-104, AZ-500, DP-900 e 5 Microsoft Applied Skills" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://learn.microsoft.com/pt-br/users/juangobirabozeo-0097/transcript"><img src="https://img.shields.io/badge/Microsoft_Learn-ver_transcript_verificado-0078D4?style=for-the-badge"></a>
</p>

---

## 🧰 Arsenal

| Área | Ferramentas | Na prática |
| :--- | :--- | :--- |
| **Identidade e M365** | Active Directory, Entra ID, GPO, Microsoft 365 | Usuários, grupos, políticas e acesso sob controle |
| **Virtualização** | VMware, Hyper-V | Servidores consolidados e fáceis de migrar |
| **Backup** | Veeam, Azure Blob Storage | Dado que volta quando o desastre chega |
| **Automação** | PowerShell, Bash | Tarefa repetida vira script |
| **Cloud** | Microsoft Azure (VNet, NSG, VMs, Entra ID) | Rede segmentada e acesso mínimo |
| **DevOps** 🆕 | Ansible, Jenkins, Git, Nginx, Let's Encrypt | Servidor reconstruído por código, deploy por pipeline |

<p align="left">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white">
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white">
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">
  <img src="https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white">
  <img src="https://img.shields.io/badge/Veeam-00B336?style=flat-square&logo=veeam&logoColor=white">
</p>

---

## 🔬 Laboratório DevOps no Azure

Meu campo de treino: um ambiente montado do zero, com **DEV e PRD**, onde tudo sobe por código.

```mermaid
flowchart LR
    U((🌐 Internet)) -->|HTTPS| E[EDGE<br/>Nginx + Let's Encrypt<br/>login Entra ID]
    E --> A[APP<br/>Apache + PHP]
    A --> D[(DB<br/>MariaDB)]
    M[MGMT<br/>Ansible + Jenkins] -. configura e faz deploy .-> E
    M -.-> A
    M -.-> D
    D -->|backup diário| B[(Azure Blob)]
```

- ⚙️ **Ansible**: roles para cada serviço. Apagou a VM? Um playbook e ela volta igual.
- 🔁 **Jenkins multibranch**: `develop` vai pro DEV, `main` vai pro PRD.
- 🔐 **Nginx + Let's Encrypt** na borda, com **login Entra ID** (oauth2-proxy) nas áreas restritas.
- 💾 **Backup** do banco e dos arquivos para o **Azure Blob**.

### 🕹️ No ar agora

| Projeto | O que é | Link |
| :--- | :--- | :--- |
| 🃏 **Dashboard Gamer** | Minha coleção de jogos em cartas, com raridade e molduras | [dashgamer.gobirudo.online](https://dashgamer.gobirudo.online) |
| 💰 **Finanças** | Controle financeiro com login Entra ID | [financas.gobirudo.online](https://financas.gobirudo.online) |
| 🗺️ **Diagrama** | A arquitetura do lab, desenhada | [diagrama.gobirudo.online](https://diagrama.gobirudo.online) |

---

## 🗺️ Missão atual

- [x] Ansible reconstruindo os servidores
- [x] Pipeline Jenkins DEV → PRD
- [x] HTTPS com Let's Encrypt
- [x] Login Entra ID nas áreas restritas
- [x] Backup para o Azure Blob
- [ ] Docker
- [ ] Terraform
- [ ] Monitoramento (Zabbix / Wazuh)

<p align="center"><i>🛹 Cair faz parte. Levantar é o deploy. 🤘</i></p>
