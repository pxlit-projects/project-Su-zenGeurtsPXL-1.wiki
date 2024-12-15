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
- [x] @GetMapping("/submitted") `getSubmittedPosts()`
- [x] @GetMapping("/{id}/with-reviews") `getPostByIdWithReviews(@PathVariable Long id)` &rarr; `Review Service` [SYNC]
- [ ] @GetMapping("/{id}/with-comments") `getPostByIdWithComments(@PathVariable Long id)` &rarr; `Comment Service` [SYNC]
- [x] @GetMapping("/user/{userId}") `getPostsByuserId(@PathVariable Long userId)`
- [ ] @GetMapping("/notification/user/{userId}") `getNotificationsByuserId(@PathVariable Long userId)`
- [x] @PostMapping("/") `addPost(@RequestBody PostRequest postRequest)`
- [x] @PostMapping("/submit/{id}") `submitPost(@PathVariable Long id, @RequestBody PostRequest postRequest)`
- [x] @PostMapping("/publish/{id}") `publishPost(@PathVariable Long id)` &rarr; `Review Service` [SYNC]
- [x] @PutMapping("/{id}") `editPost(@PathVariable Long id, @RequestBody PostRequest postRequest)`

### Review Service
- [x] @GetMapping("/post/{id}") `getReviewsByPostId(@PathVariable Long postId)`
- [x] @PostMapping("/approve") `approve(@RequestBody ReviewRequest reviewRequest)` &rarr; `Post Service` [SYNC] &rarr; `Post Service` [ASYNC]
- [x] @PostMapping("/reject") `reject(@RequestBody ReviewRequest reviewRequest)` &rarr; `Post Service` [SYNC] &rarr; `Post Service` [ASYNC]
- [ ] @PostMapping("/addReview") `addReview(@RequestBody ReviewRequest reviewRequest)` &rarr; `Post Service` [SYNC] &rarr; `Notification Service` [ASYNC]

### Comment Service
- [ ] @GetMapping("/{id}") `getCommentById(@PathVariable Long id)`
- [ ] @PostMapping("/") `addComment(@RequestBody CommentRequest commentRequest)` &rarr; `Post Service` [SYNC] &rarr; `Post Service` [ASYNC]
- [ ] @PutMapping("/{id}") `editComment(@RequestBody CommentRequest commentRequest)`
- [ ] @DeleteMapping("/{id}") `deleteCommentById(@PathVariable Long id)`
