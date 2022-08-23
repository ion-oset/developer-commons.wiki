The default GitHub labels can work fine for small projects, but they aren't quite enough for complex workflow, because they lack context to model it.

### Best Practice

- Labels should be grouped for context. Since GitHub doesn't allow explicit relationships but sorts labels by name, the best practice is to use a prefix. So a label would look like:

    ```group: label```

    Not all labels are naturally grouped but ones like status and priority make a lot of sense.

    Colors are helpful but harder to manage.

- Labels can help track workflow or status across document type: issues, PRs, discussions -- and possibly others in the future. (They don't work on Wiki pages.)

- It's useful to curate label sets that can be adopted by multiple repositories in the same larger project.
    - Labels are tedious to add to GitHub manually, but they can be added using the GitHub API. A number of libraries and tools exist to make this process simpler.

### Examples of Label Groups

- _Status labels_ describe the status of a task or discussion. For the most part they are mutually exclusive. A working set of statuses form a workflow diagram.
- _Type labels_ document type. They include things like:
    - Kind of work: `bug`, `feature`, `maintenance`, `chore`
    - Kind of documentation: `reference`, `api`, `proposal`, `brainstorm`
- _Action labels_ are kinds of actions needed.
- _Priority labels_ are the level of attention that needs to be paid.
- _Effort labels_ are an estimate of the effort a task will take.

### Examples of Label Sets

**TODO**: Import label sets.

- [GitHub labels that are logical, colorful and sensible](https://seantrane.com/posts/logical-colorful-github-labels-18230)

    - Collection of label sets with useful groups that aren't all the obvious ones.

- [Sane GitHub labels](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63)

    - Defines three kinds of labels: `status`, `type`, and `priority`
    - Really detailed status labels.

- [How we organize GitHub issues: A simple style guide for tagging](https://robinpowered.com/blog/best-practice-system-for-organizing-and-tagging-github-issues)

### Tools & Libraries for Label Management

- [GitHub CLI](https://cli.github.com/manual) can add labels to documents.

Libraries:

- [`git-label-sync`](https://github.com/financial-times/github-label-sync)
    - Actively developed.
- [`git-label`](https://github.com/jasonbellamy/git-label).
    - Not actively developed.
    - Has associated CLI and label sets.
- [`github-label-presets`](https://github.com/seantrane/github-label-presets)
    - Label sets.
