---

name: Get runner version end-of-life schedule for an organization
example: octokit.rest.actions.getRunnerVersionDeprecationForOrg({ org, version })
route: GET /orgs/{org}/actions/runners/deprecations/{version}
scope: actions
type: API method
---

# Get runner version end-of-life schedule for an organization

Gets the end-of-life schedule for a specific runner version in an organization. Returns the runner version
and the dates when registration and runtime support will end.

Authenticated users must have admin access to the organization to use this endpoint.

OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.

```js
octokit.rest.actions.getRunnerVersionDeprecationForOrg({
  org,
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
    <tr><td>org</td><td>yes</td><td>

The organization name. The name is not case sensitive.

</td></tr>
<tr><td>version</td><td>yes</td><td>

The runner version to look up.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/self-hosted-runners#get-runner-version-end-of-life-schedule-for-an-organization).
