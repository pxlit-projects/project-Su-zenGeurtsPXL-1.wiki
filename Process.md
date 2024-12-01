# Entities
![UML Diagram of enitities](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/blob/main/architecture/entities.drawio.svg)

### User roles
- Editor 
- User 
- Guest???

# End points
### Post Service
- @GetMapping("/") `getAllPosts()`
- @GetMapping("/{id}") `getPostById(Long id)`
- @GetMapping("/categories") `getAllPostCategories()`
- @GetMapping("/published") `getPublishedPosts()`
- @GetMapping("/submitted") `getSubmittedPosts()`
- @GetMapping("/notifications/{userId}") `getPostNotificationsByUserId(Long userId)`
- @GetMapping("/{id}/with-reviews") `getPostByIdWithReviews(Long id)` &rarr; REVIEW SERVICE `getReviewById(Long id)`
- @GetMapping("/{id}/with-comments") `getPostByIdWithComments(Long id)` &rarr; COMMENT SERVICE `getCommentById(Long id)`
- @GetMapping("/{id}") `getPostNotificationByPostId(Long postId)`
- @PostMapping("/") `postPost(PostRequest postRequest)`
- @PutMapping("/{id}") `putPost(Long id, PostRequest postRequest)`
- @PutMapping("/notification/{notificationId}") `putNotification(Long notificationId, NotificationRequest notificationRequest)`
- @DeleteMapping("/{id}") `deletePostById(Long id)`

### Review Service
- @PostMapping("/approve/{postId}") `approve(Long postId)` &rarr; POST SERVICE `putPost()` AND notify editor with rabbitmq
- @PostMapping("/reject/{postId}") `reject(Long postId)` &rarr; POST SERVICE `putPost()` AND notify editor with rabbitmq
- @PostMapping("/") `postReview(ReviewRequest reviewRequest)` &rarr; POST SERVICE `putPost()` AND notify editor with rabbitmq
- @GetMapping("/{id}") `getReviewById(Long id)`

### Comment Service
- @GetMapping("/{id}") `getCommentById(Long id)`
- @PostMapping("/") `postComment(CommnetRequest commentRequest)`
- @PutMapping("/{id}") `putComment(CommnetRequest commentRequest)`
- @DeleteMapping("/{id}") `deleteCommentById(Long id)`
