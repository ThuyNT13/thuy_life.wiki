It's important to pay attention to where your private/secret data is going and to at least place it into `.gitignore` or use **Environment Configuration Variables**. Many projects have been exposed as developers blithely commit code with API keys and then push their public repo up to GitHub. Victims include some veteran developers have had potentially expensive run-ins with that issue [here](http://vertis.io/2013/12/16/unauthorised-litecoin-mining.html) and [here](https://www.theregister.co.uk/2015/01/06/dev_blunder_shows_github_crawling_with_keyslurping_bots/) as well as [major corporations](https://qz.com/674520/companies-are-sharing-their-secret-access-codes-on-github-and-they-may-not-even-know-it/).

If you're using AWS, an extra measure of safety is to follow their [best practices](http://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), reducing access and exposure.

If you're interested in how that's done, here's a GitHub repo that [sniffs out secret keys](https://github.com/dxa4481/truffleHog). 

Introducing [**dotenv**](https://github.com/bkeepers/dotenv)! 

[Managing Environment Configuration Variables in Rails](https://launchschool.com/blog/managing-environment-configuration-variables-in-rails/). Good breakdown of the options.

[Removing sensitive data from a repository](https://help.github.com/articles/removing-sensitive-data-from-a-repository/)

[Hiding your credentials from GitHub](https://gist.github.com/raghubetina/0ab2baa497e1a97cdc3cde947c426251) using **Figaro**.