<img src="https://raw.githubusercontent.com/Egulu-Cloud/cli/abf1019c429772065e0475e180c705790f3cb02e/logo.png" width="104" alt="Egulu Cloud">

# Egulu Cloud

Deploy a web app, run containers and connect a database in one project. Use the console to explore, the CLI to work from a terminal, or an SDK to build the same operations into your own tools.

[**Open the console ↗**](https://console.egulu.cloud/) &nbsp; · &nbsp; [Documentation](https://docs.egulu.cloud/) &nbsp; · &nbsp; [Products](https://egulu.cloud/products) &nbsp; · &nbsp; [Pricing](https://egulu.cloud/pricing) &nbsp; · &nbsp; [Contact](https://egulu.cloud/contact)

[![The CLI command egulu locations list calls GET /v1/locations](https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/locations.png)](https://docs.egulu.cloud/cli/locations/list.html)

## Choose a starting point

| Tool | First task | Requirements |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/cli.svg" width="20" height="20" alt=""> &nbsp; [**Egulu CLI**](https://github.com/Egulu-Cloud/cli#install) | Sign in with a passkey and list locations | Linux, macOS or Windows |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/dotnet.svg" width="20" height="20" alt=""> &nbsp; [**.NET**](https://github.com/Egulu-Cloud/sdk-dotnet#install) | Count the available locations in C# | .NET 10 |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/python.svg" width="20" height="20" alt=""> &nbsp; [**Python**](https://github.com/Egulu-Cloud/sdk-python#install) | Print location IDs and handle API errors | Python 3.10+ |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/typescript.svg" width="20" height="20" alt=""> &nbsp; [**TypeScript**](https://github.com/Egulu-Cloud/sdk-typescript#install) | Read a list of instances one page at a time | Node.js 20+ |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/go.svg" width="20" height="20" alt=""> &nbsp; [**Go**](https://github.com/Egulu-Cloud/sdk-go#install) | Give an API request a 15-second deadline | Go 1.27+ |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/opentofu.svg" width="20" height="20" alt=""> &nbsp; [**Infrastructure as code**](https://github.com/Egulu-Cloud/terraform-provider-plat#install) | Install the provider and validate a configuration | OpenTofu or Terraform |
| <img src="https://raw.githubusercontent.com/Egulu-Cloud/.github/main/profile/dotnet.svg" width="20" height="20" alt=""> &nbsp; [**.NET Aspire**](https://www.nuget.org/packages/Egulu.Hosting/0.1.325-alpha) | Start with the [Egulu Aspire template](https://www.nuget.org/packages/Egulu.Templates/0.1.325-alpha) | .NET 10 and Aspire CLI |

[NuGet](https://www.nuget.org/profiles/Egulu-Cloud) · [npm](https://www.npmjs.com/package/@egulu/sdk) · [PyPI](https://pypi.org/project/egulu-sdk/) · [Homebrew](https://github.com/Egulu-Cloud/homebrew-tap) · [Scoop](https://github.com/Egulu-Cloud/cli#scoop) · [Nix](https://github.com/Egulu-Cloud/cli#nix) · [Arch Linux](https://github.com/Egulu-Cloud/cli#arch-linux) · [CLI downloads](https://github.com/Egulu-Cloud/cli/releases/tag/v0.1.0)

Prefer the browser? [Start with Web Apps](https://egulu.cloud/products/web-apps) to explore hosting options for your project.

## Make your first request

[Install the CLI](https://github.com/Egulu-Cloud/cli#install) and run these commands. The first opens a browser for passkey sign-in. The second lists locations without creating resources.

```sh
egulu auth signin --api https://api.egulu.cloud --portal https://console.egulu.cloud
egulu locations list --api https://api.egulu.cloud
```

Each SDK guide calls the [same endpoint](https://docs.egulu.cloud/cli/locations/list.html), so you can switch languages and compare results.

[Developer guides](https://egulu.cloud/developers) · [CLI reference](https://docs.egulu.cloud/cli/index.html) · [HTTP API](https://docs.egulu.cloud/api/) · [GitLab projects](https://gitlab.com/egulu-cloud)

## Get help

- **Code and examples** · Open an issue in the relevant GitHub project with your version and a minimal example using sample data.
- **Account or billing** · Contact [support@egulu.cloud](mailto:support@egulu.cloud).
- **Security** · [Report a vulnerability privately](https://egulu.cloud/security#report) to [security@egulu.cloud](mailto:security@egulu.cloud).
- **Abuse** · Email [abuse@egulu.cloud](mailto:abuse@egulu.cloud).

Keep credentials, personal information and project data out of public issues.
