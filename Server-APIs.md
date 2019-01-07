## YourLink APIs

User can do 1) **SAVE** link with tags, 2) **UPDATE** link, 3) **DELETE** link and 4) **GET** saved links.   
This APIs start with `/api/v1/your`.

1. **Save** link with tags   
   ```
   POST /api/v1/your/link/save
   {
      "url" : "https://github.com/bring-back/your-link",
      "tags" : [ "git", "bring-back", "your-link" ],
      "read" : false
   }
   ```
     * `url` : url need to save, request param is ignored by system?
     * `tags` : user can choose tags from [recommended tag list](aa).
     * `read` : if true, your-link app do not bring back this link after.

2. **Update** link   
   2.1. update tags    
      ```
      PUT /api/v1/your/link/tags/update
      {
         "url" : "https://github.com/bring-back/your-link",
         "tags" : [ "bring-back", "your-link" ]
      }
      ```   
   2.2. change status of read
      ```
      PUT /api/v1/your/link/read/update
      {
         "url" : "https://github.com/bring-back/your-link",
         "read" : true
      }
      ```
      * `url` : url need to update, request param is ignored by system?
      * `tags` : user can choose tags from [recommended tag list](aa).
      * `read` : if true, your-link app do not bring back this link after.   

3. **Delete** link   
   ```
   POST /api/v1/your/link/delete
   {
      "url" : "https://github.com/bring-back/your-link"
   }
   ```
   * `url` : url need to delete, request param is ignored by system?

4. **Get** saved links
   ```
   GET /api/v1/your/links?read=false,tag=your-link
   ```
   * `read` : false, if user wanna only unread links.
   * `tag` : target tag for getting links. if null, then get recent saved links.

5. **Get** saved tags
   ```
   GET /api/v1/your/tags?read=false
   ```
   * `read` : false, if user wanna only unread links. _phase2_

## Tags APIs
This APIs start with `/api/v1/tags`.
1. **Get** recommended tags of link
   ```
   POST /api/v1/tags
   {
      "url" : "https://github.com/bring-back/your-link"
   }
   ```
   * `url` : url need to recommend

