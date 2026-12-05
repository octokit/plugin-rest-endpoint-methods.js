---

name: Get all external custom properties for a GitHub App installation in an organization
example: octokit.rest.orgs.externalPropertiesForReposGetOrganizationDefinitions({ org })
route: GET /orgs/{org}/properties/installations/schema
scope: orgs
type: API method
---

# Get all external custom properties for a GitHub App installation in an organization

Gets all external custom properties defined for the authenticated GitHub App installation on an organization.

To use this endpoint, the authenticated GitHub App must have the `organization_external_properties_for_repos:read` permission.

```js
octokit.rest.orgs.externalPropertiesForReposGetOrganizationDefinitions({
  org,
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
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/orgs/custom-properties#get-all-external-custom-properties-for-a-github-app-installation-in-an-organization).
