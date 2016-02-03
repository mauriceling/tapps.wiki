A TAPPS plugin is a Python module with the following rules:

1.	A plugin has to be a folder named in the following format: <plugin name>_<release number>, where <plugin name> has to be a single word in small caps and without underscore or hyphenation, and <release number> has to be an integer. For example, “generallinearmodel_1” is allowed while “General_Linear_Model_1” or “glm_1.0” or “GeneralLinearModel_1” are not allowed.
2.	There must be the following files within the plugin folder – (1) __init__.py, (2) manifest.py, and (3) main.py.
3.	Items in manifest.py must be filled in, as required.
4.	The main file, main.py, must contain 3 items – (1) instruction string (a multi-line string to explain to users how to fill in the parameters dictionary); (2) a dictionary called parameters; and (3) a function called main.
5.	The parameters dictionary must minimally contain the following key-value pairs – (1) plugin_name, which must correspond to the name of the plugin; (2) dataframe, for attaching a data frame as input to the plugin; and (3) results, for the plugin to attach a data frame as analysis output. The following key-value pairs are not mandatory but encouraged – (1) analysis_name, for user to give a short description of the analysis; (2) analytical_method, for the plugin to know which analysis function to execute is there is more than one analytical option; and (3) narrative, for user to give a long description of the analysis.
6.	The main function (1) must take only parameters dictionary as the only parameter, (2) use only information provided in parameters dictionary for execution in order to maintain encapsulation, (3) must return the analysis output as a data frame into results key of parameters dictionary, and (4) must return parameters dictionary at the end.
7.	The main function can call other functions or other modules.

A plugin template (https://github.com/mauriceling/tapps/tree/master/plugins/template_1), containing the essential boilerplate codes of a plugin has been provided. Plugin developers are encouraged to duplicate this folder as basic template for development.

The following code is a section of main file (main.py) from ‘summarize’ plugin (https://github.com/mauriceling/tapps/tree/master/ plugins/summarize_1):

`
instructions = '''
How to fill in parameters dictionary (p):
Standard instructions:
    p['analysis_name'] = <user given name of analysis in string>
    p['narrative'] = <user given description of analysis, if any>
    p['dataframe'] = <input dataframe object from session['MDF'].frames>
Instructions specific to this plugin:
    1. p['analytical_method'] takes in either 'by_series' (summarize by 
    series) or 'by_labels' (summarize by labels).'''

parameters = {'plugin_name': 'summarize',
              'analysis_name': None,
              'analytical_method': None,
              'dataframe': None,
              'results': None,
              'narrative': None}

def main(parameters):
    '''Entry function for the 'summarize' plugin.
    
    @param parameters: set of parameters, including data frame, which are 
    needed for the plugin to execute
    @type parameters: dictionary
    @return: parameters
    @rtype: dictionary'''
    # Step 1: Pull out needed items / data from parameters dictionary
    method = parameters['analytical_method']
    dataframe = parameters['dataframe']
    results = parameters['results']
    # END Step 1: Pull out needed items / data from parameters dictionary
    
    # Step 2: Perform plugin operations
    if method == 'by_series' or method == None:
        (statistics, labels) = summarize_series(dataframe)
        results.addData(statistics, labels)
    if method == 'by_labels':
        (data, series) = summarize_labels(dataframe)
        results.data = data
        results.label = data.keys()
        results.series_names = series
    # END Step 2: Perform plugin operations
    
    # Step 3: Load dataframe and results back into parameters dictionary
    parameters['dataframe'] = dataframe
    parameters['results'] = results
    # END Step 3: Load dataframe and results back into parameters dictionary
    return parameters

def summarize_series(dataframe):
    '''Function to statistical summaries of each series in the dataframe.'''
    labels = dataframe.data.keys()
    series = dataframe.series_names
    statistics = {'summation': [], 'arithmetic_mean': [],
                  'standard_deviation': [], 'maximum': [],
                  'minimum': [], 'median': [], 'count': []}
    for index in range(len(series)):
        sdata = [float(dataframe.data[label][index]) for label in labels]
        statistics['summation'].append(sum(sdata))            # 1. summation
        arithmetic_mean = float(sum(sdata)) / len(sdata)      # 2. arithmetic mean
        statistics['arithmetic_mean'].append(arithmetic_mean)
        index = int(len(sdata) / 2)                           # 3. median
        statistics['median'].append(sdata[index])
        sdata.sort()                                          # 4. maximum
        statistics['maximum'].append(sdata[-1])
        statistics['minimum'].append(sdata[0])                # 5. minimum
        statistics['count'].append(len(sdata))                # 6. count
        if len(sdata) < 30:                                   # 7. standard deviation
            s = float(sum([(x-arithmetic_mean)**2 for x in sdata])) / (len(sdata) - 1)
        else:
            s = float(sum([(x-arithmetic_mean)**2 for x in sdata])) / len(sdata)
        statistics['standard_deviation'].append((s**0.5))
    return (statistics, series)
 
def summarize_labels(dataframe):
    '''Function to statistical summaries of each label in the dataframe.'''
    series = ['arithmetic_mean', 'count', 'maximum', 'median', 'minimum', 
              'standard_deviation', 'summation']
    data = {}
    for label in dataframe.data.keys():
        sdata = [float(x) for x in dataframe.data[label]]
        temp = ['arithmetic_mean', 'count', 'maximum', 'median', 'minimum', 
                'standard_deviation', 'summation']
        temp[0] = float(sum(sdata)) / len(sdata)     # 1. arithmetic mean
        temp[1] = len(sdata)                         # 2. count
        sdata.sort()                                 # 3. maximum
        temp[2] = sdata[-1]
        temp[3] = sdata[int(len(sdata) / 2)]         # 4. median
        temp[4] = sdata[0]                           # 5. minimum
        if (len(sdata) < 30) and (len(sdata) > 1):   # 6. standard deviation
            s = float(sum([(x-temp[0])**2 for x in sdata])) / (len(sdata) - 1)
        elif len(sdata) == 1:
            s = 'NA'
        else:
            s = float(sum([(x-temp[0])**2 for x in sdata])) / len(sdata)
        temp[5] = s ** 0.5
        temp[6] = sum(sdata)                      # 7: summation
        data[label] = [x for x in temp]
    return (data, series)
`