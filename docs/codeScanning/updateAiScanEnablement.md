---

name: Update AI Scan enablement for a repository
example: octokit.rest.codeScanning.updateAiScanEnablement({ owner, repo })
route: PATCH /repos/{owner}/{repo}/code-scanning/ai-scan
scope: codeScanning
type: API method
---

# Update AI Scan enablement for a repository

Updates whether AI Scan is enabled for a repository.

OAuth app tokens and personal access tokens (classic) need the `repo` scope to use this endpoint with private or public repositories, or the `public_repo` scope to use this endpoint with only public repositories.

```js
octokit.rest.codeScanning.updateAiScanEnablement({
  owner,
  repo,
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
    <tr><td>owner</td><td>yes</td><td>

The account owner of the repository. The name is not case sensitive.

</td></tr>
<tr><td>repo</td><td>yes</td><td>

The name of the repository without the `.git` extension. The name is not case sensitive.

</td></tr>
<tr><td>pr_scan</td><td>no</td><td>

Whether to enable or disable AI Scan for the repository.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/code-scanning/code-scanning#update-ai-scan-enablement-for-a-repository).
