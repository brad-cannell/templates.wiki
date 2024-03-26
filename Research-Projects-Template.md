This page contains information intended to improve the efficiency of creating new repositories and project boards for research projects.

- [Instructions for creating repository templates](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)
- [Link to the research project repository template](https://github.com/brad-cannell/template_research_project)
- [Link to project board templates](https://github.com/orgs/brad-cannell/projects?query=is%3Aopen+is%3Atemplate)

# Issues

## Issue labels

Here is a template for issue labels, descriptions, and colors. Make sure to keep this table synchronized with the issue labels in the [template_research_project repository](https://github.com/brad-cannell/template_research_project/labels).

| Label            | Description                                                                    | Color   | Additional Notes                                                      |
|------------------|--------------------------------------------------------------------------------|---------|-----------------------------------------------------------------------|
| analysis         | An analysis that needs to be done                                              | #a2eeef |                                                                       |
| bug              | Something isn't working                                                        | #d73a4a |                                                                       |
| data wrangling   | A data wrangling task                                                          | #000000 |                                                                       |
| documentation    | Improvements or additions to the documentation                                 | #0075ca | Hex sticker, add `pkgdown`, update README.                            |
| duplicate        | This issue or pull request already exists                                      | #cfd3d7 |                                                                       |
| enhancement      | New technological (as opposed to content) feature or request                   | #a2eeef |                                                                       |
| feedback         | Feedback from the public                                                       | #008672 |                                                                       |
| future           | Things to consider in the future                                               | #7057ff | I'm not sure I want to keep this one. Going with it for now.          |
| good first issue | Good for newcomers                                                             | #7057ff |                                                                       |
| help wanted      | Could use some help with this issue                                            | #008672 |                                                                       |
| question         | General questions - not an issue/task                                          | #d876e3 | Refer to post on the discussion board.                                |
| quick            | These tasks may not be the most critical, but they should all be pretty quick  | #e4e669 | Potentially good for triage. Let's get these knocked out and move on. |
| review           | Something needs to be reviewed by the person this task is assigned to          | #8b0000 | Typically, I will be the one who needs to review.                     |
| revise content   | There is a new/better way to do something                                      | #98D4BA |                                                                       |

-   You may want to create a function in your [templates](https://github.com/brad-cannell/templates) package that sets the issue labels automatically. See an example in the [Quilt](https://pkgs.rstudio.com/quillt/reference/use_quillt_github_labels.html) package.

[Top](#top)