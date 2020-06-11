### Codebase questions
- The method `getNodeParameter()` takes as a second parameter `itemIndex`. The repo shows it being used inside of loops with `i` and outside of loops with `0`. How exactly do we use this second parameter?
    - **Jan's answer**: "That really depends what item you want to get. Nodes normally always process all the times so in the loop we go over one at a time, for that reason the `i`. That is important for parameters which could change with every item. Imagine for example the message of the Slack node which is dependent on the incoming data. Like if you get it from a Google Sheet. So every parameter which could have an expression set where it always uses `0` hardcoded is things like `resource` [added: `operation`, `authentication`, `mode`]. This one gets set to a fixed value on the node and does not change with each item."
- When do we use `prepareOutputData` vs `returnJsonArray` at the end of a node?
    - **Jan's answer**: "[This one](https://github.com/n8n-io/n8n/blob/a0aea3000e1144b1d10a273f8bf76f1603bfbd32/packages/nodes-base/nodes/Twilio/Twilio.node.ts) uses `prepareOutputData`. There you can see that the data which gets returned is a simple array and it does return `this.prepareOutputData(items);` which will return the data by default for the first output. So that is only possible if a node has a single output. And with `prepareOutputData` you can also return JSON and binary data. [Here](https://github.com/n8n-io/n8n/blob/a0aea3000e1144b1d10a273f8bf76f1603bfbd32/packages/nodes-base/nodes/Twilio/Twilio.node.ts) on the other hand with `returnJsonArray` it expects not the full item (so it will not have the JSON and binary part) it only has an array of objects of which each is supposed to be returned as a separate item. It will then build the structure n8n expects (`{json: {HERE IS THE DATA}}`) for you. This returns however also just the data for one output. For that reason you still have to wrap it in `[]` like this: `return [this.helpers.returnJsonArray(returnData)];`"

### Tooling questions
- Per the [CLI tool docs](https://github.com/n8n-io/n8n/tree/master/packages/node-dev), why do we install `n8n-node-dev` globally if it is already inside the n8n official repo?
    - Global modules add the command to your `PATH` to make it easy to access.
    - Typically we don't want to bundle developer tools in our package, as the end user doesn't need them.
    - `electron` does this as well
- May we just open an issue in the n8n official repo if we found a bug we'd like to work on ourselves?
    - Yes, always and forever
- It would be great if we could get a list of regular and trigger nodes that needs to be added by the maintainers?
    - Try to go for big-name services and anything popular on Zapier that n8n is lacking. See this [wiki link](https://github.com/MLH-Fellowship/n8n/wiki/Integrations-that-Exist-in-Zapier-but-not-n8n).

### Testing questions
- [Point 4](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#development-cycle) of the Contributing Guidelines mentions creating tests for the nodes that we make. Do you have any pointers for how to test a node? Currently the relevant `test` directory has a placeholder only: `packages/nodes-base/test/placeholder.test.ts`
    - No need for tests for now according to maintainers, more likely in the future. Jan's answer: "Another thing is to create a proper testing framework for nodes and n8n in gerneral."
- Any pointers for enforcing the code style in `.editorconfig`? The VSCode extension enforces some of them, but for example it does not convert double quotes into single quotes.
    - Run tslint in `packages/nodes-base/nodes`