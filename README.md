# Setup Mokksy in GitHub Actions

This example uses [`mokksy/setup-mokksy@v1`](https://github.com/marketplace/actions/setup-mokksy) to mock a shipping carrier in a GitHub Actions job. It accompanies the [Mokksy blog post on running HTTP integration tests in GitHub Actions](https://mokksy.dev/blog/setup-mokksy-github-actions/).

The [Shipping integration workflow](.github/workflows/shipping-test.yml) starts Mokksy with [`mocks/shipping.yaml`](mocks/shipping.yaml), reads the port from the action's output, and sends `GET /shipping/quote`. It checks that the mock returns the expected $5.00 USD quote for standard delivery.

## Run the example

Fork this repository and open a pull request in your fork, or select **Actions → Shipping integration → Run workflow** to start it manually. The job runs on Ubuntu and needs no shipping provider account or credentials.

To adapt the example to your application, pass the workflow's `CARRIER_BASE_URL` to your own integration test. See the [GitHub Actions guide](https://mokksy.dev/docs/mokksy/github-actions/) for configuration options.
