# How to rebase a PR?

This [link](https://akrabat.com/the-beginners-guide-to-rebasing-your-pr/) is nice and concise. Instead of using `--force`, it's generally better to use `--force-with-lease`. That prevents overwriting other people's work on the same branch.

Usually, after a rebase, git asks you to execute `git pull` in your feature branch. [This](https://stackoverflow.com/questions/42861353/git-pull-after-git-rebase) is why you should not do it!

To see what you are doing, you can go to the [network](https://github.com/emasquil/ppo/network) of this repository.