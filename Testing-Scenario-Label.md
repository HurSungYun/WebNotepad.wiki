# Feature: Label


## Scenario: Add Label

+  Given the main page

+  When I fill label name "addLabel" in form

+  And I click Add button

+  And wait until the message is shown for "2" seconds

+  Then I should see the message "label is created successfully"

+  And label name "addLabel" is shown

## Scenario: Rename Label

+  Given the main page

+  And one label is created already with "renameLabel"

+  When I click the label button

+  And I fill new label name "newname" in form

+  And I click Edit Label button

+  And wait until the message is shown for "2" seconds

+  Then I should see the message "label name is changed successfully"

+  And label name "newname" is shown

## Scenario: View Label

+  Given the main page

+  And one label is created already with "viewLabel"

+  When I click the label "viewLabel"

+  Then label name "viewLabel" is shown

## Scenario: Delete Label

+  Given the main page

+  And one label is created already with "deleteLabel"

+  When I click the label button

+  And I click Delete Label button

+  And wait until the message is shown for "2" seconds

+  Then I should see the message "label is deleted successfully"

+  And label name "All" is shown