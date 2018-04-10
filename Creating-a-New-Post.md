In order to have your post imported from GitHub into Wordpress, add this YAML Frontmatter to the top of your `.md` document:

```
---
post_title: 'Post Title'
author: Darren Sim
layout: post_type_probably_post
published: true_or_false
post_date: 2017-12-08 21:34:54
---
Post goes here.
```

Please fill it out with the data related to the post you’re writing. Save the post and commit it directly to the repository. After the post is added to WordPress, an additional commit will be added to the repository, updating the new post with the new information from the database.