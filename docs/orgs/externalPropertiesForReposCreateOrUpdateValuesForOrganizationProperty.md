---

name: Create or update external custom property values for a property across organization repositories
example: octokit.rest.orgs.externalPropertiesForReposCreateOrUpdateValuesForOrganizationProperty({ org, property_name, repository_values, repository_values[].repository_name, repository_values[].value })
route: PATCH /orgs/{org}/properties/installations/values/{property_name}
scope: orgs
type: API method
---

# Create or update external custom property values for a property across organization repositories

Create new or update existing external custom property values for a single named property across repositories that belong to an organization.

Up to 100 repository values can be updated in a single request. Repositories not included in the request are left unchanged.

Using a value of `null` for a repository will remove or 'unset' the property value for that repository. A request that only contains `null` values for a property that does not yet exist is a no-op.

To use this endpoint, the authenticated GitHub App must have the `organization_external_properties_for_repos:write` permission.

```js
octokit.rest.orgs.externalPropertiesForReposCreateOrUpdateValuesForOrganizationProperty({
        org,
property_name,
repository_values,
repository_values[].repository_name,
repository_values[].value
      })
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
<tr><td>repository_values</td><td>yes</td><td>

The names of repositories and the values that the named external custom property will be set to.

</td></tr>
<tr><td>repository_values[].repository_name</td><td>yes</td><td>

The name of the repository

</td></tr>
<tr><td>repository_values[].value</td><td>yes</td><td>

The value assigned to the repository. Set to `null` to unset the value for this repository.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/orgs/custom-properties#create-or-update-external-custom-property-values-for-a-property-across-organization-repositories).
