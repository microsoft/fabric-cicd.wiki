The `fabric-cicd` package contains four modules:

1. **fabric_cicd:**
   * The main and all-encompassing module most notably contains the `fabric_workspace.py` and `publish.py` files among other files and modules.  
2. **_common:**
   * Contains various files that control different components used when running a deployment, including formatting, logging, API management, user input and file type validations, etc. 
3. **_items:**
   * Module in which a file exists per supported Fabric item type in `fabric-cicd`. Each file is named according to the item type defined which contains a wrapper publish function along with custom logic applicable for the defined item type. 
4. **_parameter:**
   * Contains the `_parameter.py` and `_utils.py` files responsible for the validation and load of the parameter YAML file as well as other parameterization-related features. 


**Interface:**

Deployment is broken down into two operation types – publishing Fabric items to a Fabric workspace and unpublishing Fabric items from a Fabric workspace. A deployment can be run in one of two ways using fabric-cicd:
1. **Legacy:** Requires explicit instantiation of the `FabricWorkspace` object and then calling either or both of the following functions-`publish_all_items()` and `unpublish_all_items()`- with the workspace object passed in as a required parameter. 
2. **Configuration Deployment:** Requires the creation and setting up of a configuration file (e.g., config.yml) and calling a single function-`deploy_with_config()`-with the path to the configuration file and optionally (but recommended) the target environment value.

