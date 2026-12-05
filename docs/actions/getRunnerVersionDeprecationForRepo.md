---

name: Get runner version end-of-life schedule for a repository
example: octokit.rest.actions.getRunnerVersionDeprecationForRepo({ owner, repo, version })
route: GET /repos/{owner}/{repo}/actions/runners/deprecations/{version}
scope: actions
type: API method
---

# Get runner version end-of-life schedule for a repository

Gets the end-of-life schedule for a specific runner version in a repository. Returns the runner version
and the dates when registration and runtime support will end.

Authenticated users must have admin access to the repository to use this endpoint.

OAuth app tokens and personal access tokens (classic) need the `repo` scope to use this endpoint.

```js
octokit.rest.actions.getRunnerVersionDeprecationForRepo({
  owner,
  repo,
  version,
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
<tr><td>version</td><td>yes</td><td>

The runner version to look up.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/self-hosted-runners#get-runner-version-end-of-life-schedule-for-a-repository).
