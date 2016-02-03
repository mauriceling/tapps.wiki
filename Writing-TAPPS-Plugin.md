A TAPPS plugin is a Python module with the following rules:

1. A plugin has to be a folder named in the following format: <plugin name>_<release number>, where <plugin name> has to be a single word in small caps and without underscore or hyphenation, and <release number> has to be an integer. For example, “generallinearmodel_1” is allowed while “General_Linear_Model_1” or “glm_1.0” or “GeneralLinearModel_1” are not allowed.
1. There must be the following files within the plugin folder – (1) `__init__.py`, (2) manifest.py, and (3) main.py.
1. Items in manifest.py must be filled in, as required.
1. The main file, main.py, must contain 3 items – (1) instruction string (a multi-line string to explain to users how to fill in the parameters dictionary); (2) a dictionary called parameters; and (3) a function called main.
1. The parameters dictionary must minimally contain the following key-value pairs – (1) plugin_name, which must correspond to the name of the plugin; (2) dataframe, for attaching a data frame as input to the plugin; and (3) results, for the plugin to attach a data frame as analysis output. The following key-value pairs are not mandatory but encouraged – (1) analysis_name, for user to give a short description of the analysis; (2) analytical_method, for the plugin to know which analysis function to execute is there is more than one analytical option; and (3) narrative, for user to give a long description of the analysis.
1. The main function (1) must take only parameters dictionary as the only parameter, (2) use only information provided in parameters dictionary for execution in order to maintain encapsulation, (3) must return the analysis output as a data frame into results key of parameters dictionary, and (4) must return parameters dictionary at the end.
1. The main function can call other functions or other modules.

A plugin template (https://github.com/mauriceling/tapps/tree/master/plugins/template_1), containing the essential boilerplate codes of a plugin has been provided. Plugin developers are encouraged to duplicate this folder as basic template for development.

