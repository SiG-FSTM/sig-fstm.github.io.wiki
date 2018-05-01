You have two ways to publish your post in sig-fstm website:
1. Send your quality article to any sig admins.
2. PR with your own post.

Both method will get your post moderated before we publish to the web (nothing worries here) and credits will be given.

## Article guidelines
* The article you publish here must be original with your own writing. Copy paste from other sites are not allowed.
* Article can be in English language or Bahasa Malaysia only.
* The article must be something related to IT only. 
* Advertisement article and recommendations are allowed but limited to IT fields only. You cannot write an article to advertise your 'Biskut Raya Homemade' product.

# 1. First method
Write your article and send to any sig admins. In your submission must have:
- your name
- article title
- your social links, github and(or) website

# 2. Send your article through pull request
To do so, you must first clone this repository and possibly run on your local machine. If you just getting started, please see installing page in wiki.

## 1. Add you as author in `_data/authors.yml`
Follow the format below:
```
YourUserName:
  name: Your-real-name
  github: your-github-link
  twitter: your-twitter-link
  website: your-website-link
```
If you don't have any of these, don't put it there.

## 2. Write your post in `_posts/YYYY-MM-DD-URL-Title.md`
Make sure your post in above naming format. The date is the date when it publish. Inside the file, please include YAML Front Matter header as below:
```
---
layout: post
title:  "Your Title Here"
author: YourUserName
date:   2018-04-13
categories: Categories separate by spaces
---
Your contents here!
```
Your contents can be written in Markdown format or HTML. If possible, please don't include any inline Javascript or CSS. Please visits https://jekyllrb.com/docs/posts/  to read about Jekyll documentation.