
# WebNotepad Documentation

## Javascript / AngularJS API

### Variables

$scope.formReadonly This checks the note view is read mode or edit mode

$scope.checkList This variable stores id list of checked note

$scope.updatedAt This variable stores and showing updatedAt value of current note

$scope.alertMsg This is string that shows uppermost bar. This is use for noticing something to user

$scope.notes Get all notes list from server and store it

$scope.notesNumber number of notes

$scope.labels // store information of label

$scope.curNoteId // id of current showing note

$scope.subject // subject of ../

$scope.content // content of ...

$scope.editMode // signal bit for telling note view is editmode or createmode

$scope.showingNotes // note that showing at note list view

$scope.selectedLabel // id of selected label

$scope.selectedLabelName // name of selected label

$scope.changingLabelName // store name for change label name (temporary)

$scope.newLabelName // store name for new label name (temporary)

$scope.noteSearch // ng-model for noteSearch

$scope.somethingFiltered // flag noticing something is filtered or not

$scope.initFlag


### functions

function findLabelIndexById(label_id){

function findNoteIndexById(note_id){

function setShowNote(pSubject, pContent, pUpdatedAt, pNoteId){

function setShowLabel(pId,pName){

$scope.doParameter = function() {                     // Due to async, it is called twice

$scope.initParameter = function(note, label) {  // get parameter when refreshing the page

$scope.formChangeEdit = function() {

$scope.formChangeRead = function() {

$scope.searchingFilter = function() {    // when input some string in search input, check something is filtered or not

$scope.saveCurrentState = function(){

$scope.getCurrentState = function(){

$scope.pushHistory =  function(pLabel,pNote) {

$scope.checkNote = function(pNote) {  // when check the checkbox, add id of it to list

$scope.uncheckNote = function(idx) { // when it call once again, uncheck it

$scope.uncheckAll = function() {  // if label is changed, initialze list

$scope.makeShowingNotesEmpty = function() {

scope.getNotesFromLabel = function(label_eid) { // get notes from list with checking whether it need to be shown

$scope.changeLabel = function(pLabel) {  // chenage label when click the label

$scope.initLabel = function() {  // when 'All' label is clicked, show all notes

$scope.deleteLabel = function() {

$scope.newLabel = function() {

$scope.editLabel = function() {

$scope.tagLabel = function(pLabel) {

$scope.untagLabel = function() {

$scope.deleteNoteList = function() {

$scope.changeCreateMode = function() {

$scope.newNote = function() {

$scope.showNote = function(pNote) {

$scope.editNote = function() {

$scope.deleteNote = function(pNote) {