#### local environment setup

1. Make a python virtualenv and activate it however you normally do those things, e.g.: `virtualenv venv && source venv/bin/activate`
1. Python dependencies are handled via `pip-tools` so you need to install that first: `pip install pip-tools`
1. Install the dependencies by running `pip-sync`
1. Copy `example.env` to `.env` and update as necessary. See inline comments for an explanation of each setting
1. Run `invoke test` to confirm the installation
1. (Optional) run `invoke -l` to see a list of all available tasks + descriptions

#### deployment

1. Make sure your s3 bucket for packaged lambda code exists. The
name of the bucket comes from `LAMBDA_CODE_BUCKET` in `.env`. 
1. Run `invoke stack.create` to build the CloudFormation stack
1. Run `invoke generate-resource-policy` and paste the output into the API Gateway's "Resource Policy" field in the web console.
1. Enable CORS on the ingest endpoint:
    1. Navigate to the `/ingest` POST method in the api gateway UI
    1. In the "Actions" menu choose "Enable CORS"
    1. In the "Access-Control-Allow-Headers" field enter the following value, including the "'" marks:
       `'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token,Accept-Language,X-Requested-With'`
    1. Click "Enable" and confirm
    1. The follow-up screen will show the changes being applied. The last one will show a red X instead of a green checkmark.
       Apparently this is fine for our purposes and doesn't cause problems, so safe to ignore.
1. Populate the Zoom meeting schedule database. See the *Schedule DB* section below for more details.
    1. Export the DCE Zoom schedule google spreadsheet to a CSV file
    1. Run `invoke schedule.import-csv [filepath]`

That's it. Your Zoom Ingester is deployed and operational. To see a summary of the
state of the CloudFormation stack and the Lambda functions run `invoke stack.status`.

#### dependency changes

Dependencies for the project as a whole and the individual functions are managed using
the `pip-tools` command, `pip-compile`. Top-level dependencies are listed in a `.in` file
which is then compiled to a "locked" `.txt` version like so:

`pip-compile -o requirements.txt requirements.in`

Both the `.in` and `.txt` files are version-controlled, so the initial compile was
only necessary once. Now we only have to run `pip-compile` in a couple of situations:

* when upgrading a particular package.
* to update the project's base requirements list if a dependency for a specific function is changed

In the first case you run `pip-compile -P [package-name] [source file]` where `source_file` is the `.in` file getting the update.

Following that you must run `pip-compile` in the project root to pull the function-specific change(s) into the main project list.

Finally, run `pip-sync` to ensure the packages are updated in your virtualenv .