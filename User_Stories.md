# First user story

## Save Bookmarks
As a user, I want to bookmark items so that I can quickly return to them later.

## Functional requirements
Given an item selected by the user, when the bookmark request is submitted, then the microservice saves the item to the user's bookmark list.

## Quality attributes & Non-functional requirements
Reliability: Given a valid bookmark request, when a user saves an item, then the microservice must successfully store the bookmark and make it available for retrieval in at least 99% of requests.

# Second user story

## Retrieve Bookmarks
As a user, I want to view my saved bookmarks so that I can quickly access previously saved items.

## Functional requirements
Given a user has saved bookmarks, when the bookmark list is requested, then the microservice returns all bookmarked items associated with that user.

## Quality attributes & Non-functional requirements
Performance: Given a user with up to 1,000 bookmarks, when the bookmark list is requested, then the service returns the list within 2 seconds.
