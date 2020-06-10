# Welcome to the n8n wiki!

## Setup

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

## Develop

### 1. Create a feature branch

```
git checkout -b my-new-node
```

### 2. Make a new node

```
cd packages/nodes-base/nodes/
n8n-node-dev new
```

The [CLI tool](https://github.com/n8n-io/n8n/tree/master/packages/node-dev) will ask if you 
1. whether you are making a node or credentials, 
2. if a node, whether you are making:
- an execution node, called when the workflow is executed,
- a trigger node, called when the workflow is activated, or
- a webhook node, called when the webhook is called, and
3. the name and description of the node, or the name of the credentials.

