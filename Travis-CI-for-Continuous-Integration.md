Coordinating this setup with **AWS**, **TravisCI** and **GitHub** allows me to automate deployment with just a simple `git push` to master. 

What I learned about Travis:

- **language** should be set to `minimal`, if it's only HTML, JavaScript and CSS. Otherwise, defaults to Ruby and tries to look for Ruby gems, which results in an error.
- set **install** to `true` if there are no dependencies
- set **script** to `true` if there are no tests being run
- Refer to environment variables that you setup in your Repository Settings in Travis: `$AWS_ACCESS_KEY_ID`, `$AWS_SECRET_ACCESS_KEY`, to avoid exposing your keys when pushing code up to a *public* Git repo.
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

## References
[S3 deployment with Travis](https://renzo.lucioni.xyz/s3-deployment-with-travis/)
[TravisCI - Environment Variables](https://docs.travis-ci.com/user/environment-variables/)