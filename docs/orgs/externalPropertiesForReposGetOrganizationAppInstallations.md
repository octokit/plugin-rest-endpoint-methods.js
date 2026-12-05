---

name: Get registered app installations for external custom properties
example: octokit.rest.orgs.externalPropertiesForReposGetOrganizationAppInstallations({ org })
route: GET /orgs/{org}/properties/installations
scope: orgs
type: API method
---

# Get registered app installations for external custom properties

Gets the registered GitHub App installations used to read and write external custom properties for an organization.

A GitHub App installation token will only be able to see its own registration info, whereas an authenticated user will be able to see all registrations for the organization.

To use this endpoint, the authenticated caller must have the `organization_external_properties_for_repos:admin` permission.

```js
octokit.rest.orgs.externalPropertiesForReposGetOrganizationAppInstallations({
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

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/orgs/custom-properties#get-registered-app-installations-for-external-custom-properties).
