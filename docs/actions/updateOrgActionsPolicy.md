---

name: Update an organization Actions policy
example: octokit.rest.actions.updateOrgActionsPolicy({ org, policy_id, rules[].type, rules[].parameters.allowed_actors, rules[].parameters.allowed_actors[].id, rules[].parameters.allowed_actors[].type, rules[].parameters.allowed_events })
route: PUT /orgs/{org}/actions/policies/{policy_id}
scope: actions
type: API method
---

# Update an organization Actions policy

Update an Actions policy for an organization.
Omitting `workflow_path` preserves the policy's existing workflow targeting.

```js
octokit.rest.actions.updateOrgActionsPolicy({
        org,
policy_id,
rules[].type,
rules[].parameters.allowed_actors,
rules[].parameters.allowed_actors[].id,
rules[].parameters.allowed_actors[].type,
rules[].parameters.allowed_events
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
<tr><td>policy_id</td><td>yes</td><td>

The ID of the policy.

</td></tr>
<tr><td>name</td><td>no</td><td>

The name of the policy.

</td></tr>
<tr><td>enforcement</td><td>no</td><td>

The enforcement level of the ruleset. `evaluate` allows admins to test rules before enforcing them. Admins can view insights on the Rule Insights page (`evaluate` is only available with GitHub Enterprise).

</td></tr>
<tr><td>conditions</td><td>no</td><td>

Conditions for an organization Actions policy. The conditions object should contain one of
`repository_name`, `repository_id`, or `repository_property`, and may also contain `workflow_path`.

</td></tr>
<tr><td>rules</td><td>no</td><td>

An array of rules within the policy.

</td></tr>
<tr><td>rules[].type</td><td>yes</td><td>

</td></tr>
<tr><td>rules[].parameters</td><td>no</td><td>

</td></tr>
<tr><td>rules[].parameters.allowed_actors</td><td>yes</td><td>

Select the actors who can run Actions workflows.

</td></tr>
<tr><td>rules[].parameters.allowed_actors[].id</td><td>yes</td><td>

ID of the actor authorized to trigger Actions workflows.

</td></tr>
<tr><td>rules[].parameters.allowed_actors[].type</td><td>yes</td><td>

The type of the actor

</td></tr>
<tr><td>rules[].parameters.allowed_events</td><td>yes</td><td>

Select the events that can trigger Actions workflows.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/policies#update-an-organization-actions-policy).
