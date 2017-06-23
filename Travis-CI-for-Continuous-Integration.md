What I learned about Travis:

- **language** needs to be set otherwise, the build fails
- **language** should be set to `minimal`, otherwise defaulting to Ruby, as it tries to look for Ruby gems and returns an error.
- set **install** to `true` if there are no dependencies
- set **script** to `true` if there are no tests being run
- no need to include actual access keys, just refer to environment variables that you setup in Travis: `$AWS_ACCESS_KEY_ID`, `$AWS_SECRET_ACCESS_KEY`, this is very important if you have a public repo on GitHub, because including your access keys exposes it to the world.
- run this code in terminal to check on validity of file before pushing up: `travis lint .travis.yml`
- ask Travis CI support as they really do want to help you and greatly reduce your banging head against the wall routine

The following setup was for a static website with no tests and no dependencies.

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

Updated to the following in anticipation of writing tests and added Ruby. 

```yml
language: ruby

deploy:
  provider: s3
  access_key_id: $AWS_ACCESS_KEY_ID
  secret_access_key: $AWS_SECRET_ACCESS_KEY
  bucket: thuy.life
  acl: public_read
  on:
    repo: ThuyNT13/thuy_life

rvm:
  - 2.2.2 

# run something other than `rake`
script:
  - bundle exec rspec spec
```