
## Arguments
<br/>The CMS function requires the following arguments:
<br/>
<br/>**DATAMAT**: a matrix data object
<br/>**myOUTCOME**: a string indicating the outcome label
<br/>**myPredictor**: a string indicating the predictor label
<br/>**myFIXCOV**: a vector of label names for fixed covariates such as confounding factors. Use NA, if you do not wish to include covariate.
<br/>**listCOVARIATES**: a vector of label names for candidate covariates (that would be assessed by CMS)
<br/>**myTEST**: NA (for future dev)
<br/>**optionStand**: a binary indicator, 1 (default) to standardize all variable (mandatory if variable are not standardized already), 0 otherwise
<br/>**optionImpute**: a binary indicator, 1 (default) to impute missing values in candidate covariate, 0 otherwise
<br/>**verbose**: a binary indicator, 1 to display additional output, 0 (the default) otherwise
<br/>
<br/>
## Parameters 
<br/>CMS includes a few hard coded parameters that have been set based on extensive simulations. We do not recommand changing these values
<br/>
<br/>**minTotSample**: minimum sample size with complete outcome and predictor data
<br/>**sigmaMax**: recommended value = 2
<br/>**dweight**: recommended value = 8
<br/>**Tmul**: recommended value = 0.05
<br/>
<br/>

## Input format
<br/>The primary input object (DATAMAT) should be a standard R matrix including numeric values, e.g.
<br/> 
<table>
<thead><tr>
<th></th> <th>G</th> <th>Y1</th>  <th>Y2</th>  <th>Y3</th>  <th>Y4</th>  <th>Y5</th>
</tr></thead>
<tbody>
<tr> <td>[,1]</td>  <td>2</td>  <td>0.598</td>  <td>-1.003</td> <td>1.533</td>  <td>-0.102</td> <td>0.704</td></tr>
<tr> <td>[,2]</td>  <td>0</td>  <td>0.098</td>  <td>NA</td>     <td>0.920</td>  <td>0.283</td>  <td>0.427</td></tr>
<tr> <td>[,3]</td>  <td>1</td>  <td>-1.542</td> <td>-0.949</td> <td>NA</td>     <td>-0.441</td> <td>NA</td></tr>
<tr> <td>[,4]</td>  <td>2</td>  <td>0.722</td>  <td>0.342</td>  <td>0.552</td>  <td>0.625</td>  <td>-0.017</td></tr>
</tbody>
</table>
<br/> The labels from that matrix (G, Y1, Y2, Y3,...) should be used to define the arguments defining the model considered (myOUTCOME, myPredictor, myFIXCOV, listCOVARIATES)
<br/> Missing values are allowed and should be coded using standard code (NA)
<br/>
<br/>

## Output format
<br/>The CMS function returns an array including the following parameters:
<br/>
<br/>**beta.MA**: regression coefficient from the standard linear regression, adjusting only for the confounding factors
<br/>**sd.MA**: the standard error of beta.MA
<br/>**pval.MA**: the p-value for beta.MA
<br/>**beta.MC**: regression coefficient from linear regression after adjusting for the confounding factors and covariates selected by CMS
<br/>**sd.MC**: the standard error of beta.MC
<br/>**pval.MC**: the p-value for beta.MC
<br/>**Yrsq**: the outcome variance explained by the covariates selected by CMS ()
<br/>**Ncov**: the number of covariates selected by CMS 
<br/>**Lcov**: a string that list the covariates selected by their index column in the input matrix, seprated by comma 
<br/>**pMUL**: the Manova p-vlaue for assocaition between all selected covariates and the predictor tested 
<br/>**PcutoffBias**: smallest p-value for marginal association between the predictor and the covariate selected
<br/>
<br/>


