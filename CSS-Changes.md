Our docs site uses Sass/`.scss` files. You can find its syntax documented [here](http://sass-lang.com/guide).

If there are changes you want to make to the doc's site CSS, make them in `css/customstyles.scss` (or in the existing file containing the style, but that's more rare).

After making the changes, Sass must be run locally to convert the `.scss` file into the `.css` file that our website uses:

1.	`gem install sass`
2.	`sass --watch path/to/docs/css/`

Much like Jekyll, you can now make changes to `css/customstyles.scss` and Sass will automatically update `customstyles.css`, which you'll be able to view on your local Jekyll server.

Once you've situated your changes, include both `css/customstyles.scss` and `css/customstyles.css` in your commit/PR.