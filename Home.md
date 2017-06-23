To test out deploying to **AWS** but also just putting together the skeleton of a basic website. 

Started out as just a static site with just HTML, CSS and JavaScript. Added Ruby so I can break out partials for some of the views, making the pages easier to read. Also moving personal data to CSV to remove *model/data* responsibility from the *view*. Also makes updating data easier if I'm only looking at a CSV as opposed to staring at a blistering amount of code.

Travis CI is setup but will need to be updated once Rails is added for back-end functionality. Good to know that TravisCI also runs tests on feature branches so I can test the build on those, too, and know that once I incorporate changes from feature branches into master, the builds should still be fine.

Will eventually add back-end functionality with Rails and utilize [**RDS**](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) to run **PostgreSQL**. Not sure if [**OpsWorks**](https://aws.amazon.com/blogs/developer/deploying-ruby-on-rails-applications-to-aws-opsworks/) can be used with PostgreSQL but will need to see.

[The Open Guide to Amazon Web Services](https://github.com/open-guides/og-aws#rds) is a good place to start as they make navigating through [**AWS documentation**](https://aws.amazon.com/documentation/) much easier, breaking steps down.