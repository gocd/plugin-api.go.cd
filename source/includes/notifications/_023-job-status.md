## Job Status Changed

Version 5.0 (proposed) lets plugins follow an individual job while other jobs in its stage are still running.
Subscribe to `job-status` in [Notifications Interested In](#notifications-interested-in).
The subscription covers every pipeline. Use the identifiers in the request to select the jobs you need.

<p class='request-name-heading'>Request name</p>

`job-status`

<p class='request-body-heading'>Request body</p>

> A job completed with a failed result on the second run of its stage.

```json
{
  "pipeline": {"name": "app", "counter": "42", "label": "v42", "group": "apps"},
  "stage": {"name": "build", "counter": "2"},
  "job": {
    "id": 123,
    "name": "test",
    "state": "Completed",
    "result": "Failed",
    "agent-uuid": "f1994406-91a6-42ea-bac9-86be76d35657",
    "transition-id": 456,
    "transition-time": "2026-01-02T03:04:05.000+0000"
  }
}
```

Both counters are strings. The pipeline group can be `null` if GoCD can no longer resolve it.
The numeric `job.id` identifies an execution. Jobs configured to run multiple times or on every
agent have separate IDs and instance names. The agent UUID can be `null` before assignment.

### Interpreting job transitions

A typical job moves through `Scheduled`, `Assigned`, `Preparing`, `Building`, `Completing`
and `Completed`. The result starts as `Unknown`. At `Completing`, tasks have finished and
artifact publishing can still change the result. For example, a job can go from
`Completing` with `Passed` to `Completed` with `Failed`. Use `Completed` for the final outcome.

* A cancelled job can go directly from `Scheduled` to `Completed` with result `Cancelled`.
* A rescheduled job emits `Rescheduled`. Its replacement has a new job ID.
* When selected jobs are rerun, GoCD skips the history copied from jobs that did not run again.

GoCD queues new state transitions after the database transaction commits. Repeating the same
state or updating only the result does not create another state transition. The plugin cannot
block the job by returning a failure.

GoCD groups messages for the same job on the plugin queue to preserve enqueue order across workers.
Different jobs can interleave. Notifications can expire, so consumers should tolerate gaps.
Use the numeric `transition-id` to recognize duplicate deliveries from the same server.
The UTC `transition-time` records when the state changed. Multiple transitions can share a timestamp.

<p class='response-code-heading'>Response code</p>

Return `200` for a request the plugin understands.

<p class='response-body-heading'>Response body</p>

> Successful processing

```json
{"status": "success"}
```

> Processing failed

```json
{"status": "failure", "messages": ["Could not deliver the notification for job 123"]}
```

GoCD reports processing errors in server health messages.
