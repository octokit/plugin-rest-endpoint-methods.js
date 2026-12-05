---

name: Get the AI Scan setting for an organization
example: octokit.rest.codeScanning.getAiScanEnablementForOrg({ org })
route: GET /orgs/{org}/code-scanning/ai-scan
scope: codeScanning
type: API method
---

# Get the AI Scan setting for an organization

Gets the AI Scan setting stored on an organization.

The response reports the value stored on the organization. Organization respects enterprise policy.

The authenticated user must be an owner or security manager for the organization to use this endpoint.

OAuth app tokens and personal access tokens (classic) need the `admin:org`, `repo`, or `write:org` scope to use this endpoint. Organization owners can use `admin:org` or `repo`; security managers need `write:org`.

```js
octokit.rest.codeScanning.getAiScanEnablementForOrg({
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

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/code-scanning/code-scanning#get-the-ai-scan-setting-for-an-organization).
