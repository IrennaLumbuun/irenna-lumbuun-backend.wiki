Welcome to the irenna-lumbuun-backend wiki!

# Back-end design
## Projects
### Database Design
```
Projects: [
  {
     "_id": ObjectID,
     "title": String,
     "bgImage": String,
     "description": String,
     "url": String,
     "tags": Array of String
  }, 
  ...
]
```
### APIs
1. Insert new projects to the database
POST `/projects`
```
 {
     "title": String,
     "bgImg": String, (optional)
     "description": String, (optional)
     "url": String (optional)
     "tags": Array of String
  }
```
2. Delete projects from the database
DELETE `/projects`
```
{
   "title": String
}
```
3. Get project ID from title
GET `/projects`
```
{
   "title": String
}
```
4. Update projects
PUT `/projects/{project_id}/{attribute_to_change}`
```
{
   {attribute_to_change}: {new_value}
}
```

## Technologies
### Database Design
```
Technologies:
{
   "_id": ObjectID,
   "Name": String,
   "Projects: Array of project's _id
}
```

### APIs
1. Get list of projects based on technologies
GET `/technologies`
```
{
   "Name": String
}
```
2. Update project array in technology
PUT `/technologies/name`
```
{
   "project_id": project_id_to_insert
}
```
3. Create new technology
POST `/technologies`
```
{
   "Name": String
   "Projects": Array of project's _id
}
```