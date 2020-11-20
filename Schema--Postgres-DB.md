## Users 

<table role ="table">
  <thead>
    <tr>
      <th align = "left" >Column Name</th>
      <th align = "center" >Type</th>
      <th align = "right"> Attributes</th>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td align= "left"><code>id</code></td>
       <td align= "center">integer</td>
       <td align= "right">primary key, not null</td>
     </tr>
     <tr>
       <td align= "left"><code>username</code></td>
       <td align= "center">string</td>
       <td align= "right">not null, unique, index</td>
     </tr>
     <tr>
       <td align= "left"><code>email</code></td>
       <td align= "center">string</td>
       <td align= "right">not null, unique, index</td>
     </tr>
     <tr>
       <td align= "left"><code>password_digest</code></td>
       <td align= "center">string</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>session_token</code></td>
       <td align= "center">string</td>
       <td align= "right">not null, unique, index</td>
     </tr>
     <tr>
       <td align= "left"><code>created_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>updated_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
  </tbody>
</table>

* username, unique: true, indexed
* email, unique: true, indexed
* session_token, unique: true, indexed


## Tracks

<table role ="table">
  <thead>
    <tr>
      <th align = "left" >Column Name</th>
      <th align = "center" >Type</th>
      <th align = "right"> Attributes</th>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td align= "left"><code>id</code></td>
       <td align= "center">integer</td>
       <td align= "right">primary key, not null</td>
     </tr>
     <tr>
       <td align= "left"><code>author_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>lyrics</code></td>
       <td align= "center">string</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>song_name</code></td>
       <td align= "center">string</td>
       <td align= "right">not null</td>
     </tr>
       <td align= "left"><code>created_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>updated_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
  </tbody>
</table>

* author_id belongs user

## Annotations

<table role ="table">
  <thead>
    <tr>
      <th align = "left" >Column Name</th>
      <th align = "center" >Type</th>
      <th align = "right"> Attributes</th>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td align= "left"><code>id</code></td>
       <td align= "center">integer</td>
       <td align= "right">primary key, not null</td>
     </tr>
     <tr>
       <td align= "left"><code>track_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
      <tr>
       <td align= "left"><code>lyric_selection</code></td>
       <td align= "center">string</td>
       <td align= "right">index</td>
     </tr>
     <tr>
       <td align= "left"><code>lyric_breakdown</code></td>
       <td align= "center">string</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>user_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>created_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>updated_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
  </tbody>
</table>

* user_id will link to the Users table as any logged in user can annotate a page
* track_id will link to the Tracks table to locate the song 

## Comments

<table role ="table">
  <thead>
    <tr>
      <th align = "left" >Column Name</th>
      <th align = "center" >Type</th>
      <th align = "right"> Attributes</th>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td align= "left"><code>id</code></td>
       <td align= "center">integer</td>
       <td align= "right">primary key, not null</td>
     </tr>
     <tr>
       <td align= "left"><code>track_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>body</code></td>
       <td align= "center">string</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>user_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>created_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>updated_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
  </tbody>
</table>

## Upvotes

<table role ="table">
  <thead>
    <tr>
      <th align = "left" >Column Name</th>
      <th align = "center" >Type</th>
      <th align = "right"> Attributes</th>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td align= "left"><code>id</code></td>
       <td align= "center">integer</td>
       <td align= "right">primary key, not null</td>
     </tr>
     <tr>
       <td align= "left"><code>track_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>user_id</code></td>
       <td align= "center">integer</td>
       <td align= "right">foreign key, not null, index</td>
     </tr>
     <tr>
       <td align= "left"><code>created_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
     <tr>
       <td align= "left"><code>updated_at</code></td>
       <td align= "center">datetime</td>
       <td align= "right">not null</td>
     </tr>
  </tbody>
</table>