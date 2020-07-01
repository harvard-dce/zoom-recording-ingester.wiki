## Development

1. Create a dev/test stack by setting your `.env` `STACK_NAME` and `LAMBDA_CODE_BUCKET`
   to unique values, e.g. "myname-zoom-ingester"
1. Follow the usual stack creation steps outlined at the top
1. Make changes
1. Run `invoke deploy.all --do-release` to push changes to your Lambda functions.
Alternatively, to save time, if you are only editing one function, run `invoke deploy.[function name] --do-release`.
1. Run `invoke exec.pipeline[options]` to initiate the pipeline. See below for options.
1. Repeat

##### `invoke exec.webhook [uuid]`

Options: `--oc-series-id=XX`

This task will recreate the webhook notification for the recording identified by
`uuid` and manually invoke the `/new_recording` api endpoint.

##### `invoke exec.pipeline [uuid]`

Options: `--oc-series-id=XX`

Similar to `exec.webhook` except that this also triggers the downloader and
uploader functions to run and reports success or error for reach.

##### `invoke exec.on_demand [uuid]`

Options: `--oc-series-id=XXX --allow-multiple-ingests`

This task will manually invoke the `/ingest` endpoint. This is the endpoint used
by the Opencast "Zoom+" tool. Specify an opencast series id with `--oc-series-id=XX`.
Allow multiple ingests of the same recordiing (for testing purposes) with `--allow-multiple-ingests`.

## Testing

The lambda python functions each have associated unittests. To run them manually
execute:

`invoke test`

Alternatively you can run `tox`.