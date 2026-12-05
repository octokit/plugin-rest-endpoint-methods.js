---

name: Delete a repository Actions policy
example: octokit.rest.actions.deleteRepoActionsPolicy({ owner, repo, policy_id })
route: DELETE /repos/{owner}/{repo}/actions/policies/{policy_id}
scope: actions
type: API method
---

# Delete a repository Actions policy

Delete an Actions policy for a repository.

```js
octokit.rest.actions.deleteRepoActionsPolicy({
  owner,
  repo,
  policy_id,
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
<tr><td>policy_id</td><td>yes</td><td>

The ID of the policy.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/policies#delete-a-repository-actions-policy).
