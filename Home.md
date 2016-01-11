#Cloud and Big Data Labs Official Wiki

### Introduction:

The Cloud and Big Data Labs website contains documentation and tutorials for individuals seeking to learn about various cloud technologies through documentation and tutorials.

### Configuration:

Please view our wiki for an in depth analysis of configuration and guides to manage the website.



### Setup:

####Requirements:
<ol>
  <li> A unix based computer. (Linux or OSX) </li>
  <li>Jekyll installed.  <a href="https://jekyllrb.com/docs/home/"> Jekyll Documentation...</a> </li>
  <li> Git utility </li>
  <li> CBDL website repo pulled locally</li>
</ol>

#### Starting Jekyll

Starting Jekyll is very simple and straightforward. Refer to the jekyll website for extended options.

```
jekyll serve
```

#### Editing

While jekyll is running, go to 127.0.0.1:4000 to view the current website. Afterwards make changes to the source code and refresh your browser so that your changes can be viewed.

##### Environment: 

The CBDL website is currently utilizing bootstrap as it's main source of CSS. As such you should be familiar with collumns and various bootstrap classes. <a href="http://getbootstrap.com/getting-started/">(Bootstrap Documentation...)</a>

The bootstrap code is located within _sass/_bootstrap.scss and _sass/_bootstrap-extended.scss

All other CSS additions are to be added within _sass/_custom.scss

A few useful locations:
<ol>
  <li> _data/topics.yml (Topics detailed on homepage)</li>
  <li> _includes/footer.html (Footer Content)</li>
  <li> _includes/head.html (Head of the file, includes CSS references, etc)</li>
  <li> _layouts/ (The structure for each page)</li>
  <li> _site/ (Generated Website, do not configure documents here)</li>
</ol>