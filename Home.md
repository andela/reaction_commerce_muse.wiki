# Welcome to the reaction_commerce_muse wiki!

## Git naming conventions and best practices
### Branch Naming
 {story type}-{2-3 word summary}-{pivotal tracker id}
1. story-type - Indicates the context of the branch and should be one of:
* ft == Feature
* bg == Bug
* ch == Chore
2. story-summary - Short 2-3 words summary about what the branch contains
e.g ft-sort-filter-145751729
### PR Naming
[STORY_ID] Story description
e.g #145751729 Implement sorting and filtering of search results
### PR Description Template (Markdown)
#### What does this PR do?
#### Description of Task to be completed?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant pivotal tracker stories?
#### Screenshots (if appropriate)
#### Questions:
e.g ....


### Commits
[story-type #[pivotal-tracker-id]] Description of task that has been implemented.
1. story-type - Indicates the context of the branch. Should be one of:
 * Feature
 * Bug
 * Chore
e.g [Feature #145751729] Add sort and filter functionality
