## Commits

Git commit message should be in this format:

`{type}({task}): {description}`

`{type}` should be one of:

* chore (ch)
* feature (ft)
* bug (bg)
* release (rl)
* refactor (rf)
* documentation (dc)
* test (tt)

`{task}` should indicate the category of the task implemented such as:

* user-auth
* circleci
* frontpage

`{description}` text should:

* use present tense: "create" not "created"
* not capitalize the first letter
* not end with a dot (.)

**Example commit message should be:**

`ft(user-auth): create sign in api`

`ch(circleci): add circle ci config file`

## Branch

Git branch naming should be in this format:

{type}-{2-4 word summary}

Type should be one of:
* chore (ch)
* feature (ft)
* bug (bg)
* release (rl)
* refactor (rf)
* documentation (dc)
* test (tt)

Example branch name:
`ft-user-registration-api-endpoint`

## Pull Request (PR)

The PR title should describe the task completed

Example:
`Complete user registration API`

### PR Description Template
The description of the PR should contain the following headings and corresponding content in Markdown format.
<pre>
#### What does this PR do?
#### What should be done for this PR to work?
#### How should this be manually tested?
#### Any background context you want to provide?
#### Screenshots (if any)
#### Comment?
</pre>