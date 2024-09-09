A trigger script is a way to execute custom code on specific events in CareRight.  This allows the system to be customised to the needs of individual clients without modifying the core of the system.

Trigger scripts are written in JavaScript (ECMA 5), but they always execute server side and in a controlled sandbox with only a restricted interface with the rest of the system.

This page contains some examples based on real-world usage.

## General Tips

For troubleshooting trigger classes, bring up the web browser's console (eg in Firefox Control-Shift-K).  Your script can log to the console using code like:

```javascript
console.log(assessment)  // log entire assessment object
console.log('some text') // log a string
var x = 1
console.log(x)           // log the value of a variable
```

## Trigger Class - Assessment

There are a variety of triggers which can be used to write custom behaviour into assessments.

Trigger classes of this type have automatic access to an object named @assessment@, which includes the values of all fields on the assessment.

For example, assuming an assessment has a text element named "text1":

```javascript
// access its current value
var text1 = assessment.text1

// replace its current value
assessment.text1 = 'the new value'
```

### Assessment Trigger - Manual Script

This trigger is invoked manually by a user when editing an assessment instance.  It is attached to an assessment element called "Trigger Script".  This element is displayed to the user in their browser as a button.  Pressing the button causes a remote call to the CareRight server where the trigger class is executed.

This can be used for:
* Calculating a field based on other fields when it is too complicated for the expression language
* Fetching other data from the patient record and populating a field on the assessment

#### Examples

Example which sets the the value on a field to a default if it is blank:
```javascript
if (assessment.lodgement_ref === '') {
  assessment.lodgement_ref = 'ASA'
}
```

Example which uses builder helper class to work with money to generate a bill.
Errors are written back to an assessment element field which the user will be able to see.

```javascript
var client_fee        = builder.money.build(assessment.client_fee);
var discount          = builder.money.build(assessment.discount);
var copayment         = builder.money.build(assessment.copayment);
var excess            = builder.money.build(assessment.excess);
var max_discount      = builder.money.build(assessment.max_discount);
var health_fund_price = builder.money.build(assessment.health_fund_price);

if (discount.greater_than(max_discount)) {
  alert('Discount exceeds maximum allowed discount of $' + max_discount.as_string);
  assessment.add_error('discount', 'Discount exceeds maximum allowed discount of $' + max_discount.as_string);
  assessment.bill_status = 'ERROR';
else if (discount.negative) {
  alert('Discount can not be negative');
  assessment.add_error('discount', 'Discount can not be negative');
  assessment.bill_status = 'ERROR';
} else {
  // Final Fee payable by client
  assessment.final_fee = client_fee.subtract(discount).add(copayment).add(excess);
  // The amount to invoice to the health fund
  assessment.health_fund_final_price = health_fund_price.subtract(discount);
  assessment.bill_status = 'SUCCESS';
}
```

Example which launches a new instance of a different assessment (found using the assessment name 'FORM002').

```javascript
patient.add_assessment('FORM002', undefined, {performed_by_user: current_user})
```

### Assessment Trigger - Before Creation

This trigger is invoked when creating a new assessment instance, before the user is displayed the form

This can be used for:
* Pre-populating an assessment field with a calculated or other value.

Restrictions:
* This trigger cannot be used on an express form or a workflow assessment.

#### Examples

Example which loads the ARN and principal diagnosis of the patient's current admission and stores them on a summary text field.

```javascript
var admission = assessment.patient.current_admission

assessment.summary_line = ''
if (admission) {
  assessment.summary_line += 'Admission ' + admission.arn
  assessment.summary_line += '; '
  assessment.summary_line += 'Principal Diagnosis ' + admission.principal_diagnosis
} else {
  assessment.summary_line += 'Warning: This patient has no current admission!'
}
```

### Assessment Trigger - After Approval

This trigger is invoked after an assessment instance has been approved.

This can be used for:
* Making modifications to the patient record after approval
* Creating other objects in CareRight via the trigger script API
* Preventing the completion of an assessment by raising an error which is shown to the user

#### Examples

This script creates a new workflow instance when the assessment is approved, and copies 3 values into the workflow model.

```javascript
var patient = assessment.patient;
var workflow = patient.add_workflow_model('Create Contact Patient Post Hospital Visit workflow', 'Awaiting Contact');

if (workflow) {
    workflow.target_date_for_contact =  assessment.target_date_for_contact;
    workflow.admission_date =  assessment.admission_date;
    workflow.drg =  assessment.drg; 

    if (workflow.save()) {
      console.log('Success');
    } else {
      script.fatal('Workflow is invalid');
    }
}
else {
  script.fatal('Failed to create workflow');
}
```

This example checks if the patient is admitted if the assessment field @admission_status@ is "InHospital".  If not, an error is shown to the user and the assessment approval is rolled back.

This method can be used to apply complex validation which the base assessment builder can't do.

```javascript
// Check if the selected procedures require a hospital addmission
// if they do verify the patient is currently admitted
var services_require_admission = (assessment.admission_status == 'InHospital');
if (services_require_admission) {
  if (patient.is_admitted) {
    admission = patient.current_admission;
  } else {
    alert('Patient must be admitted to be able to invoice for the selected services');
    script.rollback;
  }
}
```

This example sends an SMS to the patient.  The location and SMS template are located in CareRight by name.

```javascript
var now = new Date;
var location = 'Clintel Clinic';
var msg_template = 'PATIENT_WELCOME';
var patient = assessment.current_assessment.patient;

patient.send_sms(location, msg_template, now);
```

## Trigger Class - Import

Import trigger scripts allow custom code to be executed as part of the Import subsystem.

These are only used when importing data into CareRight from an external system.

## Trigger Class - Patient

Patient trigger scripts allow custom code to be executed when a patient record is created.

These triggers have a predefined object @patient@ which allows access to the patient record.

## Patient Trigger - After Patient Creation

This example creates a task against a newly created patient record.  The parameter to @create_task@ is the code of a Task Type.

```javascript
var task = patient.create_task('BILLING')
task.note = 'Patient billing options are required'
task.location = 1

// create a followup to start tomorrow, due next week
task.start_date = builder.date.today().add_days(1)
task.due_date = task.start_date.add_days(6)

if (!task.save()) {
  script.fatal('save failed')
}
```