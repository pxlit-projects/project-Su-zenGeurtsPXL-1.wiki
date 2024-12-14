> Architecture: https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/blob/main/architecture/architecture.md

# Entities
![UML Diagram of enitities](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/blob/main/architecture/entities.drawio.svg)

### User roles
- Editor 
- User

# End points
### Post Service
- [x] @GetMapping("/") `getAllPosts()`
- [x] @GetMapping("/{id}") `getPostById(@PathVariable Long id)`
- [x] @GetMapping("/categories") `getAllPostCategories()`
- [x] @GetMapping("/published") `getPublishedPosts()`
- [ ] @GetMapping("/submitted") `getSubmittedPosts()`
- [ ] @GetMapping("/{id}/with-reviews") `getPostByIdWithReviews(@PathVariable Long id)` &rarr; `Review Service` [SYNC]
- [ ] @GetMapping("/{id}/with-comments") `getPostByIdWithComments(@PathVariable Long id)` &rarr; `Comment Service` [SYNC]
- [x] @GetMapping("/user/{userId}") `getPostsByuserId(@PathVariable Long userId)`
- [ ] @GetMapping("/user/{userId}/with-notifications") `getPostsByuserIdWithNotifications(@PathVariable Long userId)` &rarr; `Notification Service` [SYNC]
- [x] @PostMapping("/") `addPost(@RequestBody PostRequest postRequest)`
- [x] @PostMapping("/submit/{id}") `submitPost(@PathVariable Long id)`
- [ ] @PostMapping("/publish/{id}") `publishPost(@PathVariable Long id)` &rarr; `Review Service` [SYNC]
- [x] @PutMapping("/{id}") `editPost(@PathVariable Long id, @RequestBody PostRequest postRequest)`

### Review Service
- [ ] @GetMapping("/{id}") `getReviewById(@PathVariable Long id)`
- [ ] @PostMapping("/approve/{postId}") `approvePost(@PathVariable Long postId)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]
- [ ] @PostMapping("/reject/{postId}") `rejectPost(@PathVariable Long postId)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]
- [ ] @PostMapping("/addReview/{postId}") `addReview(@PathVariable Long postId, @RequestBody ReviewRequest reviewRequest)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]

### Comment Service
- [ ] @GetMapping("/{id}") `getCommentById(@PathVariable Long id)`
- [ ] @PostMapping("/") `addComment(@RequestBody CommentRequest commentRequest)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]
- [ ] @PutMapping("/{id}") `editComment(@RequestBody CommentRequest commentRequest)`
- [ ] @DeleteMapping("/{id}") `deleteCommentById(@PathVariable Long id)`

### Notification Service
- [ ] @GetMapping("/{id}") `getNotificationById(@PathVariable Long id)`
- [ ] @PostMapping("/") `addNotification(@RequestBody NotificationRequest notificationRequest)`
- [ ] @PutMapping("/{id}/read") `readNotification(@PathVariable Long id, @RequestBody NotificationRequest notificationRequest)`
