## Client

TBD

## Server

```make server_config``` assembles gae_bundle.

During this process required dependencies are downloaded automatically.
- uses npm to install Gulp and Closure
- uses Bower to download other frontend dependencies

[Gulp](http://gulpjs.com/) is used to build HTML and JavaScript, by performing the following:

1. Building directory structure for vulcatinization.
2. Combining all webcomponents into tmp/app.html

## In case of failure
1. ```git clean -f -d```.
2. start from step 1

