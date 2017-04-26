What I learned today about Travis:

- **language** needs to be set otherwise, the build fails
- **language** defaults to `Ruby`, otherwise, you can set it to `minimal` if it's a basic static site
- set **install** to `true` if there are no dependencies
- set **script** to `true` if there are no tests being run
- no need to include actual access keys. just refer to environment variables setup in Travis: `$AWS_ACCESS_KEY_ID`, `$AWS_SECRET_ACCESS_KEY`
- run this code in terminal to check on validity of file before pushing up: `travis lint .travis.yml`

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

install: true

script: true
```