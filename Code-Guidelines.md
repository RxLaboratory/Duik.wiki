We try to follow as closely as possible following conventions, this make our code easily maintainable and readable. Some of our code still needs to be updated to follow these convention, but we do our best to respect them when adding new code.

## Language

We are using ExtendScript to develop DuAEF and Duik which is an [extension](https://en.wikipedia.org/wiki/ExtendScript) provided by Adobe of the language [JavaScript](https://fr.wikipedia.org/wiki/JavaScript).

## Naming Conventions

- **Function name** and **Namespace name**: 
    - Starting with an uppercase
    - Seperate words with an uppercase
    - Example: `function CreateController`, `DuAEF.DuAE.App = {}`
- **Variable name** and **Function arguments name**:
    - Starting with a lowercase
    - Sepreate words with an uppercase
    - Example: `var layerProperties;`, `function DoSomething(fisrtArg, secondArg)`
    - This applies also for object members: `this.isReadOnly`

## Coding Style

- **Includes**:
    - ... 
- **Comments**:
    - ...
## Formatting

- **Source Files**:
    - 
- **Indentation**:
    - Indentation is made with **Tab characters** and **not** spaces characters.
    - Curly braces on their own line:
       ```
       function Something()
       {
       ...
       }
       ```
       And not:
        ```
       function Something() {
       ...
       }
       ```
- But also:
    - Separate functions with one blank line
    - Terminate files with one blank line
    - Avoid trailing spaces as the end of each file