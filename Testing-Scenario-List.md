# Feature: List

## Scenario: Tag Label

+  Given the main page

+  And one label is created already with "tagLabel"

+  And one note is created already with "tagNote" and "tagNote_content"

+  When I click the label "tagLabel"

+  And I check the note named "tagNote"

+  And I click the Tag button and click "tagLabel"

+  And wait until the message is shown for "2" seconds

+  And I click the label "tagLabel"

+  Then label name "tagLabel" is shown

+  And the note named "tagNote" and "tagNote_content" is shown

## Scenario: Untag Label

+  Given the main page

+  And one label is created already with "untagLabel"

+  And one note is created already with "untagNote" and "untagNote_content"

+  And one note named "untagNote" is already tagged in "untagLabel"

+  When I click the label "untagLabel"

+  And I check the note named "untagNote"

+  And I click the Untag button

+  And wait until the message is shown for "2" seconds

+  Then There would be no notes in label

## Scenario: Delete List

+  Given the main page

+  And one label is created already with "deleteList"

+  And three note is created already with "deleteListNote" and "deleteListNote_content"

+  When I click the label "deleteList"

+  And I check three notes named "deleteListNote"

+  When I click the Del List button

+  And wait until the message is shown for "2" seconds

+  Then There would be no notes in label