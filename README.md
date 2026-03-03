# 🖥️ TP1 DevOps - Virtualisation Linux

<div align="center">

![DevOps](https://img.shields.io/badge/DevOps-Virtualisation-blue?style=for-the-badge)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Tomcat](https://img.shields.io/badge/Tomcat_9-F8DC75?style=for-the-badge&logo=apache-tomcat&logoColor=black)
![Java](https://img.shields.io/badge/Java_8_11_17-ED8B00?style=for-the-badge&logo=java&logoColor=white)

**Application déployée avec succès sur Tomcat 9**

👤 **Auteur :** CHEIKH SALIOU DIENG  
🎓 **Classe :** DITI5 — 2025/2026  
📅 **Date :** Mars 2026

</div>

---

## 📋 Consignes

### Création de VM avec Vagrant :
- Créer une VM avec Vagrant : `srv-web`

### Déploiement d'une application web :
- Se connecter via SSH sur cette VM
- Installer JDK : 8, 11, 17 sur Ubuntu
- Installer Tomcat 9
- Déployer une application web Java
- Créer un script `deploy.sh` pour l'arrêt et la relance du serveur Tomcat sous forme de menu

---

## 🛠️ Prérequis

| Outil | Version | Description |
|-------|---------|-------------|
| macOS Apple Silicon | M1/M2 | Système hôte |
| Homebrew | latest | Gestionnaire de paquets |
| QEMU | 8.x | Moteur de virtualisation |
| Vagrant | 2.x | Gestionnaire de VMs |
| vagrant-qemu | latest | Plugin Vagrant pour QEMU |

### Installation des prérequis

```bash
# Installer QEMU
brew install qemu

# Installer Vagrant
brew install vagrant

# Installer le plugin vagrant-qemu
vagrant plugin install vagrant-qemu
```

---

## 🚀 Étape 1 : Lancer la VM

### Vagrantfile

```ruby
Vagrant.configure("2") do |config|

  config.vm.define "srv-web" do |web|
    web.vm.box = "perk/ubuntu-2204-arm64"
    web.vm.hostname = "srv-web"

    web.vm.network "forwarded_port", guest: 22, host: 2222, id: "ssh"
    web.vm.network "forwarded_port", guest: 8080, host: 8888

    web.vm.provider "qemu" do |qe|
      qe.arch = "aarch64"
      qe.machine = "virt,accel=hvf"
      qe.cpu = "host"
      qe.net_device = "virtio-net-pci"
      qe.memory = "2048"
      qe.smp = "2"
      qe.ssh_port = "2222"
    end
  end

end
```

### Lancer la VM

```bash
vagrant up --provider=qemu
```

### Se connecter en SSH

```bash
vagrant ssh srv-web
```

> 📸 *Capture : VM démarrée et connexion SSH*

---

## ☕ Étape 2 : Installer JDK 8, 11, 17

```bash
# Mise à jour des paquets
sudo apt update

# Installation des 3 versions de JDK
sudo apt install -y openjdk-8-jdk openjdk-11-jdk openjdk-17-jdk

# Vérifier les versions installées
update-java-alternatives --list

# Configurer la version par défaut (Java 11 pour Tomcat)
sudo update-alternatives --config java
```

> 📸 *Capture : Les 3 versions de JDK installées*

---

## 🐱 Étape 3 : Installer Tomcat 9

```bash
# Créer un utilisateur dédié
sudo useradd -m -U -d /opt/tomcat -s /bin/false tomcat

# Télécharger Tomcat 9
cd /tmp
wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.98/bin/apache-tomcat-9.0.98.tar.gz

# Extraire et installer
sudo tar -xzf apache-tomcat-9.0.98.tar.gz -C /opt/tomcat/
sudo ln -s /opt/tomcat/apache-tomcat-9.0.98 /opt/tomcat/latest
sudo chown -R tomcat: /opt/tomcat
sudo chmod 755 /opt/tomcat /opt/tomcat/latest

# Créer le service systemd
sudo nano /etc/systemd/system/tomcat.service
```

**Contenu du fichier `tomcat.service` :**

```ini
[Unit]
Description=Tomcat 9 servlet container
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-11-openjdk-arm64"
Environment="CATALINA_HOME=/opt/tomcat/latest"
ExecStart=/opt/tomcat/latest/bin/startup.sh
ExecStop=/opt/tomcat/latest/bin/shutdown.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
# Démarrer et activer Tomcat
sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl enable tomcat

# Vérifier le statut
sudo systemctl status tomcat
```

> 📸 *Capture : Tomcat actif et running*

---

## 🌐 Étape 4 : Déployer l'application

```bash
# Télécharger l'application Java
cd /tmp
wget https://tomcat.apache.org/tomcat-9.0-doc/appdev/sample/sample.war

# Déployer dans Tomcat
sudo cp sample.war /opt/tomcat/latest/webapps/
sudo chown tomcat: /opt/tomcat/latest/webapps/sample.war

# Vérifier le déploiement
sudo ls /opt/tomcat/latest/webapps/
```

> 📸 *Capture : Fichier sample.war déployé*

---

## ✅ Étape 5 : Tester l'application

```bash
# Tester depuis la VM
curl http://localhost:8080/sample/
```

Depuis le navigateur sur Mac, créer un tunnel SSH :

```bash
ssh -L 8888:localhost:8080 vagrant@127.0.0.1 -p 2222 \
  -i .vagrant/machines/srv-web/qemu/private_key -N
```

Puis ouvrir : **http://localhost:8888/sample/**

> 📸 *Capture : Page web "Hello World" accessible dans le navigateur*

---

## 🎛️ Étape 6 : Tester le menu de gestion

### Script `deploy.sh`

```bash
#!/bin/bash

echo "=============================="
echo "   Gestion Tomcat 9 - Menu   "
echo "=============================="
echo ""

while true; do
    echo "Que voulez-vous faire ?"
    echo "1) Démarrer Tomcat"
    echo "2) Arrêter Tomcat"
    echo "3) Redémarrer Tomcat"
    echo "4) Vérifier le statut"
    echo "5) Quitter"
    echo ""
    read -p "Votre choix [1-5]: " choix

    case $choix in
        1)
            echo "Démarrage de Tomcat..."
            sudo systemctl start tomcat
            echo "Tomcat démarré !"
            ;;
        2)
            echo "Arrêt de Tomcat..."
            sudo systemctl stop tomcat
            echo "Tomcat arrêté !"
            ;;
        3)
            echo "Redémarrage de Tomcat..."
            sudo systemctl restart tomcat
            echo "Tomcat redémarré !"
            ;;
        4)
            echo "Statut de Tomcat :"
            sudo systemctl status tomcat
            ;;
        5)
            echo "Au revoir !"
            exit 0
            ;;
        *)
            echo "Choix invalide, réessayez."
            ;;
    esac
    echo ""
done
```

```bash
# Rendre le script exécutable
chmod +x ~/deploy.sh

# Lancer le script
~/deploy.sh
```

> 📸 *Capture : Menu deploy.sh en fonctionnement*

---

## 📁 Structure du projet

```
TP1-DevOps-virtualisation-Linux/
├── Vagrantfile          # Configuration de la VM
├── deploy.sh            # Script de gestion Tomcat
├── .gitignore           # Fichiers à ignorer
├── README.md            # Documentation du projet
└── images/              # Captures d'écran
```

---

## 🔧 Commandes utiles

```bash
vagrant up --provider=qemu    # Démarrer la VM
vagrant ssh srv-web           # Se connecter en SSH
vagrant halt                  # Arrêter la VM
vagrant destroy               # Supprimer la VM
vagrant status                # Vérifier l'état de la VM
```

---

<div align="center">

© 2026 CHEIKH SALIOU DIENG | DITI5 | TP DevOps

</div>
