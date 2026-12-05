---

name: Create a repository Actions policy
example: octokit.rest.actions.createRepoActionsPolicy({ owner, repo, name, enforcement, rules[].type, rules[].parameters.allowed_actors, rules[].parameters.allowed_actors[].id, rules[].parameters.allowed_actors[].type, rules[].parameters.allowed_events })
route: POST /repos/{owner}/{repo}/actions/policies
scope: actions
type: API method
---

# Create a repository Actions policy

Create an Actions policy for a repository.
Omitting `workflow_path` targets all workflows without storing an explicit condition.

```js
octokit.rest.actions.createRepoActionsPolicy({
        owner,
repo,
name,
enforcement,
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
    <tr><td>owner</td><td>yes</td><td>

The account owner of the repository. The name is not case sensitive.

</td></tr>
<tr><td>repo</td><td>yes</td><td>

The name of the repository without the `.git` extension. The name is not case sensitive.

</td></tr>
<tr><td>name</td><td>yes</td><td>

The name of the policy.

</td></tr>
<tr><td>enforcement</td><td>yes</td><td>

The enforcement level of the ruleset. `evaluate` allows admins to test rules before enforcing them. Admins can view insights on the Rule Insights page (`evaluate` is only available with GitHub Enterprise).

</td></tr>
<tr><td>conditions</td><td>no</td><td>

Conditions for a repository Actions policy. The object may be empty to preserve or use the
default workflow targeting, or contain only `workflow_path`.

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

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/policies#create-a-repository-actions-policy).
