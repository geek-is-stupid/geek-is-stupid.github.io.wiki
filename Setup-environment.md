### 1. Install `octopress`:

If repository is already existed follow up this: https://github.com/geek-is-stupid/geek-is-stupid.github.io/wiki/Contribute:

```
git clone git@github.com:geek-is-stupid/geek-is-stupid.github.io.git
cd geek-is-stupid.github.io
git checkout source
mkdir _deploy
cd _deploy
git init
git remote add origin git@github.com:geek-is-stupid/geek-is-stupid.github.io.git
git pull origin master
cd ..
```

Otherwise you need to clone from octopress

```
git clone git://github.com/imathis/octopress.git
```

Setup:
```
cd octopress
sudo gem install bundler 
bundle install
```

### 2. Install `rake` to install theme:

If your repository is already existed then skip this step:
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

It will show you a statement to enter the link to your page, here I have `git@github.com:geek-is-stupid/geek-is-stupid.github.io.git`:

> Enter the read/write url for your repository
>
> (For example, 'git@github.com:your_username/your_username.github.io.git) or 'https://github.com/your_username/your_username.github.io')
>
> Repository url:

Enter your url...

If your repository is already existed, let's make a pull:

```
git pull --rebase
```

### 4. Create new blog post

```
rake new_post
```

> Enter a title for your post:

### 5. Write down your contents
Go to `source > _posts` there is a file already created follow with you title which you entered. 
Use markdown app here: https://macdown.uranusjr.com/ to open the file and edit your posts.

### 6. Deploy to Github

```
rake generate
```

Preview:

```
rake preview
```

Go here http://localhost:4000/ to see your result :D
To exit the preview just press: `control` + `c`

Deploy:

```
rake deploy 
```

Push:

```
git push octopress master
```
