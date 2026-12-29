# Writing Clear Project Documentation

## Documentation writing rules

These rules apply to every document you write or edit: READMEs, design docs, code comments, KDoc/Doxygen, changelogs, commit messages and PR descriptions.

**Reader:** a developer who is new to this project and may not be a native English speaker. Every sentence must have only one possible meaning.

### Words
- Use common, simple words: "use" not "utilize", "start" not "initiate".
- Use one name for one thing. Do not switch between synonyms (for example "device", "adapter", "dongle").
- Keep exact technical terms and code identifiers. Define each uncommon term or acronym at first use.
- Replace vague words with the specific fact:
  - "fast", "slow", "large", "small" → give the number and unit
  - "some", "several", "many" → give the count or list the items
  - "soon", "later", "recently" → give the version, date or triggering event
  - "handle", "process", "manage", "support" → say what the code does
  - "properly", "correctly", "as needed" → state the expected result or condition
  - "etc.", "and so on" → give the full list, or say where to find it
- Do not use idioms, metaphors or marketing words such as "robust", "seamless" or "powerful".

### Sentences
- Put one idea in each sentence. Aim for 20 words or fewer.
- Use active voice and name who does the action: "The service closes the socket", not "The socket is closed".
- If "it", "this" or "that" could refer to more than one thing, repeat the noun.
- Use "must" for requirements, "may" for optional behavior and "can" for ability. Avoid "should".
- State conditions first: "If the connection fails, the app retries 3 times."

### Accuracy
- Do not guess numbers or behavior to make a sentence specific. Check the code. If you cannot confirm a fact, write "Not confirmed:" followed by the open question.

### Before you finish
Reread the document. Rewrite any sentence that a reader could understand in two ways.

### Example
Bad: "The manager handles errors properly and retries if needed."
Good (illustration only): "If a read request times out, `ConnectionManager` retries 3 times. After the third failure, it returns `Result.failure`."
