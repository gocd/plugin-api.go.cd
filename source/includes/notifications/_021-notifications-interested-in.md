## Notifications Interested In

This message is a request to the plugin to check what sort of notifications the plugin is interested to receive.


<p class='request-name-heading'>Request name</p>

`notifications-interested-in`

<p class='request-body-heading'>Request body</p>

The server will not provide a request body.

<p class='response-code-heading'>Response code</p>

The plugin is expected to return status `200` if it can understand the request.

<p class='response-body-heading'>Response Body</p>

Return a JSON object with a `notifications` array listing the events the plugin wants to receive.

* [Stage Status Changed](#stage-status-changed) (`stage-status`)
* [Agent Status Changed](#agent-status-changed) (`agent-status`)
* [Job Status Changed](#job-status-changed) (`job-status`, proposed in 5.0)

> A plugin using version 5.0 can request all three notifications.

```json
{
  "notifications": ["stage-status", "agent-status", "job-status"]
}
```

A plugin that supports both 4.0 and 5.0 should include `job-status` only when GoCD negotiates
version 5.0. Use `request.extensionVersion()` to check the negotiated version. A plugin that
only needs job notifications can return `{"notifications":["job-status"]}` on 5.0.
