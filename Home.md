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
git checkout -b my-new-integration
```

### 2. Make a new node

```
cd packages/nodes-base/nodes/
n8n-node-dev new
```

The [CLI tool](https://github.com/n8n-io/n8n/tree/master/packages/node-dev) will ask if you 
1. whether you are making a node or credentials, 
2. if a node, whether you are making:
- a **regular node**, called when the workflow is executed,
- a **trigger node**, called when the workflow is activated, or
- a **webhook node**, called when the webhook is called, and
3. the name and description of the node, or the name of the credentials.
4. If the node needs credentials, run the CLI again in `/packages/nodes-base/credentials/` and create them.
5. Add the path to the new node (and credentials if applicable) to `packages/nodes-base/credentials/package.json`, `dist/nodes/MyNewIntegration/MyNewIntegration.node.js`.
6. Add an 60×60 PNG icon for the new node. **Where exactly?**

### 3. Add functionality to the node

Best practices: 
- Use `localhost:8080` (**When do we use the default `localhost:5678`?**)
- [How to use all Node properties](https://github.com/n8n-io/n8n/tree/master/packages/node-dev#node-type)
- **How to autoformat our code based on `.editorconfig` in VSCode?**

### 4. Run the node

You can choose to develop by:
1. starting and restarting with `npm run start` or 
2. running the node in development mode.

To run the node in development mode:

```
# bash1
cd packages/nodes-base/nodes/MyNewIntegration
n8n-node-dev build --watch

# bash 2 - at project root dir
npm run dev
```

This will transpile your node's TypeScript code into JavaScript on every change you make. The transpiled files will end up at `~/.n8n/custom/`. However, this will only hot-reload the `execute()` in the node, not the parameters.

> When developing n8n must get restarted and the browser reloaded every time parameters of a node change (like new ones added, removed or changed). Only then will the new data be loaded and the node displayed correctly. If only the code of the node changes (the execute method) than it is not needed as each workflow automatically starts a new process and so will always load the latest code. 
—[Source](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#create-a-new-node-to-contribute-to-n8n)
