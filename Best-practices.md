## Nodes

### Node description

A Node is a class that implements the interface `INodeType`. Most often, the class has field called `description` and a method called `execute()` (for an execution node) or `trigger()` (for a trigger node). The class field is of type `INodeTypeDescription`, basically an object containing the following properties:

| Property      | Notes                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| `displayName` | User-facing name of the service, capitalized as in original.                                                                    |
| `name`        | Internal reference of the node, in camelCase.                                                                           |
| `group`       | `['transform']` (execute node) or `['trigger']` (trigger node)                                                      |
| `defaults`    | Object with `name` (same as `displayName`) and `color` (hexadecimal color code for border) |
| `icon`        | `'file:myNodeFile.png'` (file in same dir as node)                                                                  |
| `inputs`      | `['main']` → always                                                                                                 |
| `outputs`     | `['main']` → always                                                                                                 |
| `version`     | `1` → always                                                                                                        |
| `subtitle`    | `'={{$parameter["operation"] + ": " + $parameter["resource"]}}'` (REST API)                                         |
| `properties`  | See below.                                                                                                          |

<img src="https://cdn.discordapp.com/attachments/719550806780674050/720725728857161774/unknown.png" width=40%>
<img src="https://cdn.discordapp.com/attachments/719550806780674050/720726383294152774/preview.png" width=40%>

### Node properties

Node properties can be used for resources, operations and fields of those resources based on the operation.

| Property         | Notes                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------------- |
| `displayName`    | User-facing name of the property, with each initial in uppercase.                         |
| `name`           | Internal reference of the property, in camelCase.                                         |
| `type`           | `string`, `number`, `boolean`, `collection`, `fixedCollection`, `options`, `multiOptions` |
| `options`        | Array of options (*) for type `collection`, `fixedCollection`, `options`, `multiOptions`     |
| `default`        | Default value of the property.                                                            |
| `placeholder`    | Text to display before a value is entered in a field.                                     |
| `displayOptions` | Object containing logic for when to show the property. See below.                         |

(*) In each option, `description` is a normal sentence, with only the first letter in uppercase. Remember to fill in each `description` in each of the node's properties.

#### `type`
<img src="https://cdn.discordapp.com/attachments/719550806780674050/720726467570565211/preview.png" width=75%>

#### `displayOptions`

```
displayOptions: {
    show: {
        resource: [ 'article' ],
        operation: [ 'getArticle' ],
    },
},
```

### Node logic

- If the node consumes data from a REST API, structure the node using resources and operations. The operations should be named `Get`, `Get All`, `Create`, `Delete`, `Query`. Not `Get [resource name]` but simply `Get`.

- If the operation returns more than one item, the UI should have two extra fields: `Return All` and `Limit`.

<p align='center'>
<img src='https://i.ibb.co/9qw5cbw/84712350-52c5a200-af36-11ea-9784-9a85a07be6f8.png' width='40%' />
</p>

- If the operation returns more than one item, make sure the items are returned in an array:

```js
if (Array.isArray(responseData)) {
    returnData.push.apply(returnData, responseData as IDataObject[]);
} else {
    returnData.push(responseData as IDataObject);
}
```

- If a field is not necessary for making an API call, add the field under `additionalFields`.

- If the operation returns a large amount of data, add in `additionalFields` a switch called 'Include <large data items>' set to false by default. If set to false, the large data items are deleted before returning the data.

### Node Formatting & Linting

- Format your code based on `.editorconfig`. In VSCode you can use the [EditorConfig extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig), which enforces _some_ (not all) of the rules. For example, it enforces indent style and final newline insertion, but it does _not_ enforce conversion of double quotes into single quotes.
- Lint your code by running `npm run tslint` in `packages/nodes-base/`.
- Try to make node logos big, i.e. reduce whitespace.

## Committing

Always squash all your commits into a single one with the command. `git rebase -i HEAD~n`. The variable `n` is the number of commits in the feature branch, i.e. from your own newest commit to your own oldest commit. This command will open your git-associated editor, which will show you those commits is oldest-to-newest order.

```
pick f392171 My first commit
pick ba9dd9a Add some changes
pick df71a27 Add even more changes
```

Change it to this:

```
pick f392171 My first commit
squash ba9dd9a Add some changes
squash df71a27 Add even more changes
```

This will create a single commit (containing _all_ your changes) with the message ABC.

Finally, push your single commit to our fork: `git push origin my-new-integration --force`. If you already opened a pull request in the N8N repo, the commit will be reflected there as well.

If you are creating a new node, the commit message should be: `:sparkles: [service name] node`, as in `:sparkles: Hacker News node`. The N8N emoji list for commit messages is [here](https://gist.github.com/parmentf/035de27d6ed1dce0b36a).

## Docs

- For the link to the workflow, ensure that `workflow` is the only linked text.
- Keep GIFs at the end.