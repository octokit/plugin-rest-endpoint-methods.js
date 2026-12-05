---

name: Detach configurations from repositories
example: octokit.rest.codeSecurity.detachConfiguration({ org, selected_repository_ids })
route: DELETE /orgs/{org}/code-security/configurations/detach
scope: codeSecurity
type: API method
---

# Detach configurations from repositories

Detach code security configuration(s) from a set of repositories.
Repositories will retain their settings but will no longer be associated with the configuration.

The authenticated user must be an administrator or security manager for the organization to use this endpoint.

Repositories with active enterprise-enforced attachments are skipped unless the authenticated user can manage the enterprise's code security settings; the rest are detached. Inactive enterprise-enforced attachments, such as failed attachments, are detached. The request still returns `204` if every repository is skipped.

OAuth app tokens and classic PATs require the `write:org` scope. Managing enterprise-enforced configurations also requires `admin:enterprise` and is not supported by fine-grained PATs or GitHub App access tokens.

```js
octokit.rest.codeSecurity.detachConfiguration({
  org,
  selected_repository_ids,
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
<tr><td>selected_repository_ids</td><td>yes</td><td>

An array of repository IDs to detach from configurations. Up to 250 IDs can be provided.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/code-security/configurations#detach-configurations-from-repositories).
