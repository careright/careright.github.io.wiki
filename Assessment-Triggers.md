<blockquote style="color: darkorange;">This article is part of the assessment builder guide. You will require administration access to view the pages mentioned in this article.</blockquote>

Custom behaviour can be attached to an assessment as follows:

1. Creating a Trigger Class of type *Assessment*. Admin > Trigger Classes > New, set Type to Assessment
2. Within the trigger class, create trigger scripts. The script is written in JavaScript and has access to the assessment instance and patient details
3. Publish the trigger class and activate the trigger scripts. 
4. Link the trigger class to your assessment in the assessment builder by clicking on the root node and ticking new class.

Assessment triggers will execute for the following assessment types:

* Normal Assessments
* Express Forms
* Event Assessments
* Workflow Assessments

Triggers do not execute for enquiry assessments.

## Assessment Triggers

Assessment triggers have the following variables pre-defined:
<table class="table-bordered" style="width: 100%;"><thead><tr><th style="width: 33.2958%;">Variable</th><th style="width: 33.2958%;">Model</th><th style="width: 33.3333%;">Description</th></tr></thead><tbody><tr><td style="width: 33.2958%;">assessment</td><td style="width: 33.2958%;">AssessmentInstance</td><td style="width: 33.3333%;">Object containing values entered on assessment elements</td></tr><tr><td>assessment.patient</td><td>Patient</td><td>Object containing patient data and various methods for manipulating data in CareRight</td></tr></tbody></table><p>For details on methods available on these model, in CareRight refer to Admin &gt; Data Model and filter by the desired model.</p>


### Manual Script

<p>This trigger is invoked when the user manually presses a button that is added to an assessment using the "trigger_script" assessment element type. &nbsp;In builder, you must define the specific Manual Script that is attached to the button.</p><p>It is typically used to perform complex calculations that cannot be expressed using the assessment builder's expression language.</p>


### Before Creation

This trigger is invoked when an assessment instance is created. This is when a user clicks "New Assessment" > "Perform" or "New Assessment" > "Create Current Assessment". 
This trigger will only execute once per instance.
This is typically used to pre-populate fields once.

### Before Edit

This trigger is invoked when an assessment edit screen is shown. This is both when an instance is being performed immediately, and also any time a draft is continued.

This is typically used to pre-populate fields, where the pre-population should be repeated if a draft is being edited.

### Before Save

This trigger is invoked when an assessment instance is saved. &nbsp;This is both when being saved as a draft and when being saved as approved.
This is typically used for custom validation.

#### Example

```javascript
// each of the following examples will prevent the form being saved, even as a draft

// validate a text field has a specific value, error is placed on a specific field
if (assessment.textfield1 !== 'OK') {
  assessment.add_error('textfield1', 'must have the value OK')
}

// validate across fields, and place an error at the top of the screen</span></code>
if (assessment.textfield2 !== assessment.textfield3) {
  assessment.add_error('Textfield 2 and Textfield 3 must have the same value')
}

// the following will abort the script and prevent save immediately, the rest of the script will not execute
if (assessment.textfield4 !== 'OK') {
  script.fatal('Textfield 4 must have the value OK')
}
```


<h3>After Approval</h3>

<p>This trigger is invoked after as assessment is approved.</p><p>This is typically used to perform additional changes in CareRight, for example:</p>

<ul><li>Creating drafts of additional assessments</li><li>Creation of tasks</li><li>Create or modify accounts, or create invoices</li><li>Creation or update of <span class="ko-glossary-term" data-toggle="popover" data-content="Events allow you to track time and services delivered" data-original-title="" title="">events</span></li></ul><p>Note that you can perform validation and add errors in this trigger, and if there are any errors the approval is rolled back. &nbsp;However these kinds of actions should be placed into "Before Save".</p>

<h3>Submitted for Approval</h3>
<p>This trigger is invoked after as assessment is submitted for approval. You can perform validation and add error in this trigger . If there are any errors the submission for approval will roll back.</p>
<p>This is typically used to perform additional changes in CareRight, for example:</p><ul><li>Creation of tasks</li><li>Creation or update of events</li></ul>