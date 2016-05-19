# Database Schema

![noteandlabel](https://cloud.githubusercontent.com/assets/8033896/15382237/269dd034-1dc3-11e6-8b14-3db946d42d9a.png)

# Javascript / AngularJS API

## Variables

| Variable Name | Description |Member|
|---------------|-------------|------|
|$scope.formReadonly|This variable checks the note view is read mode or edit mode|
|$scope.checkList|This variable stores id list of checked note|
|$scope.updatedAt|This variable stores and showing updatedAt value of current note|
|$scope.alertMsg|This is string that shows uppermost bar. This is use for noticing something to user|
|$scope.notes|Get all notes list from server and store it|subject, content, eid, updatedAt|
|$scope.notesNumber|store number of all notes|
|$scope.labels|store information of label|item, notes|
|$scope.curNoteId|id of current showing note|
|$scope.subject|subject of current showing note|
|$scope.content|content of current showing note|
|$scope.editMode|signal bit for telling note view is editmode or createmode|
|$scope.showingNotes|note that showing at note list view|subject, content, eid, updatedAt|
|$scope.selectedLabel|id of selected label|
|$scope.selectedLabelName|name of selected label|
|$scope.changingLabelName|store name for change label name (temporary)|
|$scope.newLabelName|store name for new label name (temporary)|
|$scope.noteSearch|ng-model for noteSearch|
|$scope.somethingFiltered|flag noticing something is filtered or not|
|$scope.initFlag|check and store state stack if false when page is shown first|
|$scope.*_save|save state data|

## functions

| Function Name | Parameter | Description |
|---------------|-----------|-------------|
|findLabelIndexById|label_id|find label index of $scope.labels that matches label_id|
|findNoteIndexById|note_id|find note index of $scope.notes that matches note_id|
|setShowNote|pSubject, pContent, pUpdatedAt, pNoteId|set values of showing notes. If null, not changed|
|setShowLabel|pId, pName|set values of showing label. If null, not changed|
|$scope.doParameter||get the first showing label and notes and show them. Due to async, it is called twice but no problem|
|$scope.initParameter|note, label|get parameter when refreshing the page|
|$scope.formChangeEdit| |change the note form to Edit mode|
|$scope.formChangeRead| |change the note form to Read mode|
|$scope.searchingFilter| |when input some string in $scope.noteSearch, check something is filtered or not|
|$scope.saveCurrentState| |save current state when click note or label|
|$scope.getCurrentState| |get the stored state when browser back button is triggered|
|$scope.pushHistory|pLabel,pNote|call saveCurrentState and change url|
|$scope.checkNote|pNote|when check the checkbox of a note, add id of it to list|
|$scope.uncheckNote|idx|when $scope.checkNote call once again, uncheck it|
|$scope.uncheckAll| |if label is changed, initialze list as []|
|$scope.makeShowingNotesEmpty| |make $scope.showingnote as []|
|scope.getNotesFromLabel|label_eid|store $scope.showingNotes from $scope.notes if it need to be shown|
|$scope.changeLabel|pLabel|change label when user click the label|
|$scope.initLabel| |When 'All' label is clicked, show all notes|
|$scope.deleteLabel| |delete label when triggered by user|
|$scope.newLabel| |add new label to $scope.labels when user creates it|
|$scope.editLabel| |edit label name|
|$scope.tagLabel|pLabel|tag pLabel to all notes in $scope.checkList|
|$scope.untagLabel| |untag label that is selected($scope.selectedLabel) to all notes in $scope.checkList|
|$scope.deleteNoteList| |delete every note in the $scope.checkList|
|$scope.changeCreateMode| |change the form to create mode|
|$scope.newNote| |make new note and return it with data|
|$scope.showNote|pNote|showing information of note in pNote. Give it to $scope.subject and other things.|
|$scope.editNote| |edit current showing note information|
|$scope.deleteNote|pNote|delete Note. If pNote is null, it deletes current showing note. Otherwise, it deletes pNote(from $scope.deleteNoteList)|