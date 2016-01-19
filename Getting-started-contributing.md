# Preface
Start out by getting your own **GitHub**-account, then get in touch with an administrator to get access.

Our web application is built in [Ruby on Rails](http://rubyonrails.org).

Do you know a bit about Rails and got your development machine setup?

Then go read the [readme](https://github.com/fsek/web).

# Setup
## Windows
It as been proven painful to do Rails on Windows.

There are some things you can test, but would require some tweaking.

Recommending to use [Cloud9](https://c9.io), which is connected to GitHub and then everything is done in your browser.

## OS X or Linux
### Ruby
You need to install **Ruby**, this is the main programming language we are using.

Setting up your ruby environment can be a bit difficult. The important thing is to never use any ruby or rubygems (ruby libraries) which come from your distribution (i.e. aptitude, pacman etc.) It only leads to trouble and tears. Instead you should install rbenv which will help you manage your installed ruby versions and respective rubygems [Rbenv](https://github.com/rbenv/rbenv)

**OS X**: Recommended to install with [Homebrew](https://github.com/rbenv/rbenv#homebrew-on-mac-os-x).

At *2016-01-02* the version used is `2.2.3`.

When **Rbenv** is installed, make sure to install [rbenv_version](https://github.com/rbenv/ruby-build).

When it is setup you can
```bash
rbenv install -l # lists all available versions
rbenv install 2.2.3
```

**Ruby** will become your friend in time. 

To handle different gems you use [Bundler](https://github.com/bundler/bundler).
```bash
gem install bundler
```

## Database
In order to run the application locally we need a database. On the production server we use [`MySQL`](https://www.mysql.com) and it is a good practice to keep your development environment as similar to the production environment as possible.

This can be installed with a favored package manager (OS X: Homebrew).
The default user is username `root` and no password (It might be a good idea to create a different user).

If your using the standard user you can add this
 
[database.yml](https://gist.github.com/davidwessman/2d29a739d9e075826bd4) 

configuration file to your `app/config` folder inside a Rails application.

## Rails
With **Ruby** and **Rbenv** installed there is no need to install Rails globally, now it is time to move to a project.

Jump to **this** to learn some Rails!

# Learning Rails
### Rails
#### Codecademy
* [Learn Ruby on Rails](https://www.codecademy.com/learn/learn-rails)
* [Ruby on Rails: Authentication](https://www.codecademy.com/learn/rails-auth)

#### Codeschool
* [Rails for Zombies Redux](https://www.codeschool.com/courses/rails-for-zombies-redux)

### Ruby
#### Codeschool
* [Try Ruby!](http://tryruby.org/)

### Miscellaneous
#### Codecademy
* [Learn Git](https://www.codecademy.com/learn/learn-git)