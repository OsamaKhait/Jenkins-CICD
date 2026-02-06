# Jenkins Master/Agent avec Ansible

## Architecture

```
VM1 (Jenkins Master)          VM2 (Jenkins Agent)
├── Java JDK 17               ├── Java JDK 17
├── Jenkins Server            ├── Docker
└── Port 8080, 50000          └── Jenkins Agent
```

## Prérequis

1. **2 VMs Linux** (Debian/Ubuntu)
2. **Ansible installé** sur votre machine locale
3. **Accès SSH** aux deux VMs

## Configuration

### 1. Modifier l'inventaire

Éditez `inventories/hosts.ini` avec les IPs de vos VMs :

```ini
[jenkins_master]
jenkins-server ansible_host=192.168.1.10

[jenkins_agent]
jenkins-agent ansible_host=192.168.1.11

[all:vars]
ansible_user=votre_user
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### 2. Lancer le déploiement

```bash
# Déployer tout
ansible-playbook -i inventories/hosts.ini site.yml

# Ou séparément :
# Jenkins Master uniquement
ansible-playbook -i inventories/hosts.ini playbooks/jenkins-master.yml

# Jenkins Agent uniquement
ansible-playbook -i inventories/hosts.ini playbooks/jenkins-agent.yml
```

## Configuration de l'Agent Jenkins

Après le déploiement, configurez l'agent dans Jenkins :

1. Accédez à Jenkins : `http://<IP_MASTER>:8080`
2. Utilisez le mot de passe initial affiché par Ansible
3. Installez les plugins suggérés
4. Allez dans **Manage Jenkins → Nodes**
5. Cliquez **New Node**
   - Name: `agent-1`
   - Type: Permanent Agent
6. Configurez :
   - Remote root directory: `/var/lib/jenkins/agent`
   - Launch method: **Launch agent by connecting it to the controller**
7. Copiez le **secret** affiché
8. Sur la VM agent, mettez à jour le service :

```bash
sudo sed -i 's/YOUR_SECRET_HERE/<VOTRE_SECRET>/' /etc/systemd/system/jenkins-agent.service
sudo systemctl daemon-reload
sudo systemctl enable jenkins-agent
sudo systemctl start jenkins-agent
```

## Utiliser Docker depuis Jenkins

L'agent Jenkins a accès à Docker. Dans vos pipelines :

```groovy
pipeline {
    agent { label 'agent-1' }
    stages {
        stage('Test Docker') {
            steps {
                sh 'docker --version'
                sh 'docker ps'
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
    }
}
```

## Structure du projet

```
Jenkins/
├── inventories/
│   └── hosts.ini
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── jenkins-master.yml
│   └── jenkins-agent.yml
├── roles/
│   ├── java/
│   │   └── tasks/main.yml
│   ├── jenkins-master/
│   │   └── tasks/main.yml
│   ├── docker/
│   │   └── tasks/main.yml
│   └── jenkins-agent/
│       ├── tasks/main.yml
│       └── templates/jenkins-agent.service.j2
├── site.yml
└── README.md
```

## Ports à ouvrir

| VM | Port | Usage |
|----|------|-------|
| Master | 8080 | Interface web Jenkins |
| Master | 50000 | Communication avec agents |
