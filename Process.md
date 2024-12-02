> Architecture: https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/blob/main/architecture/architecture.md

# Entities
![UML Diagram of enitities](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/blob/main/architecture/entities.drawio.svg)

### User roles
- Editor 
- User 
- Guest???

# End points
### Post Service
- [ ] @GetMapping("/") `getAllPosts()`
- [ ] @GetMapping("/{id}") `getPostById(Long id)`
- [ ] @GetMapping("/categories") `getAllPostCategories()`
- [ ] @GetMapping("/published") `getPublishedPosts()`
- [ ] @GetMapping("/submitted") `getSubmittedPosts()`
- [ ] @GetMapping("/{id}/with-reviews") `getPostByIdWithReviews(Long id)` &rarr; `Review Service` [SYNC]
- [ ] @GetMapping("/{id}/with-comments") `getPostByIdWithComments(Long id)` &rarr; `Comment Service` [SYNC]
- [ ] @GetMapping("/notifications/{userId}") `getPostsByuserIdWithNotifications(Long userId)` &rarr; `Notification Service` [SYNC]
- [ ] @PostMapping("/") `addPost(PostRequest postRequest)`
- [ ] @PostMapping("/{id}/submit") `submitPost(Long id)`
- [ ] @PostMapping("/{id}/publish") `publishPost(Long id)` &rarr; `Review Service` [SYNC]
- [ ] @PutMapping("/{id}") `editPost(Long id, PostRequest postRequest)`

### Review Service
- [ ] @GetMapping("/{id}") `getReviewById(Long id)`
- [ ] @PostMapping("/") `addReview(ReviewRequest reviewRequest)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]


### Comment Service
- [ ] @GetMapping("/{id}") `getCommentById(Long id)`
- [ ] @PostMapping("/") `addComment(CommnetRequest commentRequest)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]
- [ ] @PutMapping("/{id}") `editComment(CommnetRequest commentRequest)`
- [ ] @DeleteMapping("/{id}") `deleteCommentById(Long id)`

### Notification Service
- [ ] @GetMapping("/{id}") `getNotificationById(Long id)`
- [ ] @PostMapping("/") `addNotification(NotificationRequest notificationRequest)`
- [ ] @PutMapping("/{id}/read") `readNotification(Long id, NotificationRequest notificationRequest)`
