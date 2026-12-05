---

name: Delete an organization Actions policy
example: octokit.rest.actions.deleteOrgActionsPolicy({ org, policy_id })
route: DELETE /orgs/{org}/actions/policies/{policy_id}
scope: actions
type: API method
---

# Delete an organization Actions policy

Delete an Actions policy for an organization.

```js
octokit.rest.actions.deleteOrgActionsPolicy({
  org,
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
    <tr><td>org</td><td>yes</td><td>

The organization name. The name is not case sensitive.

</td></tr>
<tr><td>policy_id</td><td>yes</td><td>

The ID of the policy.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/policies#delete-an-organization-actions-policy).
