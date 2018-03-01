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
    - SettingsDropdown
      - ProfileSettingsLink
      - LogoutButton
- MainPage

## SessionFormContainer
- SessionForm

## Profile
- UserInfoContainer
  - InfoItems
  - PictureItem
### Will have either pins or boards container, depending on user input.
- ViewOptionsButtonsContainer
  - ViewOptionsButtonsIndex
    - ViewOptionsButtons
  - BoardsContainer
    - BoardIndex
      - BoardItem
  - PinsContainer
    - PinsIndex
      - PinItem

## Feed/Profile
- PinsContainer
  - PinsIndex
    - PinItem

## Board Show Page
- BoardInfoContainer
  - BoardInfoItems
- PinContainer
  - PinsIndex
    - PinItem


## Pin Show Page
- ImageContainer
  - ImageInfoItems

## Edit Pin Page
- EditPinFormContainer
  - EditPinForm

## Repin Page
- RepinFormContainer
  - RepinForm
    - PinImageContainer
      - PinDescription
    - BoardTitleIndex
      - BoardTitles

## Create Pin Page
- CreatePinFormContainer
  - CreatePinForm
  - ImageUploadContainer
  - ImageInfoContainer

## Pin/User Search
- SearchBarContainer
  - SearchBarForm
  - SearchResultsIndex
    - SearchResultsItem

## Follows/Followers Page
- RelationshipInfoContainer
  - Follows/FollowersNumbers
  - ProfilePic
  - ViewOptionsButtonsContainer
    - ViewOptionsButtonsIndex
      - ViewOptionsButtons
### if view option is users
- FollowsContainer
  - FollowsIndex
    - FollowsItem
### if view option is boards
- BoardsContainer
  - BoardIndex
    - BoardItem