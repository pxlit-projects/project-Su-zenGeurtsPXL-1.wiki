# Content management & publishing system news articles/blog posts
In this project, students build a full-stack application for managing and publishing internal news articles within an organization. This system enables editors to write, approve, and publish articles, keeping employees up-to-date with the latest news.

1. Post Service: Allow editors to create and edit posts
2. Review Service: Allow editors to approve or reject posts
3. Comment Service: Allow users to comment on posts

# User stories
### Post Service
- [US1](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/issues/2): 
As an editor, I want to be able to create new posts so I can share news and updates with the organization

- [US2](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/issues/4): As an editor, I want to be able to save posts as drafts so I can continue working on them later or wait for approval

- [US3](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/issues/5): As an editor, I want to be able to edit the content of a post so I can correct errors and update content

- [US4](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/issues/6): As a user, I want to be able to see an overview of published posts so that I can stay up to date with the latest news

- [US5](https://github.com/pxlit-projects/project-Su-zenGeurtsPXL-1/issues/7): As a user I want to be able to filter posts based on content, author & category

### Review Service
- US7: As editor, I want to be able to review and approve or reject submitted posts so that only approved content is published

- US8: As an editor, I want to be notified when a post is approved or rejected so I know whether it can be published or needs to be revised

- US9: As an editor, I want to be able to add comments when a post is rejected so the editor knows what changes are needed

### Comment Service
- US10: As a user I want to be able to comment on a post so I can share my opinion or ask questions
 
- US11: As a user I want to be able to read comments from other colleagues so that I can get an impression of their opinion or questions about the article

- US12: As a user I want to be able to edit or delete my own comments so that I can always correct or delete my own contributions

# Authentication
Developing an authentication system is not necessary

### Frontend
AuthService that keeps track of the role or user. Change role or user via login screen, no communication with backend needed

### Backend
Reads role or user from header and uses it in logic

### Testing
- Backend (70%) &rarr; Intelij IDEA
- Frontend (50%) &rarr; Jasmine & ~~Karming~~ Jest