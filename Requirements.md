# BonfireCMS

## Page types

Page types are hierarchial and start from the most specific to the most generic. For example, if you visit `somesite.com/` bonfire will first look for `home` then `page` or `posts` depending on your settings

Types:

 - home (landing page and default blog page)
 - posts (all posts, used when home is set to static)
 - post (single post)
 - post-{type} (single post of type `type` eg `post-video`)
 - page (static page)
 - page-{type} (static page of type `type` eg `page-about`)
 
 more TBD
 
 
## Posts

Posts contain the content for both blog posts and static pages

Attributes

 - id
 - title
 - name
 - slug
 - content
 - revisions
 - status
 - type
 - menuOrder
 - createdAt
 - updatedAt
 - author
 
Posts of type `page` will contain the content for a single page as distinguished by its `name` which will be a param-cased version of `title`.

Posts of type `post` will contain blog posts and will be available on the configured `posts` page. **Default** `/`

## Options

A lot will need to be configurable to make this is as flexible as possible.

 - permalink format
 - blog page (defaults to `/`)
 - front page (is it static?)
 
more TBD
 
## Getting started

Getting started should be very simple. Set up database then set up site type (blog vs website)

If site type is blog then set up the basic routing for a blog and create the user's first post

If site type is website, ask for pages, ask if user wants to include a blog, set up routing and create first blog post

## Editor

Markdown or WYSIWYG

## Plugins

> TBD

## Theme development

> TBD

## Asset lookup

> TBD

## Template helpers

> TBD