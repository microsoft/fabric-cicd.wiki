## Development Tools

The `devtools/` directory contains several scripts to help contributors test and debug their code changes before submitting pull requests.

### Debug Scripts

#### debug_local.py

**Purpose**: Test full deployment workflows locally against a Microsoft Fabric workspace.

**Use Cases**:

-   Validate changes to publish/unpublish logic
-   Test deployments against different workspace configurations (item types, folder structures, sizes)
-   Debug item type-specific deployment issues
-   Verify feature flag behavior

**Configuration**:

```python
# 1. Set your workspace ID, environment, and repository directory path
workspace_id = "your-workspace-id"
environment = "DEV"  # Must match environment in parameter.yml
repository_directory = "root/sample/workspace" # In this example, our workspace content sits within the root/sample/workspace directory

# 2. Configure authentication (optional)
# Uncomment to use Service Principal authentication
# token_credential = ClientSecretCredential(
#     client_id="your-client-id",
#     client_secret="your-client-secret",
#     tenant_id="your-tenant-id"
# )

# 3. Enable debug logging (optional)
# change_log_level()

# 4. Set required feature flags, if any (optional)
# append_feature_flag("feature_flag_1")
# append_feature_flag("feature_flag_2")

# 5. Select item types to deploy (optional, otherwise deploys all supported item types)
# item_type_in_scope = ["Notebook", "DataPipeline", "Environment"]

# 6. Create the FabricWorkspace object
target_workspace = FabricWorkspace(
    workspace_id=workspace_id,
    environment=environment,
    repository_directory=repository_directory,
    # Uncomment to deploy specific item types
    # item_type_in_scope=item_type_in_scope,
    # Uncomment to use SPN auth
    # token_credential=token_credential,
)

# 7. Uncomment the operation(s) to test
# publish_all_items(target_workspace)
# unpublish_all_orphan_items(target_workspace)
```

**Usage**:

```powershell
cd /path/to/fabric-cicd
uv run python devtools/debug_local.py
```

#### debug_local config.py

**Purpose**: Test configuration-based deployment workflows using a `config.yml` file.

**Use Cases**:

-   Validate the experimental `deploy_with_config` feature
-   Test deployments with custom configurations
-   Debug configuration file parsing and validation

**Configuration**:

```python
# 1. Enable required feature flags
append_feature_flag("enable_experimental_features")
append_feature_flag("enable_config_deploy")

# 2. Point to your config file
config_file = "path/to/config.yml"

# 3. Set environment
environment = "dev"

# 4. Enable debug logging (optional)
# change_log_level()

# 5. Run deployment
deploy_with_config(
    config_file_path=config_file,
    environment=environment
)
```

**Usage**:

```powershell
uv run python "devtools/debug_local config.py"
```

#### debug_parameterization.py

**Purpose**: Validate `parameter.yml` files without running actual deployments.

**Use Cases**:

-   Test parameter file structure and syntax
-   Verify parameter values exist for target environment
-   Validate parameter files before committing

**Configuration**:

```python
# 1. Set repository directory containing parameter.yml
repository_directory = "path/to/workspace"

# 2. Define item types to validate against (optional)
#item_type_in_scope = ["DataPipeline", "Notebook", "Environment"]

# 3. Set target environment
environment = "PPE"

# 4. Use custom parameter file location (optional)
# parameter_file_path = "path/to/custom/parameter.yml"

# 5. Enable debug logging (optional)
# change_log_level()

# 6. Run the validaion function using the defined input
validate_parameter_file(
    repository_directory=repository_directory,
    # Uncomment to consider specific item types
    # item_type_in_scope=item_type_in_scope,
    # Comment to exclude target environment in validation
    environment=environment,
    # Uncomment to use a different parameter file name within the repository directory (default name: parameter.yml)
    # Assign to the constant in constants.py or pass in a string directly
    # parameter_file_name=constants.PARAMETER_FILE_NAME,
    # Uncomment to use a parameter file from outside the repository (takes precedence over parameter_file_name)
    # parameter_file_path=parameter_file_path,
    # Uncomment to use SPN auth
    # token_credential=token_credential,
)
```

