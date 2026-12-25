# Functional Requirements

## 1. Posts

| ID | Requirement |
|----|-------------|
| FR-1.1 | Users shall be able to create posts. |
| FR-1.2 | Users shall be able to view posts they have permission to see. |
| FR-1.3 | Users shall be able to edit their own posts. |
| FR-1.4 | Users shall be able to delete their own posts. |

## 2. Post Visibility

| ID | Requirement |
|----|-------------|
| FR-2.1 | A post shall have one of two visibility settings: **public** or **private**. |
| FR-2.2 | A public post shall be visible to all users. |
| FR-2.3 | A private post shall be visible only to its author. |

## 3. Comments

| ID | Requirement |
|----|-------------|
| FR-3.1 | A post shall be either **commentable** or **uncommentable**. |
| FR-3.2 | Users shall be able to comment on commentable posts they can view. |
| FR-3.3 | The system shall prevent new comments and replies on uncommentable posts. |
| FR-3.4 | Users shall be able to reply to a comment (comment on a comment), with deep nesting: replies can themselves be replied to. |
| FR-3.5 | Users shall be able to edit their own comments. |
| FR-3.6 | Users shall be able to delete their own comments. |
| FR-3.7 | A post's author shall be able to delete other users' comments on that post. |
| FR-3.8 | A post's author shall be able to set the post as uncommentable, including after it has received comments. |
| FR-3.9 | When a post is set to uncommentable, its existing comments and replies shall be hidden but not deleted. |
| FR-3.10 | When a post is set to commentable again, its hidden comments and replies shall reappear. |
| FR-3.11 | Deleting a comment shall also delete all replies nested under it. |

## 4. Likes

| ID | Requirement |
|----|-------------|
| FR-4.1 | Users shall be able to like a post. |
| FR-4.2 | Users shall be able to like a comment. |
| FR-4.3 | Users shall be able to remove their own likes. |
| FR-4.4 | The author of a post or comment shall be able to see who liked it. |

## 5. Following

| ID | Requirement |
|----|-------------|
| FR-5.1 | Users shall be able to follow other users. |
| FR-5.2 | Users shall be able to unfollow users they follow. |
| FR-5.3 | Following a user shall not require that user's approval. |
| FR-5.4 | Following a user shall not change which posts the follower can see. |

## 6. Notifications

| ID | Requirement |
|----|-------------|
| FR-6.1 | When a user publishes a public post, the system shall notify that user's followers. |
| FR-6.2 | When a user likes a post, the system shall notify the post's author. |
| FR-6.3 | When a user likes a comment, the system shall notify the comment's author. |
| FR-6.4 | When a user comments on a post, the system shall notify the post's author. |
| FR-6.5 | When a user replies to a comment, the system shall notify that comment's author. |
| FR-6.6 | When a user replies to any comment on a post, at any depth, the system shall also notify the post's author. |

## Assumptions

These go beyond the stated requirements and should be confirmed:

- Only a post's author can edit or delete it (FR-1.3, FR-1.4).
- "Private" means visible to the author only (FR-2.3).
- Users can only comment on posts they can view (FR-3.2).
- Only the post's author can change its commentable setting (FR-3.8, FR-3.10).
- The recipients of a new-post notification are the author's followers, and private posts notify no one (FR-6.1).
- Users are not notified of their own actions (section 6).
