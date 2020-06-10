## Set up n8n locally

### 1. Install build tools

```
# Linux
apt-get install -y build-essential python

# Windows
npm install -g windows-build-tools
```

### 2. Install lerna and CLI tool

```
npm i lerna -g
npm i n8n-node-dev
```

### 3. Clone our fork

```
git clone https://github.com/MLH-Fellowship/n8n.git
```

### 4. Install dependencies and build

```
cd n8n
lerna bootstrap --hoist
npm run build
```