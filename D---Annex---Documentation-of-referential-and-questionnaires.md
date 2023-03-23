# referential 

The `referential` is the central piece of the {SurveyDesigner}. It includes the documentation of both indicators, linked questions and geographic referential. `Questionnaires` are essentially generated out of this initial object and includes one or more than one  `XlsForm`, i.e the definition of a form that can be used within multiple type of [data collection servers](https://xlsform.org/en/#tools-that-support-xlsforms)

For convenience, it suggested that `referential`  are managed as `.xlsx` file with different spreadsheet covering the different dimensions of the `referential` . 

There might be different series of distinct referential matching very different data collection context and/or region. For instance:
 * household survey
 * flow monitoring
 * key informant 
 * monitoring 



Once loaded, the referential should be searchable in a similar way than the [Question Bank](https://im.unhcr.org/qb/)

Below is a description of each worksheet within the spreadsheet. A link to an existing standard is included whenever possible.



## survey 
For the questions part, the referential will match the standard xlsform structure with additional column

 *  `type` [xlsform Ref](https://xlsform.org/en/#question-types)
 *  `name` [xlsform Ref](https://xlsform.org/en/#constraints)
 *  `label::Language ()` [xlsform Ref](https://xlsform.org/en/#constraints) - the suffix indicates the [language](https://xlsform.org/en/#multiple-language-support) and should comply with [language referential from Internet Assigned Numbers Authority (IANA) ](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) - this column can be repeated for as many language as needed
 *  `hint::Language ()` [xlsform Ref](https://xlsform.org/en/#hints) - the suffix indicates the [language](https://xlsform.org/en/#multiple-language-support) and should comply with [language referential from Internet Assigned Numbers Authority (IANA) ](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) - this column can be repeated for as many language as needed
 *  `required` [xlsform Ref](https://xlsform.org/en/#required)
 *  `required_message::Language ()`  [xlsform Ref](https://xlsform.org/en/#required-message) - the suffix indicates the [language](https://xlsform.org/en/#multiple-language-support) and should comply with [language referential from Internet Assigned Numbers Authority (IANA) ](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) - this column can be repeated for as many language as needed
 *  `constraint` [xlsform Ref](https://xlsform.org/en/#constraints)
 *  `constraint_message::Language ()` [xlsform Ref](https://xlsform.org/en/#constraints) - the suffix indicates the [language](https://xlsform.org/en/#multiple-language-support) and should comply with [language referential from Internet Assigned Numbers Authority (IANA) ](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) - this column can be repeated for as many language as needed
 *  `relevant` [xlsform Ref](https://xlsform.org/en/#skipping)
 *  `appearance` [xlsform Ref](https://xlsform.org/en/#appearance)
 *  `calculation` [xlsform Ref](https://xlsform.org/en/#calculation)
 *  `trigger` [xlsform Ref](https://xlsform.org/en/#trigger)
 *  `parameters` [xlsform Ref](https://xlsform.org/en/#randomize-choices)
 *  `repeat_count` [xlsform Ref](https://xlsform.org/en/#fixed-repeat-counts)
 *  `default` [xlsform Ref](https://xlsform.org/en/#default)
 *  `read_only` [xlsform Ref](https://xlsform.org/en/#read-only)
 *  `choice_filter` [xlsform Ref](https://xlsform.org/en/#cascading-selects)
 *  `media::image` [xlsform Ref](https://xlsform.org/en/#media)
 *  `contextualize`
 *  `contextualize_instruction`
 *  `duration`
 *  `block` This a way to note how different questions should remain grouped together - See also https://xlsform.org/en/#grouping-questions 
 *  `sequence`
 *  `mode`
 *  `chapter`
 *  `subchapter`
 *  `labelReport`
 *  `hintReport`

## choices

Note that the geographic referential is managed under choices - it can be filtered with the 2 columns `country`&  `admin1`
Also many reponses options should map established [classification](https://im.unhcr.org/qb/classifications)


 *  `list_name`
 *  `name`
 *  `label::Language ()`
 *  `order`
 *  `country`
 *  `admin1`
 *  `contextualize`
 *  `contextualize_instruction`

## indicator

cf [Question Bank](https://im.unhcr.org/qb/indicators)

 *  `type`
 *  `name`
 *  `block` This a way to note how different indicators should be consistently calculated together - it will ease quick selection of multiple indicators with one single instructions - for instance all indicators that linked to the same selected impact or outcome
 *  `labelReport` - This should be a short label for the indicators  - less than 80 char - will be used for reporting purpose so that it displays well in a chart 
 *  `hintReport` Can be used to provide a longer description of the indicators - as well as potential green, orange, red standard threshold value for the indicator when interpreting it.. 
 *  `chapter`
 *  `subchapter`
 *  `calculation`
 *  `unit`
 *  `mode_CAPI`
 *  `mode_CATI`
 *  `mode_CAWI`
 *  `metadata` indicates limitation for the indicator
 *  `link` provides a link to any established official documentation on the indicator

## indicator survey

 *  `name`
 *  `name_survey`

## indicator choices

 *  `name`
 *  `name_choices`

## indicator population

This table maps the relation one to many between one indicator and all the population group that the indicator can apply to.

 *  `name`
 *  `name_population`

## country language

This table maps the relation one to many between one country and all the languages that can be used in that country.

 *  `country`
 *  `language`


## indicator_dissagregation
This table maps the relation one to many between one indicator and all the potentially expected disaggregation variables (aka another indicator or a survey name) that the indicator can apply to.

 *  `name`
 *  `name_population`


# questionnaires

They represent an object with one or more than one fully compliant `xlsform objects`, created out of the referential.

All of the `xlsform objects` should be valid - Validation can be made using a dedicated python package [pyxform](https://github.com/XLSForm/pyxform)

Each single `xlsform objects` should at least the combination of data collection mode and wave - for instance CATI_wave1 , CAPI_wave1,  CAPI_wave2, etc.


In order to build the `questionaires` from the referential , the survey manager will need to set up a series of filters and include some additional information for contextualization: 


1. select which `referential` to use 

2. select target `population`  - This will filters what indicators can be calculated 

3. select multiple `indicators`  or indicators `block` - cf above definition of indicators

4. select one `country` - this will filters the choices options accordingly as well as the languages translation

5. select data collection `mode`  

6. indicate how many data collection `waves `can be organized  

7. Define the `settings` - see [xlsform Ref](https://xlsform.org/en/#settings-worksheet)

8. contextualize label if allowed
 
