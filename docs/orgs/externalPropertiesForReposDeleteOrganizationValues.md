---

name: Remove all external custom property values for a property across all organization repositories
example: octokit.rest.orgs.externalPropertiesForReposDeleteOrganizationValues({ org, property_name })
route: DELETE /orgs/{org}/properties/installations/values/{property_name}
scope: orgs
type: API method
---

# Remove all external custom property values for a property across all organization repositories

Removes all external custom property values for a specified property name across all repositories that belong to an organization.

To use this endpoint, the authenticated GitHub App must have the `organization_external_properties_for_repos:write` permission.

```js
octokit.rest.orgs.externalPropertiesForReposDeleteOrganizationValues({
  org,
  property_name,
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
<tr><td>property_name</td><td>yes</td><td>

The name of the external custom property

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/orgs/custom-properties#remove-all-external-custom-property-values-for-a-property-across-all-organization-repositories).
