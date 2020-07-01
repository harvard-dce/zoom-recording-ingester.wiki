## Things you will need

* python 3.8
* the python `virtualenv` package
* an Opsworks Opencast cluster, including:
    * the base url of the admin node
    * the user/pass combo of the Opencast API system account user
    * OC database password
* A Zoom account API key and secret
* Email of Zoom account with privileges to download recordings
* An email address to receive alerts and other notifications

## CloudFormation stack setup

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

## Zoom Webhook Setup

Once the Zoom Ingester pipeline is operational you can configure your Zoom account to
send completed recording notifications to it via the Zoom Webhook settings.

1. Get your ingester's webhook endpoint URL. You can find it in the `invoke stack.status` output
or by browsing to the release stage of your API Gateway REST api.
1. Go to [marketplace.zoom.us](marketplace.zoom.us) and log in. Under "Develop" select "Build App."
1. Give your app a name. Turn off "Intend to publish this app on Zoom Marketplace."
Choose app type "Webhook only app."
1. Click "Create." Fill out the rest of the required information,
and enter the API endpoint under "Event Subscription."
1. Make sure to subscribe to "All recordings have completed" events.
1. Activate the app.