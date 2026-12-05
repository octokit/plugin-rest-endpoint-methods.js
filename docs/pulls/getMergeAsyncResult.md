---

name: Get the result of an asynchronous merge
example: octokit.rest.pulls.getMergeAsyncResult({ owner, repo, pull_number, uuid })
route: GET /repos/{owner}/{repo}/pulls/{pull_number}/merge-async/{uuid}
scope: pulls
type: API method
---

# Get the result of an asynchronous merge

Fetches the current result of an asynchronous merge request, identified by the UUID that was returned when the merge was requested.

While the request's status is `pending`, the response includes the UUID, merge method, merge action, and expected head SHA of the request. Once the asynchronous request completes, its status is one of:

- `merged`: The pull request was merged into the base branch. The response includes the merge commit OID.
- `enqueued`: The pull request was added to a merge queue.
- `failed`: The request failed. The response includes a message describing the failure.

An `enqueued` result is final for the merge queue requests and does not mean the pull request has merged. This result does not change when the merge queue later merges the pull request. To get the eventual merge status, [check if a pull request has been merged](https://docs.github.com/rest/pulls/pulls#check-if-a-pull-request-has-been-merged).

The result of an asynchronous merge request is retained for 24 hours after its most recent update. After this window the request expires and this endpoint returns a `404` response for its UUID.

```js
octokit.rest.pulls.getMergeAsyncResult({
  owner,
  repo,
  pull_number,
  uuid,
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
<tr><td>uuid</td><td>yes</td><td>

The UUID of the asynchronous merge request, as returned when the merge was requested.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/pulls/pulls#get-the-result-of-an-asynchronous-merge).
