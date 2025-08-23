# OSErrors

**Newest update as of 8/23/2025:** This issue seems to have been resolved by upgrading to Python 3.12 in [#565](https://github.com/HackAtUCI/irvinehacks-site/pull/565)

When we receive increased traffic to the site, the site ends up crashing with `OSError: Too Many Open Files`. This is an issue not with our end, but rather an issue with an [Mangum](https://mangum.io/), an adapter for running ASGI (e.g. FastAPI) applications in AWS Lambda.

Redeploying the current deployment resolves the issue temporarily, so as a workaround, we deploy an AWS Lambda function to automatically trigger a redeploy upon seeing an error in our Axiom logs.

Some possible remedies for this are:

- Migrating the backend to AWS Lambda
- Migrating the backend to a cloud server (instead of serverless)
- Migrating the backend to TypeScript, allowing easier integration with Next.js

**Update:** The exception trace traces back to the file `vc_init.py`, which was recently updated to support later versions of Python. This may resolve the above issue.

# Barcode Scanner

In IrvineHacks 2024, we used a barcode scanner to scan barcodes on participants' badges to check them into the hackathon and its workshops. However, on certain devices, especially iPhones, the scanner generally failed to detect barcodes, forcing us to type the numbers of the barcode in manually. This may have been due to the focusing ability of the cameras.

In IrvineHacks 2025, we didn't use barcode scanners. Perhaps in the later hackathons, barcode scanners could be revisited.

# Extreme Resource Usage

**Newest update as of 8/23/2025:** We removed the Canvas in [#498](https://github.com/HackAtUCI/irvinehacks-site/pull/498), so this shouldn't be an issue anymore.

On some devices, the fireflies on the home page cause CPU usage to spike. See [#192](https://github.com/HackAtUCI/irvinehacks-site-2024/issues/192) for a more in-depth explanation of the issue.

# Build Errors: Dynamic Server Usage

**Newest update as of 8/23/2025:** We fixed this in [#525](https://github.com/HackAtUCI/irvinehacks-site/pull/525).

When building the frontend application, multiple errors about dynamic server usage appear because Next.js attempts to build pages statically. See [#168](https://github.com/HackAtUCI/irvinehacks-site-2024/issues/168) for a more in-depth explanation of the issue.