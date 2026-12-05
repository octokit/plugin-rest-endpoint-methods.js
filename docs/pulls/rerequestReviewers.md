---

name: Rerequest reviewers for a pull request
example: octokit.rest.pulls.rerequestReviewers({ owner, repo, pull_number })
route: POST /repos/{owner}/{repo}/pulls/{pull_number}/requested_reviewers/rerequest
scope: pulls
type: API method
---

# Rerequest reviewers for a pull request

Rerequests reviews for a pull request from a given set of users and/or teams.
This endpoint triggers [notifications](https://docs.github.com/github/managing-subscriptions-and-notifications-on-github/about-notifications). Creating content too quickly using this endpoint may result in secondary rate limiting. For more information, see "[Rate limits for the API](https://docs.github.com/rest/using-the-rest-api/rate-limits-for-the-rest-api#about-secondary-rate-limits)" and "[Best practices for using the REST API](https://docs.github.com/rest/guides/best-practices-for-using-the-rest-api)."

```js
octokit.rest.pulls.rerequestReviewers({
  owner,
  repo,
  pull_number,
});
```

## Parameters

<table>
  <thead>
    <tr>
      <th>name</th>
      <th>required</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>owner</td><td>yes</td><td>

The account owner of the repository. The name is not case sensitive.

</td></tr>
<tr><td>repo</td><td>yes</td><td>

The name of the repository without the `.git` extension. The name is not case sensitive.

</td></tr>
<tr><td>pull_number</td><td>yes</td><td>

The number that identifies the pull request.

</td></tr>
<tr><td>reviewers</td><td>no</td><td>

An array of user `login`s whose reviews will be rerequested.

</td></tr>
<tr><td>team_reviewers</td><td>no</td><td>

An array of team `slug`s whose reviews will be rerequested.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/pulls/review-requests#rerequest-reviewers-for-a-pull-request).
