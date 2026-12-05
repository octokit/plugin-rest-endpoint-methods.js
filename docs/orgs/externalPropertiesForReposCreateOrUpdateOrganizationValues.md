---

name: Create or update external custom property values for organization repositories
example: octokit.rest.orgs.externalPropertiesForReposCreateOrUpdateOrganizationValues({ org, repository_names, properties, properties[].property_name, properties[].value })
route: PATCH /orgs/{org}/properties/installations/values
scope: orgs
type: API method
---

# Create or update external custom property values for organization repositories

Create new or update existing external custom property values for repositories in a batch that belong to an organization.
Each target repository will have its external custom property values updated to match the values provided in the request.

A maximum of 30 repositories can be updated in a single request.

Using a value of `null` for an external custom property will remove or 'unset' the property value from the repository.

To use this endpoint, the authenticated GitHub App must have the `organization_external_properties_for_repos:write` permission.

```js
octokit.rest.orgs.externalPropertiesForReposCreateOrUpdateOrganizationValues({
        org,
repository_names,
properties,
properties[].property_name,
properties[].value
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
<tr><td>repository_names</td><td>yes</td><td>

The names of repositories that the external custom property values will be applied to.

</td></tr>
<tr><td>properties</td><td>yes</td><td>

List of external custom property names and associated values to apply to the repositories.

</td></tr>
<tr><td>properties[].property_name</td><td>yes</td><td>

The name of the property

</td></tr>
<tr><td>properties[].value</td><td>yes</td><td>

The value assigned to the property

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/orgs/custom-properties#create-or-update-external-custom-property-values-for-organization-repositories).
