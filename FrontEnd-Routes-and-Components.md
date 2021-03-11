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
  * inner components dependent on routes below
  * default `VideoIndex`
    * `VideoIndexItem`

`/watch?v=:videoId`
  * `VideoPlayer`
  * `VideoDetail`
    * `VideoDetailHeadings`  (title, views, upload date)
    * `VideoDetailActions`  (like, unlike, share, report)
      * `VideoLikes`
    * `UserDetail`  (icon, username, subscribers, subscribe button)
    * `VideoDetailDescription`  (body, show more / less button)
  * `CommentForm`
  * `CommentIndex`
    * `CommentIndexItem`  (profile pic, username, date, body, likes, reply button)
  * `RecommendBarIndex`
    * `RecommendBarIndexItem`  (thumbnail, title, username, views, time since upload)

`/feed/trending`  (filter based on # of views)
  * `VideoIndex`
    * `VideoIndexItem`

`/feed/subscriptions`  (filter based on subscribes)
  * `VideoIndex`
    * `VideoIndexItem`

`/feed/likedvideos`  (filter based on likes)
  * `VideoIndex`
    * `VideoIndexItem`

`/account`  (edit page for user account info)
* `AccountForm`

`/channel/:username`
* User channel 
* `UserDetail`

`/signup`  (exact)
* AccountForm

`/signin`  (exact)
* SessionForm

`/home`  (redirect to root)





