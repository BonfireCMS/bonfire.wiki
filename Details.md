## Admin

`/bonfire`

Serves ember application. The admin area will talk to the api

## content

`GET /`

- pulls settings and reads `frontPage` and `frontPageType`.
  - `frontPageType` = `post`? pulls `blog` page and recent posts. Recent posts can be changed in settings
  - `frontPageType` = `page` ? pulls post by id returned from `frontPage` (hasOne)

`GET /<route-name>`

- pulls post by `route-name`. If `isBlog` is true, pulls paginated list of posts using `permalink` settings, else it returns only the single post

## API

**Namespace**: `/api/v1`

#### Posts

 - Routes: 
   - collection: `/posts`
   - single: `/posts/:[permalink|slug|id|custom]`
 - Model: `Posts`
 - Query params?: `true` *TBD*

#### Settings

 - Route: `/settings`
 - Model `Settings`
 - Query params?: *TBD*

#### Users

- Routes:
  - collection: `/users`
  - single: `/users/:[slug|id]`
- Model: `Users`
- Query params?: `true` *TBD*

#### Comments

 - Routes:
   - collection: `/posts/:[permalink|slug|id|custom]/comments`
   - single: `/posts/:[permalink|slug|id|custom]/comments/:id`
 - Model: `Comments`
 - Query params?: `true` *TBD*

## Tables

 - `Users`
 - `Posts`
 - `Settings`
 - `PostMeta`
 - `Comments`