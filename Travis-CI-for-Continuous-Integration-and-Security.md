Coordinating this setup with **AWS**, **TravisCI** and **GitHub** allows me to automate deployment with just a simple `git push` to master. 

What I learned about Travis:

- **language** should be set to `minimal`, if it's only HTML, JavaScript and CSS. Otherwise, defaults to Ruby and tries to look for Ruby gems, which results in an error.
- set **install** to `true` if there are no dependencies
- set **script** to `true` if there are no tests being run
- Refer to environment variables that you setup in your Repository Settings in Travis: `$AWS_ACCESS_KEY_ID`, `$AWS_SECRET_ACCESS_KEY`.
- run this code in terminal to check on validity of file before pushing up: `travis lint .travis.yml`
- ask Travis CI support as they really do want to help you and greatly reduce your banging head against the wall routine

The following setup was for a static website with no tests and no dependencies, for now. 

```yml
language: minimal

deploy:
  provider: s3
  access_key_id: $AWS_ACCESS_KEY_ID
  secret_access_key: $AWS_SECRET_ACCESS_KEY
  bucket: thuy.life
  acl: public_read
  on:
    repo: ThuyNT13/thuy_life

install: true

script: true
```

I've tried to be very careful about pushing up API keys to GitHub and it's still a learning process in trying to find the best solution for hiding secret keys and still have your code work. So in the attempt to protect my keys, I used **Environment Variables** to store and access the keys. In this case, it's stored securely (I hope) in my Repository Settings in Travis CI so that I can avoid this [here](http://vertis.io/2013/12/16/unauthorised-litecoin-mining.html) and [this](https://www.theregister.co.uk/2015/01/06/dev_blunder_shows_github_crawling_with_keyslurping_bots/). Apparently, there are some [major corporations that still don't know better](https://qz.com/674520/companies-are-sharing-their-secret-access-codes-on-github-and-they-may-not-even-know-it/).

If you're interested in how crawling bots work, here's a GitHub repo that can be used to [sniff out secret keys](https://github.com/dxa4481/truffleHog). 

---

**Update**: there is a security vulnerability with Environment Variables being kept in **Travis CI Repository Settings**: [Travis CI doesn't keep your environment variable secure](https://andrewwegner.com/travisci-insecure-environment-variables.html) with GitHub Issue [here](https://github.com/travis-ci/travis-ci/issues/9430). Doesn't appear to affect me as I won't be transferring over my account to anybody, but still good to know the vulnerability and will keep an eye out to see if there are any updates on further exploits.

## References
- [S3 deployment with Travis](https://renzo.lucioni.xyz/s3-deployment-with-travis/)
- [AWS User Guide - Best practices](http://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Travis CI - Best Practices in Securing Your Data](https://docs.travis-ci.com/user/best-practices-security/)
- [Travis CI - Environment Variables](https://docs.travis-ci.com/user/environment-variables/)
- [Removing sensitive data from a repository](https://help.github.com/articles/removing-sensitive-data-from-a-repository/) for fixing accidental git commits, after the fact. 