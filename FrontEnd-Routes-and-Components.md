`/`
* `MastHead`
  * LeftNav button
  * Home button
  * Search bar
  * Upload button
  * Github button
  * LinkedIn button
  * User icon or Login button

* `LeftNav`
  * Home button
  * Trending button
  * Subscriptions button
  * Liked Videos button

* `LeftPopUpNav`
  * same as LeftNav plus:
    * `SubscriptionsIndex`
    * Settings button

* `Main`
  * `VideoIndex`
    * `VideoIndexItem`

`/search?q=:searchTerm`
* filter `VideoIndexItem`s based on searchTerm

`/feed/trending`
* filter `VideoIndexItem`s based on # of views

`/feed/likedvideos`
* filter `VideoIndexItem`s based on likes

`/feed/subscriptions`
*   * `userIndex`




`/watch?v=:videoId`
  * `VideoPlayer`
  * `VideoDetail`
    * `VideoDetailHeadings`  (title, views, upload date)
    * `VideoDetailActions`  (like, unlike, share, report)
    * `UserDetail`  (icon, username, subscribers, subscribe button)
    * `VideoDetailDescription`  (body, show more / less button)
  * `CommentForm`  (icon, input, cancel, comment)
  * `CommentIndex`
    * `CommentIndexItem`  (icon, username, date, body, likes, reply button)
  * `RecommendBarIndex`
    * `RecommendBarIndexItem`  (thumbnail, title, username, views, time since upload)


`/channel/:username` (aka user show page)
* User channel image
* `UserDetail`
* Menu (home, videos, about, etc.)
* `VideoIndex`
  * `VideoIndexItem`


`/signup`  (exact)
* `AccountForm`

`/account`  (redirect to current user channel)

`/account/edit`  (bonus: edit page for user account info)
* `AccountForm`

`/signin`  (exact)
* `AccountForm` (with if else logic based on path)

`/home`  (redirect to root)

* modal will be used for uploading



