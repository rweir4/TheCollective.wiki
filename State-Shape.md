```
{
  entities: {
    users: {
      id: ,
      firstname: ,
      lastname: ,
      username: , 
      collections_ids: [],
      follows_ids: [],
      followers_ids: []
    },
    Collections: {
      id: ,
      title: ,
      item_ids: []
    },
    Items: {
      id: ,
      image_url: ,
      title: ,
      description: ,
      board_id: ,
      author_id: ,
    }
  },
  ui: {
    settingsDropdown: true/false,
    loading: true/false
  },
  errors: {
    login:
    ItemForm:
    CollectionsForm:
  },
  session: {
    id:
    username:
  }
}
```