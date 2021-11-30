# Steps

1. Create a branch for your proof of concept e.g. `task/FP-1234-thing-to-review`.
1. Create a pull request via URL* (not GitHub interface):

    ```
    https://github.com/tacc-wbomar/django-cms-quickstart/compare/main...poc/FP-1234-thing-to-review?template=plugin_review.md
    ```

    Where `poc/FP-1234-thing-to-review` is the branch to be reviewed.

    And `plugin_review.md` is the filename of the review template to use.

---

\* In order to use [this repo's pull request templates](https://github.com/tacc-wbomar/django-cms-quickstart/tree/main/.github/PULL_REQUEST_TEMPLATE), GitHub requires [a URL with parameters](https://stackoverflow.com/a/62613198/11817077).