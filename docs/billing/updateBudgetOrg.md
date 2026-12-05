---

name: Update a budget for an organization
example: octokit.rest.billing.updateBudgetOrg({ org, budget_id })
route: PATCH /organizations/{org}/settings/billing/budgets/{budget_id}
scope: billing
type: API method
---

# Update a budget for an organization

Updates an existing budget for an organization. The authenticated user must be an organization admin or billing manager.

```js
octokit.rest.billing.updateBudgetOrg({
  org,
  budget_id,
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
<tr><td>budget_id</td><td>yes</td><td>

The ID corresponding to the budget.

</td></tr>
<tr><td>budget_amount</td><td>no</td><td>

The budget amount in whole dollars. For license-based products, this represents the number of licenses.

</td></tr>
<tr><td>prevent_further_usage</td><td>no</td><td>

Whether to prevent additional spending once the budget is exceeded. For budgets with `user` or `multi_user_customer` scope, this must remain `true`.

</td></tr>
<tr><td>budget_alerting</td><td>no</td><td>

</td></tr>
<tr><td>budget_alerting.will_alert</td><td>no</td><td>

Whether alerts are enabled for this budget. Ignored for user-scopes as alerting is always disabled for them.

</td></tr>
<tr><td>budget_alerting.alert_recipients</td><td>no</td><td>

Array of user login names who will receive alerts. Ignored for user-scopes as alerting is always disabled for them.

</td></tr>
<tr><td>expires_at</td><td>no</td><td>

The date the budget will expire in `YYYY-MM-DD` format. Only dates in the future are accepted.
If not set, the budget will not expire. Setting to `null` or `0` will remove the expiration date from a budget if set.

Only supported for existing user-scoped budgets.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/billing/budgets#update-a-budget-for-an-organization).
