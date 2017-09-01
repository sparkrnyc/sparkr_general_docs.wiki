The [first Google Search result](http://veithen.github.io/2015/03/26/jekyll-bootstrap.html) for "how to add bootstrap to jekyll" turned out to extremely helpful. Here is a simplified/more condensed version of the tutorial. Add Bootstrap to your Jekyll project in 3 easy steps!

# Step 1 
If your Jekyll project folder currently does not have a folder named _sass and you have not configured a different directory in _config.yml, create a new folder in the project folder and name it _sass. 

To learn more about Jekyll's built-in support for Sass, visit [this page](https://jekyllrb.com/docs/assets/).

# Step 2
Clone the [official Sass port of Bootstrap](https://github.com/twbs/bootstrap-sass). After you have cloned the repository, copy the file assets/stylesheets/_bootstrap.scss and folder assets/stylesheets/bootstrap into the _sass folder in your Jekyll project. 

By default, Jekyll uses a gem-based theme called Minima. Some of the site's directories are stored in the theme's gem, hidden from view. We can override the theme defaults by creating the corresponding files and directories in our project folder. 

To learn more about Minima, its directory structure and theme overriding, visit [this page.](https://jekyllrb.com/docs/themes/#overriding-theme-defaults)

# Step 3
To override Minima's default styling, create a new folder named assets, and within it create a file named main.scss. It's contents will be:
<pre>
 ---
 ---
 @import "bootstrap";
 @import "minima";
</pre>

This will allow to use the styling from both Bootstrap and Minima. The addition of Bootstrap transforms the default Minima styling in some undesirable ways, so a little custom styling can be used to offset that. And we're done!
 
