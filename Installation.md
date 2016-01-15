### NPM

From the command line:

```bash
npm install chameleon-sass
```

In your main Sass stylesheet:

```scss
@import "chameleon-sass";
```

This assumes you are using a tool like [this](https://github.com/Lostmyname/lmn-gulp-tasks/blob/master/lib/sass-npm-importer.js) to resolve the paths to npm packages. If you're not then you can always use the full path:

```scss
@import "../path/to/node_modules/chameleon-sass/assets/stylesheets/chameleon";
```



### Compass

From the command line:

```bash
gem install chameleon-sass
```

Add to the top of your Compass config file (usually config.rb):

```ruby
require 'chameleon-sass'
```

Add to your main Sass stylesheet:

```scss
@import "chameleon";
```

### Rails asset pipeline
Add to your Gemfile:

```ruby
gem 'chameleon-sass'
```

Add to your main Sass stylesheet:

```scss
@import "chameleon";
```


### Bower

From the command line:

```bash
bower install chameleon-sass
```

If you are using Compass you can add the import path to your Compass config file (usually config.rb):

```ruby
add_import_path "bower_components/chameleon-sass/assets/stylesheets/"
```

Otherwise, you will need to manually add the above path to your @import.

Add to your main Sass stylesheet:

```scss
@import "chameleon";
```