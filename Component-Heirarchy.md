## General:
App
- NavBarContainer
  - LeftNavBarContainer
    - LogoHomeButton 
    - SearchForm
  - RightNavBarContainer
    - HomeButton
    - ExploreButton
    - ProfileButton
    - LogoutButton
- MainPage

## SessionFormContainer
-For SignUp: ItemIndex
- SessionFormContainer
  - SessionForm

## Profile
- UserInfoContainer
  - InfoItems
  - PictureItem
### Will have either pins or boards container, depending on user input.
- ViewOptionsButtonsContainer
  - ViewOptionsButtonsIndex
    - ViewOptionsButtons
  - CollectionsContainer
    - CollectionsIndex
      - CollectionsItem
  - ItemsContainer
    - ItemIndex
      - ItemToCollect

## Feed
- ItemsContainer
  - ItemIndex
    - ItemToCollect

## Collection Show Page
- CollectionInfoContainer
  - CollectionInfoItems
- ItemsContainer
  - ItemIndex
    - ItemToCollect


## ItemToCollect Show Page
- ImageContainer
  - ImageInfoItems

## Edit ItemToCollect Page
- EditItemFormContainer
  - EditItemForm

If collecting an item:
- RepinFormContainer
  - RepinForm
    - PinImageContainer
      - PinDescription
    - BoardTitleIndex
      - BoardTitles

If creating an item:
- CreateItemFormContainer
  - CreateItemForm
  - ImageUploadContainer
  - ImageInfoContainer

## Item/User Search
- SearchBarContainer
  - SearchBarForm
  - SearchResultsIndex
    - SearchResultsItem

## Follows/Followers Page
- UserInfoContainer
  - InfoItems
  - PictureItem
  - ViewOptionsButtonsContainer
    - ViewOptionsButtonsIndex
      - ViewOptionsButtons
### if view option is users
- FollowsContainer
  - FollowsIndex
    - FollowsItem
### if view option is collections
- CollectionsContainer
  - CollectionsIndex
    - CollectionsItem