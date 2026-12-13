# words-ideas-and-encouragement

A Jekyll blog for words, ideas, and encouragement.

## Local development

```sh
bundle install
bundle exec jekyll serve
```

The site will be available at `http://localhost:4000/words-ideas-and-encouragement/`.

## Comment moderation

Visitor comments are submitted through Staticman and held for approval.

1. Install the [Staticman GitHub App](https://github.com/apps/staticman-net) on this repository.
2. Staticman will open a pull request containing each submitted comment.
3. Merge the pull request to publish the comment, or close/delete the pull request to discard it.
