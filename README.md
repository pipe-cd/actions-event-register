# actions-event-register
A GitHub action for registering Events to PipeCD. This action makes it easier to use the Event watcher feature in a GitHub Actions workflow.
For Event watcher, see: [the documentation](https://pipecd.dev/docs/user-guide/event-watcher).

## Inputs

### `api-address`

**Required**: gRPC address to the PipeCD api server.

### `api-key`

**Required**: API key to which the READ_WRITE role is attached.

### `event-name`

**Required**: The name of Event.

### `data`

**Required**: The string value of event data.

### `labels`

**Optional**: The comma-separated list of labels for the event. Format: key=value,key2=value2

### `contexts`

**Optional**:　Require pipectl >= v0.49.3. The comma-separated list of contexts for the event. Format: key=value,key2=value2

### `commit-hash`

**Optional**: Require pipectl >= 0.51.0. The commit hash that triggers the event. This is required if you want to use PipeCD Deployment Trace feature.

### `commit-url`

**Optional**: Require pipectl >= 0.51.0. The URL of commit that triggers the event. This is required if you want to use PipeCD Deployment Trace feature.

### `commit-title`

**Optional**: The title of commit that triggers the event.

### `commit-message`

**Optional**: The message of commit that triggers the event.

### `commit-author`

**Optional**: The author of commit that triggers the event.

### `commit-timestamp`

**Optional**: The timestamp of commit that triggers the event.

### `pipectl-version`

**Optional**: The version of pipectl command. Release versions: https://github.com/pipe-cd/pipecd/releases

## Examples
At first, you need to create new secrets with the name `PIPECD_API_ADDRESS` and `PIPECD_API_KEY`.
The value of `PIPECD_API_ADDRESS` must be in a format like "host:443" because the communication is done via gRPC.

### Using the commit SHA as data

```yaml
name: "Register an event on PipeCD"
on:
  push:
    branches:
    - main
jobs:
  register-event:
    runs-on: ubuntu-latest
    steps:
    - uses: pipe-cd/actions-event-register@v1.2.1
      with:
        api-address: ${{ secrets.PIPECD_API_ADDRESS }}
        api-key: ${{ secrets.PIPECD_API_KEY }}
        event-name: image-update
        labels: app=foo,env=dev
        data: ${{ github.sha }}
```

### Using a Git tag as data

Pushing a new tag such as `v1.2.3` registers `v1.2.3` as the event data.
Moving or deleting an existing tag skips the job.

```yaml
name: "Register an event on PipeCD"
on:
  push:
    tags:
    - 'v[0-9]+.[0-9]+.[0-9]+'
jobs:
  register-event:
    if: github.event.created
    runs-on: ubuntu-latest
    steps:
    - uses: pipe-cd/actions-event-register@v1.2.1
      with:
        api-address: ${{ secrets.PIPECD_API_ADDRESS }}
        api-key: ${{ secrets.PIPECD_API_KEY }}
        event-name: image-update
        labels: app=foo,env=dev
        data: ${{ github.ref_name }}
```
