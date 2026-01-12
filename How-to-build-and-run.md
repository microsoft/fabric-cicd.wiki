
### Working with `uv` and `ruff`
In `fabric-cicd` we rely on `uv` for fast, reproducible dependency management and virtual environment handling and `ruff` for code formatting and linting. 

**Prerequisites:**
* Visual Studio Code
* [Python](https://www.python.org/downloads/) (see [Installation](https://microsoft.github.io/fabric-cicd/latest/#installation) for version requirements)
* [PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell)
* [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows) or [Az.Accounts PowerShell module](https://www.powershellgallery.com/packages/Az.Accounts/2.2.3)
[Visual Studio Code (VS Code)](https://code.visualstudio.com/)

**Initial setup:**

Open the cloned repository in Visual Studio Code:

1. In a PowerShell terminal, run `activate.ps1` or `activate.sh` (for Linux) to install `uv`, and `ruff` if not already found and activate the default environment*.
2. Open the Command Palette (`Ctrl+Shift+P`) and select `Python: Select Interpreter` and choose the interpreter from the `.venv` directory. 
3. Open the Command Palette (`Ctrl+Shift+P`) and select `Extensions: Show Recommended Extensions`. Install all extensions recommended for the workspace.

*Note that this is technically optional. You can execute these steps manually as well, this is merely a helper.  

**Managing dependencies:**

All dependencies in this project are managed by `uv` which resolves all dependencies and locks the versions to speed up virtual environment creation.

*  For additions, run:
    ```sh
    uv add <package-name>
    ```
*   For removals, run:
    ```sh
    uv remove <package-name>
    ```

**Code formatting & linting:**
-   The python code within this project is maintained by `ruff`
-   If you install the recommended extensions, `ruff` will auto format on save of any file
-   Before being able to merge a PR, `ruff` is ran in a GitHub Action to ensure the files are properly formatted and maintained
-   To force linting, run the following
    ```sh
    uv run ruff format
    uv run ruff check
    ```

**Library Installation:**

Install the library:
```sh
uv pip install fabric-cicd
```
Install a specific version:
```sh
uv pip install fabric-cicd==0.1.33
```


