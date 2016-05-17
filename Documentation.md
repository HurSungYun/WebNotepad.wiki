# Database Schema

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
|findLabelIndexById|label_id|             |
|findNoteIndexById|note_id|             |
|setShowNote|pSubject, pContent, pUpdatedAt, pNoteId|             |
|setShowLabel|pId, pName| |
|$scope.doParameter||Due to async, it is called twice|
|$scope.initParameter|note, label|get parameter when refreshing the page|
|$scope.formChangeEdit| | |
|$scope.formChangeRead| | |
|$scope.searchingFilter| |when input some string in search input, check something is filtered or not|
|$scope.saveCurrentState| | |
|$scope.getCurrentState| | |
|$scope.pushHistory|pLabel,pNote| |
|$scope.checkNote|pNote|when check the checkbox, add id of it to list|
|$scope.uncheckNote|idx|when it call once again, uncheck it|
|$scope.uncheckAll| |if label is changed, initialze list|
|$scope.makeShowingNotesEmpty| | |
|scope.getNotesFromLabel|label_eid|get notes from list with checking whether it need to be shown|
|$scope.changeLabel|pLabel|chenage label when click the label|
|$scope.initLabel| |When 'All' label is clicked, show all notes|
|$scope.deleteLabel| | |
|$scope.newLabel| | |
|$scope.editLabel| | |
|$scope.tagLabel|pLabel| |
|$scope.untagLabel| | |
|$scope.deleteNoteList| | |
|$scope.changeCreateMode| | |
|$scope.newNote| | |
|$scope.showNote|pNote| |
|$scope.editNote| | |
|$scope.deleteNote|pNote| |