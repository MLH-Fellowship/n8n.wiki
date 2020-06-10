# Welcome to the n8n wiki!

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

## Develop a new node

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

### Troubleshooting

- `n8n-node-dev new` fails with mintty (Git Bash) on Windows. Use another terminal, like the one built into VSCode.
- `n8n-node-dev build` fails with mintty (Git Bash) on Windows. You can fix this by changing the path to the TypeScript used by theb CLI utility, [reverting this line](https://github.com/n8n-io/n8n/pull/293/files). Workaround only!

### 3. Add functionality to the node

Best practices: 
- Use `localhost:8080` (**When do we use the default `localhost:5678`?**)
- For a description of all node properties, see [here](https://github.com/n8n-io/n8n/tree/master/packages/node-dev#node-type)
- **How to autoformat our code based on `.editorconfig` in VSCode?**
- `getNodeParameter()` takes two mandatory arguments, `parameterName` and `itemIndex`. **How exactly do we use the second argument?**
- **When to use `this.helpers.returnJsonArray(returnData)` vs. `this.prepareOutputData(items)`**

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
— [Source](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#create-a-new-node-to-contribute-to-n8n)

### Troubleshooting

- If you are running a Webhook node, you might get `Webhook cannot work on localhost.` In this case, start the node with `./packages/cli/bin/n8n start --tunnel` See [this community answer](https://community.n8n.io/t/npm-run-start-tunnel-not-working-locally-for-github-trigger/1246).
- When starting and stopping localhost, you might hit an error preventing you from ctrl+c'ing the process. In that case, in Windows you can kill the process manually by doing `netstat -ano | findstr "PID :8080"`, take note of the number and `tskill [number]`.

## Submit your code

1. Check if everything builds in production mode: `npm run build`
2. Check your code against the [checklist](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#checklist-before-submitting-a-new-node).
3. Create your own tests **details?**
4. Run all tests with `npm run test`
5. Extend the docs at `/docs`. You can [use docsify](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#extend-documentation) to serve them.
6. Push your branch to our fork: `git push origin my-new-integration`
7. Open a pull request against `n8n/master`. Prefix the title with `[WIP]` and in the description mention you're with MLH and explain your creation or fix. See [example](https://github.com/n8n-io/n8n/pull/643).
8. Sign the Contributor License Agreement.

## Get help

- [Main documentation](https://docs.n8n.io)
- [CLI tool documentation](https://github.com/n8n-io/n8n/tree/master/packages/node-dev)
- [Contributing Guidelines](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md)
- [Community Forum](https://community.n8n.io)
- Maintainers in Discord: Jan Oberhoser (Jan Obserhauser from n8n.io) and Ricardo Espinoza (Ricardoe105)
- [Ian's Guidelines on Getting Help](https://github.com/MLH-Fellowship/how-to-get-help/blob/master/README.md)