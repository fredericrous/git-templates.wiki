# The workflow

You are working on a badass feature. Now's the time to share your work.
You hit `git commit`, a nice template `message` appears to help you write a meaningful log description.
Or maybe you are lazy and just write `git commit -m"Add to Cart"`.

## Pre-commit

Git triggers the `pre-commit` hook before the commit actually occurs. The hook calls in parallel all the scripts prefixed with `pre-commit-`. These scripts check the staged files for code that shouldn't be commited as is and more, see section [Hooks implemented](#hooks-implemented).

<img src="https://user-images.githubusercontent.com/702227/125003011-1f2c4d00-e04e-11eb-83d0-219c903fb475.png" width="800">

If one check fail, the commit is aborted.

<img src="https://user-images.githubusercontent.com/702227/125003095-5d297100-e04e-11eb-85cf-967dfc9c34da.png" width="800">

Once the tests have passed, the next hook is triggered, `commit-msg`.

## Commit-msg

This hook lints your message, to help to keep some conventions in place, and it happens an emoji to your commit.

<img src="https://user-images.githubusercontent.com/702227/125004472-7d0e6400-e051-11eb-87b3-a48391c937ee.png" width="800">

Here are the conventions the hooks from this repository takes inspiration from:

- <https://git-scm.com/docs/git-commit>
- <https://www.conventionalcommits.org/en/v1.0.0/>
- <https://gitmoji.dev/>

Once the message complies with the checks, the commit is finally created.

## Pre-push

When you run the command `git push`, the hook `pre-push` gets triggered. All the scripts prefixed with `pre-push` get executed in sequence. See section [Hooks implemented](#hooks-implemented).

<img src="https://user-images.githubusercontent.com/702227/125002910-ea1ffa80-e04d-11eb-8d71-dcb8339d45a1.png" width="800">

Some of the hooks give you recommendation to help you resolve the branch state you are in

<img src="https://user-images.githubusercontent.com/702227/125002967-0328ab80-e04e-11eb-9fca-5944a2f42eb5.png" width="800">