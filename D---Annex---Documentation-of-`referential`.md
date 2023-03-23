The `referential` is the central piece of the {SurveyDesigner}. `Questionnaires` are essentially generated out of this initial object

It includes the documentation of both indicators, linked questions and geographic referential.

For convenience, it suggested that `referential`  are managed as `.xlsx` file with different spreadsheet covering the different dimensions of the `referential` . Below is a description of each worksheet within the spreadsheet

## survey 
For the questions part, the referential will match the standard xlsform structure with additional column

 *  `type`
 *  `name`
 *  `label::Language ()`
 *  `hint::Language ()`
 *  `required`
 *  `required_message::Language ()`
 *  `constraint`
 *  `constraint_message::Language ()`
 *  `relevant`
 *  `appearance`
 *  `calculation`
 *  `repeat_count`
 *  `default`
 *  `read_only`
 *  `choice_filter`
 *  `media::image`
 *  `duration`
 *  `block`
 *  `sequence`
 *  `mode`
 *  `chapter`
 *  `subchapter`
 *  `labelReport`
 *  `hintReport`

# choices

 *  `list_name`
 *  `name`
 *  `label::Language ()`
 *  `order`
 *  `country`

# indicator

 *  `type`
 *  `name`
 *  `labelReport`
 *  `hintReport`
 *  `chapter`
 *  `subchapter`
 *  `calculation`
 *  `metadata`
 *  `link`

# indicator survey

 *  `name`
 *  `name_survey`

# indicator choices

 *  `name`
 *  `name_choices`


# indicator population

 *  `name`
 *  `name_population`

# indicator mode

 *  `name`
 *  `name_mode`
