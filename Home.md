# Welcome to the NetworkX wiki!
[Design Specification - API Sandbox](Design-Specification)

# Developer Notes
 - Configuring your fork with [Travis-CI](travis-ci) (!needs-help!)
 - [The top of the module](#user-content-top-of-the-module): Formatting copyright, authors list, etc.
 - [Formatting docstrings](#user-content-docstring-formatting) to look nice in code and in sphinx.
 - How we tend to [handle None](#user-content-handling-none)
 - Explicitly [not supporting](http://github.com/networkx/networkx/wiki#user-content-decorators-for-not-implemented) directed or multigraph in a function
 - [squashing commits](#user-content-squashing-commits) (or not)

---

### Decorators for Not Implemented
 - Explicitly not supporting directed or multigraph in a function:

    Use the decorator `not_implemented_for` in networkx/utils/decorators.py
    to designate that a function doesn't accept 'directed', 'undirected',
    'multigraph' or 'graph'. The function should have its first argument be
    the graph object to be checked.

        @nx.not_implemented_for('directed', 'multigraph')
        def function_not_for_MultiDiGraph(G, others):
            # function not for graphs that are directed *and* multigraph
            pass

        @nx.not_implemented_for('directed')
        @nx.not_implemented_for('multigraph')
        def function_only_for_Graph(G, others):
            # function not for directed graphs *or* for multigraphs
            pass

---

### Squashing Commits
 - How much and when should we squash commits?

    Often as a PR evolves extra commits appear to correct typos, avoid conflicts with upstream/master, etc.
    Some projects like to have every PR be one commit. Others prefer to keep all the history and most are
    somewhere in between. We are in the "between" group. It is nice to have content oriented commits separated
    from e.g. PEP8 changes so that people can easily find the important change within the whitespace changes.
    Many times there is a logical progression of the commits as the ideas or focus of the PR changed. Those 
    are good reasons to have more than one commit in your PR.  But when it looks like your PR is about ready
    you should think about whether it would help clean up the commit history to "squash" the commits that
    don't help by being separated out.  Squashing is essentially changing history for your branch. If there
    are other people out there who would use that history, then don't do it this way.

    How do you squash commits? Basically you use ```git rebase -i``` (you can also specify which branch to 
    rebase relative to). An editor opens with a list of all your commits. You choose which to squash by 
    switching the first word from "pick" to "squash". When you're done, the editor reopens and you can 
    combine/edit the commit messages from the commits that were changed. When you're done with the messages,
    your history has been rewritten! The old commits still exist, but are not associated with the current branch.
    New commits have taken their place. Since this rewrites the history of your branch, you have to use 
    ```git push --force``` to update the branch on github that your PR is from.

    Here's a post describing the [squash process](http://stackoverflow.com/questions/14534397/squash-all-my-commits-into-one-for-github-pull-request).
    As always it's possible to create a small test repo to play it with before actually doing it, but its also OK 
    to play with it in your local repo until you understand it. So long as you don't ```push``` you can mess up 
    your local repo all you want (and then re-clone to start fresh).