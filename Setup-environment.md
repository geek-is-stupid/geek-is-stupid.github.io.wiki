### 1. Install `octopress`:

```
git clone git://github.com/imathis/octopress.git octopress
cd octopress
sudo gem install bundler 
bundle install
```

### 2. Install `rake` to install theme:

```
rake install
```

Verify result:
> Copying classic theme into ./source and ./sass
>
> mkdir -p source
>
> cp -r .themes/classic/source/. source
>
> mkdir -p sass
>
> cp -r .themes/classic/sass/. sass
>
> mkdir -p source/_posts
>
> mkdir -p public

### 3. Setup repository to deploy to Github:

```
rake setup_github_pages
```

It will show you a statement to enter the link to your page, here I have git@github.com:geek-is-stupid/geek-is-stupid.github.io.git:

> Enter the read/write url for your repository
>
> (For example, 'git@github.com:your_username/your_username.github.io.git) or 'https://github.com/your_username/your_username.github.io')
>
> Repository url:

Enter your url...

### 4. Start writing your blog posts

```
rake new_post
```

> Enter a title for your post:

