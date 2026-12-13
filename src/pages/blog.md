---
_schema: default
title: Blog
description: Index page of blog posts
date:
type: website
# Pages 2+ get "– page N" in their title and description (head-website.liquid)
page_number_in_title: true
layout: blog.liquid
keyword: blog
tags: pages
pagination:
  data: collections.post
  alias: posts
  reverse: true
  permalink: "split/page-{{ pagination.pageNumber | plus: 1 }}/index.html"
eleventyNavigation:
  key: '{{ title | slugify }}'
  title: Blog
  order: 2
---
# Blog