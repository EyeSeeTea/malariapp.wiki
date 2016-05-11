
[Diagram](Database#Diagram)

[Explanation](Database#Explanation)



# Diagram  

![DB Diagram](https://cloud.githubusercontent.com/assets/5302538/15196988/5d2e4d30-17cf-11e6-9ab4-e30ab92b9760.png)

[Open image](https://cloud.githubusercontent.com/assets/5302538/15196988/5d2e4d30-17cf-11e6-9ab4-e30ab92b9760.png)

# Explanation

## Tables
|Table|Description   |
|:-:|:-:|
|ServerMetadata|It is used to stored the server metadata like the server controlDataelements.|
|Media|This table stores the mediatype, the uri, and the related question.Only available in QApp.|
|Score|This table stores the survey scores.|
|SurveySchedule|This table stores a optional comment and the previous date.|
|Survey|This table stores all the survey relations(tabgroup,orgunit,user,creation date, upload date, schedule date and status(The survey status can be -1 Planned, 0 in progress, 1 completed or 2 sent).|
|OrgUnit|This table stores the organisation units, one organisation unit can be parent of other organisation unit, and the organisation units have a related org Unit Level.|
|OrgUnitLevel|This table stores the org unit level id and name.|
|OrgUnitProgramRelation|This table stores the relations between organisation units and programs, and its productivity.|
|Program|This table stores the program uid and the program name.|
|TabGroup|This table stores the tabgroups(One tabgroup is a group of tabs), and its related program.|
|Tab|This table stores the name, order pos, type, and related tabgroup.|
|Header|This table stores header, short_name, name, order pos, and the related tab.|
|Question|This table stores the questions, the order form_name used to display the question, the order_pos to know the order position for each tab, the related composite score, a possible question parent, the header, the answer, the output(it is the type of question), the row used in eds, the column used in eds, and the numerator and denominator used in the composite score calculation.|
|CompositeScore|This table stores the Composite Scores, the Composite Scores  can be parents, and they are used to group the questions and know the grouped questions scores.|
|Answer|This table stores the type of answers.|
|Value|This table stores the survey answered values, and save the related question, related survey, related option, and the uploaded date to know when the value was changed.|
|Option|This table stores the possible answer options. In QApp we can use the path column, and in Malaria Case Surveillance the id_option_attribute.|
|OptionAttributte|This table stores the option background color, only used in Malaria Case Surveillance.|
|User|This table stores the logged-in user.|
|QuestionOption|This table stores the related Question, the related Option, and the related Match.|
|QuestionRelation|This table stores the question relation operation for a related question, and is used to know if the match is a relation Parent/child or a match operation that change a option value.|
|Match|This table stores the match and the related QuestionRelation.|

## Match relation

