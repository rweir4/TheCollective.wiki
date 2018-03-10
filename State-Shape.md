```
{
  entities: {
    users: {
      id: ,
      firstname: ,
      lastname: ,
      email: , 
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
    modal: {
      createItemModal,
      createBoardModal,
      editItemModal,
      editBoardModal
    }
  },
  errors: {
    session:
    Items:
    Collections:
  },
  session: {
    id:
    email:
  }
}
```