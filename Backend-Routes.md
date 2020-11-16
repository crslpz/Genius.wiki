# Backend Routes

## HTML
 * <code>GET/ StaticPagesController#root</code>
## API
### <code>users</code> 
 * <code>GET/api/users</code>(this will return the state of the users and the information of tracks, annotations, upvotes and comments they have made)
 * <code>POST/api/users</code>(will lead to the signup page)
### <code>session</code>
 * <code>POST/api/session</code>(this will login the user)
 * <code>Delete/api</code>(this will sign out the user's session)
### <code>tracks</code>
 * <code>GET/api/tracks</code>(will return tracks that match the name or params passed in)
 * <code>POST/api/tracks</code>(used to create a new track posting)
 * <code>Patch/api/tracks/:primary_id</code>(will allow user to edit a track)
 * <code>GET/api/tracks/:primary_id</code>(will show a certain tracks show page)
 * <code>Delete/api/tracks/:primary_id</code>(will remove a track page)
### <code>annotations</code>
 * <code>GET/api/annotations/userId</code>(will return a specific user's annotations)
 * <code>POST/api/annotations</code>(used to create a new annotation)
 * <code>Patch/api/annotations/:primary_id</code>(will allow user to edit an annotation)
 * <code>Delete/api/annotations/:primary_id</code>(will remove a specific annotation)
### <code>comments</code>
 * <code>GET/api/comments/userId</code>(will return a specific user's comments)
 * <code>POST/api/comments</code>(used to create a new comment)
 * <code>Patch/api/comments/:primary_id</code>(will allow user to edit an comment)
 * <code>Delete/api/comments/:primary_id</code>(will remove a specific comment)
### <code>upvotes</code>
 * <code>POST/api/upvotes</code>(upvote)
 * <code>Delete/api/upvotes/:primary_id</code>(remove an upvote)