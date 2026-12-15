<p align="center">
  <a href="https://egulu.cloud/"><img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/egulu.png" width="72" alt="Egulu"></a>
</p>

<h1 align="center">Egulu Cloud</h1>

<p align="center">Deploy a web app, run containers and connect a database from one project.</p>

<p align="center">
  <a href="https://egulu.cloud/">Website</a> &nbsp;·&nbsp;
  <a href="https://console.egulu.cloud/">Console</a> &nbsp;·&nbsp;
  <a href="https://docs.egulu.cloud/">Documentation</a> &nbsp;·&nbsp;
  <a href="https://egulu.cloud/pricing">Pricing</a> &nbsp;·&nbsp;
  <a href="https://egulu.cloud/contact">Contact</a>
</p>

## Start building

[Explore the products](https://egulu.cloud/products) to see what you can run on Egulu Cloud. For your first deployment, start with [Web Apps](https://egulu.cloud/products/web-apps). To automate a project, choose a client below. Each guide includes installation steps and a first command or example.

| Tool | Use it to | Get started |
| --- | --- | --- |
| [Egulu CLI](https://github.com/Egulu-Cloud/cli) | Inspect resources from a terminal or a CI job | [Linux, macOS and Windows](https://github.com/Egulu-Cloud/cli#install) |
| [.NET](https://github.com/Egulu-Cloud/sdk-dotnet) | Call the API with typed C# request builders | [.NET 10 package](https://github.com/Egulu-Cloud/sdk-dotnet#install) |
| [TypeScript](https://github.com/Egulu-Cloud/sdk-typescript) | Add cloud operations to a Node.js service | [ES modules and types](https://github.com/Egulu-Cloud/sdk-typescript#install) |
| [Python](https://github.com/Egulu-Cloud/sdk-python) | Build inventory scripts with Python 3.10+ | [Python wheel](https://github.com/Egulu-Cloud/sdk-python#install) |
| [Go](https://github.com/Egulu-Cloud/sdk-go) | Integrate the API into Go services and tools | [Go module](https://github.com/Egulu-Cloud/sdk-go#install) |
| [OpenTofu and Terraform](https://github.com/Egulu-Cloud/terraform-provider-plat) | Describe infrastructure in version-controlled configuration | [Provider packages](https://github.com/Egulu-Cloud/terraform-provider-plat#install) |

## Try a read-only request

After [installing the CLI](https://github.com/Egulu-Cloud/cli#install), sign in with your passkey and list the locations available to you.

```sh
egulu auth signin --api https://api.egulu.cloud --portal https://console.egulu.cloud
egulu locations list --api https://api.egulu.cloud
```

The SDK guides use the same [locations request](https://docs.egulu.cloud/cli/locations/list.html). You can compare the responses across languages without provisioning infrastructure.

[Developer guides](https://egulu.cloud/developers) · [CLI reference](https://docs.egulu.cloud/cli/index.html) · [HTTP API](https://docs.egulu.cloud/api/)

## Get help

- **Client bugs and feature requests** belong in the relevant repository’s Issues tab. Share your version and a minimal example with sample data.
- **Account, project and billing questions** go to [support@egulu.cloud](mailto:support@egulu.cloud).
- **Security concerns** should go privately to [security@egulu.cloud](mailto:security@egulu.cloud). See [how to report a vulnerability](https://egulu.cloud/security#report).
- **Reports of abuse** go to [abuse@egulu.cloud](mailto:abuse@egulu.cloud).

Keep credentials, personal information and project data out of public issues.
