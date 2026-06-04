# OCI Smart Delete - Security & Auditing Documentation

## 1. Codebase Overview & Interaction with OCI
`OCI Smart Delete` is a Python-based utility (with a Flask web interface and CLI) designed to rapidly discover and delete resources within a specified Oracle Cloud Infrastructure (OCI) compartment.

### Architecture
- **Language/Framework**: Python 3, using the official `oci` Python SDK. The web UI uses `flask`.
- **Authentication**: Uses standard OCI CLI configuration files (e.g., `~/.oci/config`) or environment variables. It acts entirely as the local user and does not implement custom auth protocols.
- **Discovery Mechanism**: Relies on the OCI Search service (`oci.resource_search.ResourceSearchClient`) to quickly find resources in a compartment. For a small subset of non-searchable resources, it directly queries the specific OCI service.
- **Execution**: The tool groups discovered resources by type, orders them based on predefined dependency rules, and invokes the respective OCI SDK `delete` or `terminate` methods.

### Network and Data Flow
- **Inbound Connections**: The web interface (if used) binds to `127.0.0.1:8080` by default. It is not designed to be exposed to the public internet.
- **Outbound Connections**:
  - Connects strictly to Oracle Cloud Infrastructure (OCI) API endpoints via the official SDK.
  - **No telemetry, analytics, or phone-home mechanisms exist in the codebase.**
- **Data Storage**: All state is held in memory during the execution. No persistent local databases are created, and no OCI data is cached to disk.

## 2. Security & Safety Review (Secondary Auditing)

We have performed a comprehensive security review of the primary executable (`oci_smart_delete.py`), the web server (`web_app.py`), and the setup scripts (`setup.sh`, `setup.bat`).

### Findings
- **No Scope Creep / Privilege Escalation**: The code *never* creates new Identity and Access Management (IAM) policies, users, groups, or API keys. It operates strictly within the existing permissions of the provided API key.
- **No Agent Installation**: The tool operates in an entirely agentless manner. It does not deploy compute instances, run scripts on existing instances, or install persistent software in your OCI environment.
- **Safe Resource Exclusions**: The tool is hardcoded to skip deleting certain critical or auto-managed resources (e.g., `PrivateIp`, `Vnic`, `DnsResolver`, `DrgRouteTable`) to prevent bricking underlying cloud infrastructure configurations that are meant to be managed by the parent resource.
- **Dependency Management**: Standard dependency handling via `requirements.txt` (`oci`, `flask`, `cryptography`). The setup scripts use local Python virtual environments (`venv`), isolating the tool from system-wide Python packages.

### Verification of Scope Creep
- Verified that `oci.identity.IdentityClient` is used *exclusively* for reading/listing compartments and tenancy details (`list_compartments`, `get_tenancy`).
- The tool does not invoke `CreatePolicy`, `UpdatePolicy`, or any other IAM modification commands.
- The software cannot "creep" its scope because it strictly uses the privileges of the OCI profile provided. If the profile cannot delete a resource, the API call simply returns a 403 Forbidden error, and the tool logs it as a failure.

## 3. How to Detach the Software

Detaching `OCI Smart Delete` from your environment is straightforward because it is a stateless, locally-run script that leaves no footprint in your OCI tenancy (other than the resources it successfully deleted).

### Step 1: Stop Local Processes
If the web interface or background deletion is running, stop it:
- Close the terminal window where `web_app.py` or `oci_smart_delete.py` is running.
- Alternatively, find and kill the process:
  ```bash
  # Find the process
  pgrep -f web_app.py
  pgrep -f oci_smart_delete.py
  # Kill it (replace PID with the process ID)
  kill -9 <PID>
  ```

### Step 2: Remove Local Files
Since no data is stored outside the project directory (except the standard OCI config file which you may want to keep for other tools), you simply need to delete the project folder:
```bash
rm -rf /path/to/OCI-SmartDelete
```
*This removes the source code, the virtual environment, and any local execution logs.*

### Step 3: Revoke API Keys (Optional but Recommended)
If you created an OCI API key specifically for this tool, you should remove it from your OCI account:
1. Log into the OCI Console.
2. Go to **Profile -> User Settings -> API Keys**.
3. Identify the fingerprint of the key used for the tool (found in your `~/.oci/config`).
4. Click the action menu (three dots) and select **Delete**.

### Step 4: Verify No Cloud Footprint Remains
Because this tool does not install anything in OCI, there are no agents to remove, no webhooks to detach, and no background jobs to cancel in your cloud environment.
- You can verify this by checking **Identity -> Policies** to confirm no new policies were created during the time the tool was used.
- Check **Developer Services -> Resource Manager -> Stacks** to ensure no terraform stacks were deployed by the tool (the tool does not have this capability).
