# Power BI Workspace Access Automation

A Databricks notebook that grants a user access to Power BI workspaces and their related deployment pipelines through the [Power BI REST API](https://learn.microsoft.com/rest/api/power-bi/), using a service principal. It checks before it changes anything, stops for review at the right points, verifies the result, and produces an email-ready access summary.

## What it does

| Block | Step | Changes anything? |
| --- | --- | --- |
| Configuration | Secret scope/key names, role rules, API endpoints | No |
| 1 | Authorization: OAuth2 client_credentials token for the Power BI API | No |
| 2a | Inputs: workspace names (multi-line or comma-separated, numbering stripped) and target user | No |
| 2b | Workspace lookup: case-insensitive substring match, all matches kept; stops if any name is not found | No |
| 2c | Review table of matched workspaces, IDs and planned roles | No |
| 3 | Existing role check: stops for review if the user already has a role | No |
| 4 | Grant workspace access (guarded by `CONFIRM_GRANT`) | **Yes** |
| 5 | Verify workspace access | No |
| 6a | Find deployment pipelines that have a stage on a matched workspace | No |
| 6b | Grant pipeline Admin access (guarded by `CONFIRM_PIPELINE_GRANT`) | **Yes** |
| 6c | Verify pipeline access | No |
| 7 | Access summary table plus an email-ready HTML version | No |

Role rules (configurable in the Configuration cell):

* Workspace name ends with `[Production]` -> `Contributor`
* Any other workspace -> `Member`
* Related deployment pipeline -> `Admin` (the only pipeline access right)

## Prerequisites

1. **Azure AD app registration (service principal)** with a client secret.
2. **Power BI tenant settings**: "Allow service principals to use Power BI APIs" enabled for the service principal (or a security group containing it).
3. **Service principal is Admin** on every workspace and deployment pipeline it should manage. The notebook only sees workspaces and pipelines the service principal has access to.
4. **Databricks secret scope** holding the tenant ID, client ID and client secret, for example:

   ```bash
   databricks secrets create-scope <your-secret-scope>
   databricks secrets put-secret <your-secret-scope> <tenant-id-key>
   databricks secrets put-secret <your-secret-scope> <client-id-key>
   databricks secrets put-secret <your-secret-scope> <client-secret-key>
   ```

## Usage

1. Import `pbi_workspace_access_automation` into your Databricks workspace.
2. In the **Configuration** cell, set `SECRET_SCOPE` and the three secret key names.
3. In **Block 2a**, set `WORKSPACE_NAMES_INPUT` and `TARGET_USER`.
4. Run Blocks 1 to 3 and review the tables. If the user already has roles, either stop or set `PROCEED_DESPITE_EXISTING_ROLES = True` to skip those workspaces.
5. Set `CONFIRM_GRANT = True` and run Blocks 4 and 5.
6. Run Block 6a, review, set `CONFIRM_PIPELINE_GRANT = True` and run Blocks 6b and 6c.
7. Run Block 7 and copy the rendered summary into an email for the user.

## Notes and limitations

* Substring matching keeps every match, so a short name can match more workspaces than intended. Always review Block 2c before granting.
* Commas split workspace names, so names containing a comma are not supported.
* The existing role check only sees roles assigned directly to the user, not access inherited through security groups.
* HTTP 429 (throttling) responses are retried up to 3 times using `Retry-After`.
* Secrets are read with `dbutils.secrets.get` and are never printed; the token request error only shows the Azure AD error fields.

## Security

No credentials, tenant IDs, workspace names or user names are stored in this repository. Clear notebook outputs before committing, since run outputs can contain workspace names, IDs and email addresses.