**Usage**:

```powershell
uv run python devtools/debug_parameterization.py
```

This script will:

-   Parse the parameter file
-   Validate structure and required fields
-   Check that all parameters for the specified environment exist
-   Report any errors or warnings

#### debug_api.py

**Purpose**: Test Fabric REST API calls directly without going through full deployment workflows.

**Use Cases**:

-   Debug and validate Fabric API endpoints
-   Test API request/response payloads
-   Prototype new API integrations
-   Verify authentication and authorization
-   Troubleshoot API-specific issues

**Configuration**:

```python
# 1. Configure authentication (optional)
# Replace None with credential when using SPN auth
token_credential = None  # Uses DefaultAzureCredential if None

# 2. Set workspace ID if needed
workspace_id = "your-workspace-id"

# 3. Configure the API endpoint
api_url = f"{constants.DEFAULT_API_ROOT_URL}/v1/workspaces/{workspace_id}..."

# 4. Enable debug logging (optional)
# change_log_level()

# 5. Make the API call
response = fe.invoke(
    method="POST",  # GET, POST, PUT, DELETE, PATCH
    url=api_url,
    body={},  # Request payload
)
```

**Usage**:

```powershell
uv run python devtools/debug_api.py
```

This script provides direct access to Fabric REST APIs using the `FabricEndpoint` class, allowing to:

-   Test any Fabric REST API endpoint
-   Input HTTP methods and request bodies
-   Debug API responses without deployment overhead
-   Validate API changes during development

#### pypi_build_release_dev.ps1

**Purpose**: Build and publish development versions of the package to TestPyPI for testing.

**Use Cases**:

-   Test package installation and imports before releasing to production PyPI
-   Validate packaging configuration changes
-   Verify distribution includes all necessary files

**Usage**:

```sh
# From PowerShell terminal
cd devtools
.\pypi_build_release_dev.ps1
```

**Warning:** This script requires TestPyPI credentials configured in your environment. It's typically only used by maintainers preparing releases.

### Testing Your Changes

Before submitting a pull request, always test your changes:

1. **Run Unit Tests**:

    ```powershell
    uv run pytest -v
    ```

2. **Check Code Formatting**:

    ```powershell
    uv run ruff format
    uv run ruff check
    ```

3. **Test Import Functionality**:

    ```powershell
    uv run python -c "from fabric_cicd import FabricWorkspace; print('Import successful')"
    ```

4. **Use Debug Scripts**: Test your changes against real scenarios using the appropriate debug script from `devtools/`.

### Running Tests with Debug Output

To see detailed test output and debug information:

```powershell
# Run with verbose output
uv run pytest -v -s

# Run specific test file
uv run pytest tests/test_specific.py -v

# Run tests matching a pattern
uv run pytest -k "test_pattern" -v
```

## Additional Resources

-   [Contribution Guide](../contribution.md) - Setup instructions and PR requirements
-   [Feature Flags](optional_feature.md#feature-flags) - Available feature flags for advanced scenarios
-   [Getting Started](getting_started.md) - Basic installation and authentication
-   [Microsoft Fabric API Documentation](https://learn.microsoft.com/en-us/rest/api/fabric/core/) - Official API reference

## Getting Help

If you're still experiencing issues after following this guide:

1. **Enable debug logging** and capture the complete error log
2. **Check existing issues** on [GitHub](https://github.com/microsoft/fabric-cicd/issues)
3. **Create a new issue** using the appropriate template:
    - [Bug Report](https://github.com/microsoft/fabric-cicd/issues/new?template=1-bug.yml)
    - [Question](https://github.com/microsoft/fabric-cicd/issues/new?template=4-question.yml)
4. **Include the following** in your issue:
    - fabric-cicd version (`pip show fabric-cicd`)
    - Python version (`python --version`)
    - Relevant portions of `fabric_cicd.error.log` (redact sensitive information)
    - Minimal code to reproduce the issue
