Questions for Jan/Ricardo:
- The method `getNodeParameter()` takes as a second parameter `itemIndex`. The repo shows it being used inside of loops with `i` and outside of loops with `0`. How exactly do we use this second parameter?
- When do we use `prepareOutputData()` vs `returnJsonArray()` at the end of a node?
- Any pointers for enforcing the code style in `.editorconfig`? The VSCode extension enforces some of them, but for example it does not convert double quotes into single quotes.
    - Maybe try [this extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
    - I should have clarified, that's the one we're using.
- [Point 4](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md#development-cycle) of the Contributing Guidelines mentions creating tests for the nodes that we make. Do you have any pointers for how to test a node? Currently the relevant `test` directory has a placeholder only: `packages/nodes-base/test/placeholder.test.ts`

Answered:
- Per the [CLI tool docs](https://github.com/n8n-io/n8n/tree/master/packages/node-dev), why do we install `n8n-node-dev` globally if it is already inside the n8n official repo?
    - Global modules add the command to your `PATH` to make it easy to access.
    - Typically we don't want to bundle developer tools in our package, as the end user doesn't need them.
    - `electron` does this as well
- May we just open an issue in the n8n official repo if we found a bug we'd like to work on ourselves?
    - Yes, always and forever
- It would be great if we could get a list of regular and trigger nodes that needs to be added by the maintainers?
    - Try to go for big-name services and anything popular on Zapier that n8n is lacking.