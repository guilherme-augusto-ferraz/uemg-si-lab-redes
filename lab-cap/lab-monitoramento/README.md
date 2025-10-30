## Ferramentas utilizadas

add aplicação insegura http

### Docker

```bash
sudo apt update
```

```bash
sudo apt-get install ca-certificates curl gnupg lsb-release
```

```bash
sudo mkdir -p /etc/apt/keyrings
```

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

```bash
sudo tee /etc/apt/sources.list.d/docker2.list > /dev/null <<'EOF'
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable
EOF
```


### Filezilla

```bash
sudo apt update
sudo apt install filezilla 
```


### MySQL Workbench

```bash
sudo apt install snapd
sudo systemctl enable --now snapd.socket
sudo snap install mysql-workbench-community
```

```bash
echo 'export PATH=$PATH:/snap/bin' | sudo tee /etc/profile.d/snap-path.sh > /dev/null
sudo chmod +x /etc/profile.d/snap-path.sh
```

```bash
sudo tee /usr/share/applications/mysql-workbench.desktop > /dev/null <<'EOF'
[Desktop Entry]
Name=MySQL Workbench (Snap)
Comment=MySQL Workbench Community Edition
Exec=/snap/bin/mysql-workbench-community
Icon=/snap/mysql-workbench-community/current/meta/gui/icon.png
Terminal=false
Type=Application
Categories=Development;Database;
StartupNotify=true
EOF
```
