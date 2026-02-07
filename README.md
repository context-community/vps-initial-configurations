# VPS Setup


## 🛠 Server Level Configs

### Step 1:  Initialize the VPS 

Login to your VPS using SSH remote connection:

```bash
sudo apt update
```
```bash
sudo apt upgrade
```

### Step 2: Install Docker

Place all three repositories in **one folder** to keep the project organized:

```bash
sudo apt update
```
```bash
sudo apt install ca-certificates curl gnupg lsb-release -y
```
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | 
```
```bash
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```
```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
```bash
sudo apt update
```
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```
Test docker installation by checking the version:
```bash
docker -v
```

### Step 3: Install Nginx

```bash
sudo apt install nginx
```

### Step 4: Install and enable ufw

 
```bash
sudo ufw enable
```
Allow port 22 (Important for SSH connection)

```bash
sudo ufw alow 22
```

> If you forgot to allow port 22 and can no longer connect to the VPS using **SSH**, you have to use **VNC** to gain access to the server again. 

### Step 5: Install CertBot and Python-3


```bash
sudo apt install certbot python3-certbot-nginx
```

Configure an SSL for Nginx

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

> Certbot is used for each domain and **Nginx** server to add a free ssl for your **DNS**, please use it after you add your **Nginx** configurations, and it will automatically detect the server domain inside **Nginx** files and add the generated ssl files.


### Step 6: Add and Configure Users with remote SSH

First you need to add a user
```bash
sudo adduser <username>
```
> It will ask you a couple of questions about the user info and password.

Add the user to docker group

```bash
sudo usermod -aG docker <username>
```

```bash
su - <username>
```
Add your public SSH key to the authorized_keys inside .ssh folder
```bash
nano ~/.ssh/authorized_keys
```
> Get your public ssh key from your computer and paste it here.

## User Level Configs


### Step 1: Create SSH keys to authenticate with GitHub

Inside ```.ssh``` folder generate an ssh key with the name of the GitHub repository (e.g. frontend, backend)

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

> You will be asked to add some information like phrases and so.

Create a config file inside ```.ssh``` folder to add configs for multiple GitHub repository authentication

```bash
nano ~/.ssh/config
```

> Paste the next configurations into your ssh config file and change the names according to the repository name.

```bash
Host <frontend>
  HostName github.com
  User git
  IdentityFile ~/.ssh/<frontend_ssh_key_file_name>

Host <backend>
  HostName github.com
  User git
  IdentityFile ~/.ssh/<backend_ssh_key_file_name>
```

### Step 2: Clone a project from GitHub

> Make sure the name of the repository host matches the host file where you linked the generated ssh file.

```bash
git clone git@<frontend>:example/frontend.git
```

```bash
git clone git@<backend>:example/backend.git
```

### Step 3: Setup CI/CD with GitHub Actions

> Pipelines for GitHub Actions runs on each project separately, and you need to add variables for each one.

- Open GitHub repository settings and navigate to **Secrets and variables** then go to **Actions**, under **Action** you will see a button with a title **New repository secret**, click on that.
- Add the following secrets according to your environment:

```js
Name: SERVER_USERNAME
Secret: <server username> // e.g. root
```
```js
Name: SERVER_HOST
Secret: <server IP address> // e.g. 153.0.5.10
```
```js
Name: SERVER_SSH_KEY
Secret: <repository ssh private key> // e.g. .ssh/frontend

// make sure to copy the private key not the public key
```	
```js
Name: PROJECT_PATH
Secret: <project path on the server> // e.g. ~/projects/frontend

// this is where you clone your project on the server
```

- Make sure you have this on your project's root directory:
```bash
.github/
	└── workflows/ 
			├── deploy.yml		
```
- Paste this code inside your ```deploy.yml``` file.
```yml
name: CI/CD
on:
	push:
		branches:
			- <main_branch>

jobs:
	deploy:
		runs-on: ubuntu-latest
		steps:
		- uses: actions/checkout@v2
		- uses: webfactory/ssh-agent@v0.9.0
		  with:
			ssh-private-key: ${{ secrets.SSH_KEY }}
		- name: deploy to production
			uses: matheusvanzan/sshpass-action@v2
			with:
				host: ${{ secrets.SERVER_HOST }}
				user: ${{ secrets.SERVER_USERNAME }}
				key: ${{ secrets.SSH_KEY }}
				run: |
					cd ${{ secrets.PROJECT_PATH }}
					git pull origin <branch_name>
					# Add any additional deployment commands here, such as restarting services or running migrations
```

Now push some changes to the CI/CD branch and wait for updated to be deployed.

### Step 4: Setup Nginx (with DNS forwarding)

Create an Nginx server:

```bash
sudo nano /etc/nginx/sites-enabled/my_project
```
Then paste this configurations and modify what's needed to be changed:

```bash
server {
	listen 80;
	server_name example.com www.example.com;

	location / {
		proxy_pass http://<container_id|localhost>:<app_port>;
	}
}
```

```bash
sudo nginx -t
```

If test is succeeded run:

```bash
sudo systemctl reload nginx
```

Now open a browser and test your project.
