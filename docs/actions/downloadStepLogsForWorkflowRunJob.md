---

name: Download step logs for a workflow run job
example: octokit.rest.actions.downloadStepLogsForWorkflowRunJob({ owner, repo, job_id, step_number })
route: GET /repos/{owner}/{repo}/actions/jobs/{job_id}/steps/{step_number}/logs
scope: actions
type: API method
---

# Download step logs for a workflow run job

Gets a redirect URL to download a plain text file of logs for a specific step of a workflow job. This link expires after
1 minute. Look for `Location:` in the response header to find the URL for the download.

This endpoint is intended for selective retrieval of one step. To download complete job logs, use the
[job logs endpoint](https://docs.github.com/rest/actions/workflow-jobs#download-job-logs-for-a-workflow-run).

Anyone with read access to the repository can use this endpoint.

If the repository is private, OAuth tokens and personal access tokens (classic) need the `repo` scope to use this endpoint.

```js
octokit.rest.actions.downloadStepLogsForWorkflowRunJob({
  owner,
  repo,
  job_id,
  step_number,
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
<tr><td>job_id</td><td>yes</td><td>

The unique identifier of the job.

</td></tr>
<tr><td>step_number</td><td>yes</td><td>

The zero-based position number of the step in the job.

</td></tr>
  </tbody>
</table>

See also: [GitHub Developer Guide documentation](https://docs.github.com/rest/actions/workflow-jobs#download-step-logs-for-a-workflow-run-job).
