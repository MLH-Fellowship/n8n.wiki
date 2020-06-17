### Git
- Open a PR to our fork master. We do internal review, then ask Ricardo to review, then once approved we squash all commits into a single one and open a PR to the official repo.

### Nodes
- Use `localhost:8080` for development/testing.
- Follow the `resource` and `operation` structure for REST APIs.
- In the description, uppercase only the initial of the first word. Example: `Pause Your Music` → `Pause your music`
- If the operation returns more than one item, the UI should have two extra fields: `Limit` and `returnAll`.

<p align='center'>
<img src='https://i.ibb.co/9qw5cbw/84712350-52c5a200-af36-11ea-9784-9a85a07be6f8.png' width='40%' />
</p>

- If the operation returns more than one item, you should ensure that the items are returned in an array:

```js
if (Array.isArray(responseData)) {
    returnData.push.apply(returnData, responseData as IDataObject[]);
} else {
    returnData.push(responseData as IDataObject);
}
```

- If the operation returns a large amount of data, especially if deeply nested, add a switch called 'Include [large data items]' that is set to false by default. If set to false, the items are deleted before returning the data.
- Try to make node logos big, i.e. reduce whitespace.
- Remember to fill in each `description` in each of the node's properties.

### Docs

- For the link to the workflow, ensure that 'workflow' is the only linked text.
- Keep GIFs at the end.