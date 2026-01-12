### fabric_cicd Module

**`FabricWorkspace` Class:**
  * The orchestration layer of `fabric-cicd`. It manages the deployment lifecycle – **Retrieval**, **Processing**, and **Deploying**
  * **Retrieval:** 
    * In this stage, the class retrieves the metadata of items and folders (repository and workspace), the parameters necessary for managing item deployment. 
    * The retrieved information is stored into separate dictionaries: `repository_items`, `deployed_items`, `repository_folders`, `deployed_folders`, and `environment_parameter`
  * **Processing:**
    * In this stage, the class processes item source control files in preparation for deployment via the Fabric REST APIs. This step is key to ensuring the item payload is valid for making a call to the item definition APIs
    * Various file processing can take place including custom file processing (defined per item type), replacement of logical Ids, replacement of parameterized values, and replacement of default workspace ids
    * Note: the only file that cannot be modified during processing is the `.platform` file to maintain item integrity
  * **Deploying:** 
    * In this stage, the Fabric Workspace Class performs publish/unpublish operation on each Fabric item through an API call which defines the actual deployment


**Deployment Operations:**

Deployment is coordinated through 2 kinds of operations: **publishing** and **unpublishing**. These operations are orchestrated by functions defined in `publish.py`. 

`publish.py` contains 3 user-facing functions:
 1. `publish_all_items()`
 2. `unpublish_all_orphan_items()`
 3. `deploy_with_config()` (a wrapper of the first 2 functions)

The specific order of Fabric item types during publish/unpublish is defined logically in the `publish_all_items()` and `unpublish_all_orphan_items()`, based on dependencies that exist between item types. 

**Item Dependency Management:**

Types of Dependencies:
1. Dependencies between item types, ex: Notebook dependent on Environment
2. Dependencies within item types, ex: Pipeline dependent on Pipeline

Dependency Management during Deployment:
 * Publish case: 
    * Item types published according to logical order of `publish_{itemtype-plural}()` functions called in `publish_all_items()`
    * Within item type, logic sits at item level (`publish_{itemtype-plural}()`) to sort specific items within the given type.
 * Unpublish case:
    * Item types unpublished according to ordered list defined in `unpublish_all_orphan_items()` (reverse order of the order set in `publish_all_items()`)
    * Within item type, sorting based on dependencies is also managed within the `unpublish_all_orphan_items()` function. 

**Constants:**

 * The constants file is where constants are centrally defined and used across various files including the `FabricWorkspace` and `Parameter` classes
 * The type of constants includes lists, regex patterns, dictionaries, strings
 * Users have the option to override a constant value for a deployment instance
 * The library version number is also defined in `constants.py`


**Changelog:**

 * The `changelog.md` file is a markdown file that contains the change updates per release
 * Specific emojis are used to categorize the specific change
 * Under the title which includes the release version and release date, the listed changes include a link to the associated GitHub issue


### _common Module

**API Management:**
  * `FabricEndpoint` class is the communication layer between fabric-cicd and Microsoft Fabric’s REST APIs
  * It handles HTTP requests to Fabric and manages authentication, retries, errors, and long-running operations automatically. Includes comprehensive logging. 
  * Authentication Management:
      * Use Azure Identity library to manage the actual authentication while Fabric Endpoint handles Azure AD token acquisition, token expiration, and token refresh.  
  * Resilience:
      * Fabric Endpoint includes retry logic, throttling handling, and error recovery.
  * Long-Running Operations:
      * Polls asynchronous operations until completion, specifically polling the location header URL with GET operation requests, checks the status (succeeded, failed, running) until completion. 
Comprehensive Logging – provides detailed debug information for troubleshooting by printing API requests and responses to the terminal and also adds API traces to an error log file that gets created during each deployment run. 
Flow – the FabricEndpoint object gets created within the Fabric Workspace class. The endpoint object then uses the passed in Azure Token Credential object (upn, spn, mi) to authenticate when running the APIs. 
Initialization – Stores the Azure Token Credential object (upn, spn, mi, etc.), immediately acquires an access token via _refresh_token() method, sets up the requests module, initializes the aad token – the actual Bearer token sent with API requests, aad token expiration – when the token expires (automatically refreshed), token credential – Azure credential object (from the azure-identity library). 
Invoke Method – core method of the class – the method that is called in FabricWorkspace and in other files whenever calling an API. The method invokes an API call/sends an HTTP request to the specified URL using the provided API method and body, if applicable. Accepts other optional parameters and kwargs.
-	Step 1: Request Loop – supports operations with multiple HTTP requests (LRO)
-	Step 2: Build Headers – header gets passed into API call which specifies the type of file content in the request body (usually JSON content, but option to set other forms). 
-	Step 3: Send Request – sends the HTTP request using the requests library. 
-	Step 4: Handle Response – different kinds of responses are handled based on the status code including LRO (regular and unique case), throttling, token expiration. Performs retries which use exponential backoff. 
-	Step 5: Return Standardized Response – returns a dictionary as the response with the header, body, and status code information which can be extracted. 
Token Management – Automatic token refresh (called within the invoke method) and uses helper function to decode the actual token to get token information including expiration, executing identity (upn, appid, oid). 
Response Handling – Various responses can be returned by the HTTP requests which require specific handling. 
-	Long-Running Operations (202): 
o	Without polling (special case) – parameter of invoke set to specifically not poll until completion but instead exit the request loop. 
o	With polling (default behavior) – polls until completion, uses the GET operation to check status. 
-	Throttling (429):
o	Does a retry up to 5 attempts, with exponential backoff to avoid overwhelming the API. 
-	Item Name Conflicts:
o	Does a retry up to 5 attempts, with exponential backoff.
-	Authorization Errors:
o	Raises an exception, resulting in deployment failure.


 