Questions for Jan/Ricardo:
- Per the [CLI tool docs](https://github.com/n8n-io/n8n/tree/master/packages/node-dev), why do we install `n8n-node-dev` globally if it is already inside the n8n official repo?
- May we just open an issue in the n8n official repo if we found a bug we'd like to work on ourselves?
- The method `getNodeParameter()` takes as a second parameter `itemIndex`. The repo shows it being used inside of loops with `i` and outside of loops with `0`. How exactly do we use this second parameter?
- When do we use `prepareOutputData()` vs `returnJsonArray()` at the end of a node?
- Any pointers for enforcing the code style in `.editorconfig`? The VSCode extension enforces some of them, but for example it does not convert double quotes into single quotes.
    - Maybe try [this extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
    - I should have clarified, that's the one we're using.
- It would be great if we could get a list of regular and trigger nodes that needs to be added by the maintainers?