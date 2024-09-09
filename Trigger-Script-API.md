The CareRight trigger script system allows workflows to be attached to various objects in the system.  These scripts are written in Javascript and are *triggered* by specific events in the system.

Trigger scripts are attached to *triggerable classes*.  These classes represent objects in the system and may be of one of 4 types:
* Patient
* Admission
* Episode
* Other

Browse the [Generated Documentation](https://careright.github.io/trigger-classes/doc/).

## Script execution environment

Trigger scripts run in the context of a triggerable class instance.  These class instances will have various functions available to them and each class will have its methods described below.  The script execution environment also provides some built in function to aid in development and debugging of your scripts.

* `alert(message)`
  Display the given message to the user in an alert box

* `console.info(message)`
  Display the given message as an info level message in the javascript console

* `console.warn(message)`
  Display the given message as a warning level message in the javascript console

* `console.error(message)`
  Display the given message as an error level message in the javascript console

* `console.debug(message)`
  Display the given message as a debug level message in the javascript console

* `current_user`
  The `User` who caused the trigger script to fire

* `redirect(location, message)`
  Redirect the browser to the given location and optionally display the given message as a notice.
  The _location_ may be a string with the desired URL or a script object in which case the system will redirect to the page described by the object.
  For example:
  ```javascript
  redirect(this.patient)
  ```

## Admission class

See Admin > Data Model > Admission for specific details.

### Events

* Before Admission Creation
* After Admission Update
* Admission Validation
* Admission Cancelled
* Discharge Cancelled
* Discharge Confirmed

## AlertNotice class extends [[Trigger-script-api#Base class|Base class]]

This class represents an alert on a patient record that can be displayed in the header.  Usually you will use the functions `Patient.find_notice()` or `Patient.create_notice()` to instantiate these.

### Properties

* @start_date@ - date/time to start showing the notice
* @end_date@ - date/time to stop showing the notice
* @text@ - optional text describing this instance of the alert

### Examples

```javascript

// find an alert by type and create it otherwise
var notice = patient.find_notice('CODE')
if (!notice) {
  notice = patient.create_notice('CODE')
}

// set the end date to now to indicate the notice is finished
notice.end_date = new Date()

// save
if (!notice.save()) {
  script.fatal('Failed to save notice')
}
```

## Associate class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @professional_category_name@ - name of the professional category

* @professional_category@ - a [[Trigger-script-api#ProfessionalCategory class extends Base class|ProfessionalCategory class]] object

### Methods

* @is_specialist@ - @true@ if the category is a specialist

* @is_gp@ - @true@ if the category is a General Practitioner

## Base class

### Properties

* @class_name@ - the name of the class

* @is_new@ - @true@ if the record has not yet been saved to the database

* @["attribute"]@ - access the attributes of the object
  For example:
  ```javascript
  if(this.person['first_name'].toLowerCase() == 'dave') { 
  this.person.add_error('first_name', 'not allowed to be Dave'); 
  this.add_error('person', 'May not be called Dave');
}```
  *NOTE:* because of the way Javascript works it is also possible to access the attributes directly as follows:
  ```javascript
  if(this.person.first_name.toLowerCase() == 'dave') { 
  this.person.add_error('first_name', 'not allowed to be Dave'); 
  this.add_error('person', 'May not be called Dave');
}```


### Methods

* @add_error@(_attribute_, _message_) - add a validation error to the given attribute with the optional message

## BillingEvent class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @provider@

* @location@

* @service_location@

* @date@

* @item_codes@

* @service_type@

## Builder class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @date@() - returns a new DateBuilder

* @money@() - returns a new [[Trigger-script-api#Money class extends Decimal class|Money class]]

* @lookup@() - returns a new [[Trigger-script-api#Lookup class extends Base class|Lookup class]]

* @line_item_template@() - returns a new [[Trigger-script-api#LineItemTemplateBuilder class extends Base class|LineItemTemplateBuilder class]]

* @task@() - returns a new TaskBuilder

## Correspondence class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @status@ - the status of the piece of correspondence. Return value will one of the following:

> * @draft@ - draft correspondence

> * @confirmed@ - correspondence has been confirmed but not sent

> * @sent@ - correspondence has been sent

> * @read@ - correspondence has been read

> * @UNREAD@ - correspondence has yet to be read

> * @deleted@ - correspondence has been deleted

> * @Null@ - correspondence cannot be found

### Methods

* @mark@(flag) - returns the status of the correspondence record.

> * @flag@ - Flag is a associative array containing: 

> > * @flag@ - value set to 'read' or 'UNREAD' eg:
<pre>
{flag: 'read'}```

***NOTE: this object has not yet been saved to the database and will only be saved if the [[Trigger-script-api#Correspondence class extends Base class|Correspondence class]] object saves successfully.***

## CurrentAssessment class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @completed@ - the date this assessment was completed

* @date_approved@ - the date approved this assessment was approved

* @date_performed@ - the date this assessment was performed

* @is_archived@ - @true@ if this assessment has been archived

* @status@ - the status of the assessment

> * 0 - draft

> * 1 - approved

> * 2 - cancelled

> * 3 - ongoing

### Methods

* @perform@() - instructs the scripting context to request that the browser redirects to the page that will perform the assessment instance

## DateBuilder class extends [[Trigger-script-api#Base class|Base class]]

Builder class which returns a trigger wrapper Date class.

Be careful of the difference between a TriggerWrapper#Date and a javascript native Date.

A javascript date contains a time as well as a date.  A TriggerWrapper#Date only contains a year/month/day.

### Methods

* @build@(value) - creates a TriggerWrappers::Date object by converting value (a string or something which acts like a date)
* @today@() - returns today's date
* @from_js_date@() - extracts the date part of a javascript native Date object

## Decimal class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @as_string@ - String representation of the decimal 

* @as_integer@ - Integer representation of the decimal 
     
* @as_float - Float representation of the decimal  
     
* @add@(value) - adds value to decimal returning decimal + value

> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @subtract@(value) - subtracts value to decimal returning decimal - value

> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @multiply@(value) - multiplies value to decimal returning decimal * value

> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @divide@(value) - divides decimal by value returning decimal / value

> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @eql@(value) - returns @true@ if decimal is equal to value else @false@
      
> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @less_than@(value) - returns @true@ if decimal < value else @false@
      
> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object

* @greater_than@(value) - returns @true@ if decimal > value else @false@

> * @value@ - a decimal, integer or string value that can be converted to a [[Trigger-script-api#Decimal class extends Base class|Decimal class]] object
     
* @zero@ - returns @true@ if decimal is zero else @false@
 
* @nonzero@ - returns @true@ if decimal is non zero else @false@

* @negative@ - returns @true@ if decimal is < 0 else @false@

* @sign@ - Returns a positive value if decimal > 0, a negative value if decimal < 0, and a zero if decimal == 0
     
* @abs@ - Returns the absolute value of decimal

* @to_s@ - String representation the decimal class type and value

## Episode class extends [[Trigger-script-api#Base class|Base class]]

***NOTE: Stat Reporting has not been finalized. This section is currently in beta and not ready for public release***

### Properties

* @admission@ - the [[Trigger-script-api#Admission class extends Base class|Admission class]] object for this episode

* @admission_type@ - the type of episode generic code

* @admit_source@ - the admission source generic code

* @admitting_doctor_id@ - ????????? 

* @attending_doctor_id@ - ?????????

* @care_type@ - the care type generic code

* @date_entered@ - the start date of the episode 

* @discharge_status@ - the discharge status generic code 

* @election@ - the election generic code

* @encounter_number@ - the encounter number

* @episode_end@ - the end date of the episode

* @episode_identifier@ - ????????? 

* @interpreter_required@ - ?????????

* @mental_health_legal_status@ - ????????? 

* @minutes_of_operating_theatre_time@ - ?????????                   

* @non_certified_days_of_stay@ - ????????? 

* @number_of_days_of_hospital_in_the_home_care@ - ?????????  

* @palliative_care_status@ - ?????????

* @pas_episode_label@ - the PAS episode label

* @patient_class@ - the patient class generic code 

* @principle_diagnosis@ - ?????????

* @principle_diagnosis_condition_onset_flag@ - ?????????                    

* @principle_mbs_item_date@ - ?????????               

* @principle_mbs_item_number@ - ????????? 

* @reason@ - the reason for this episode 

* @referral_source@ - the referral type generic code                   

* @unplanned_theatre_visit_during_episode@ - ????????? 

* @vaed_accomodation_type@ - ????????? 

* @vaed_account_class@ - ?????????

* @vaed_care_type@ - ????????? 

* @vaed_program_identifier@ - ?????????                   

### Events

* New Admission Episode
* Episode Validation

## Finder class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @location@ - The location [[Trigger-script-api#Location class extends Base class|Location class]] object of the finder
* @letter_template@ - The letter template [[Trigger-script-api#Location class extends Base class|Location class]] object of the finder
* @quarantor@ - The guarantor [[Trigger-script-api#Location class extends Base class|Location class]] object of the finder
* @case@ - The case [[Trigger-script-api#Location class extends Base class|Location class]] object of the finder
* @provider@ - The provider [[Trigger-script-api#Location class extends Base class|Location class]] object of the finder

## Guarantor class extends [[Trigger-script-api#Base class|Base class]]

Used to create an array for [[Trigger-script-api#Patient class extends Person class|Patient class]].find_or_build_patient_account - @guarantor@

## GuarantorFinder class extends [[Trigger-script-api#Base class|Base class]]

Provides methods for finding a guarantor by id, code or name

### Methods

* @by_id@(id)
* @by_code@(code) - Find by code (note that guarantors will not necessarily have codes)
* @by_name@(name) - Find by name

```javascript

// all will return null if guarantor is not found
var medicare = finder.guarantor.by_code('MC')
var dva = finder.guarantor.by_code('DVA')
var bupa = finder.guarantor.by_name('BUPA Australia')
```

## HasPerson class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @person@ - returns [[Trigger-script-api#Person class extends Base class|Person class]] object

## Invoice class extends [[Trigger-script-api#Base class|Base class]]

Used as a return for [[Trigger-script-api#PatientAccount class extends Base class|PatientAccount class]].build_invoice

## Letter class extends [[Trigger-script-api#Base class|Base class]]

Represents a letter and its related correspondence records.  Currently the only way to create this class is via the @Patient.create_letter()@ helper.

### Attributes

* @body@ - HTML content of the letter text
* @description@ - Description of the letter
* @location@ - Location to attach to the letter and correspondence

### Methods

* @confirm()@ - Change the letter and correspondence status from DRAFT to CONFIRMED.  This schedules the related correspondences to be sent.
* @create_followup(start_date, due_date)@ - Creates a followup related to this letter.  It is not persisted until the letter is saved.  If start_date is missing, the current date is used.  If due_date is missing, not due date is set.

### Special Context

* All attributes must be set before save.
* Body and description will be populated by a letter template if one was used to create the letter.
* All attributes are read-only after calling @confirm()@

## LineItemTemplateBuilder class extends [[Trigger-script-api#Base class|Base class]]

Use a [[Trigger-script-api#Builder class extends Base class|Builder class]] to build a LineItemTemplate object.
Used to create an array for [[Trigger-script-api#PatientAccount class extends Base class|PatientAccount class]].build_invoice - @items@

### Methods

* @build@(item_source, defaults) - returns an array of associative arrays containing: 

> * @code@ - code - The item number code 

build from:

> * @item_source@ - the line item number can be found in F_ITEM.ITEM_NUMBER. This can be a string or an array of F_ITEM.ITEM_NUMBERs  

> * @defaults@ - Future development use

## Location class extends [[Trigger-script-api#Base class|Base class]]

Use a [[Trigger-script-api#LocationFinder class extends extends Base class |LocationFinder class]] to build a Location object in the correct context.

### Properties

* @address1@ - First line of address field

* @address2@ - Second line of address field

* @description@ - The Description of the Location

* @email_from@ - Location email address

* @name@ - Name of the Location

* @phone@ - Phone number of the Location

* @postcode@ - Postcode of the Location

* @sms_from@ - Location mobile number 

* @state@ - State of the Location

* @suburb@ - Suburb of the Location

* @vaed_campus_code@ - Victorian Admitted Episodes Dataset code for Location

* @vaed_campus_prefix@ - Victorian Admitted Episodes Dataset prefix for Location

### Methods

## LocationFinder class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @by_name@(name) - returns a [[Trigger-script-api#Location class extends Base class|Location class]] object or null build from:

> * @name@ - The name of the location

## Lookup class extends [[Trigger-script-api#Base class|Base class]]

Use a [[Trigger-script-api#Builder class extends Base class|Builder class]] to build a Lookup object.

### Methods

* @search@(query, empty_is_null) - returns a  object build from:

> * @query@ - associative arrays containing key value pairs of keys to search Lookup table with eg

<pre>
{key1: 1, price: '25', location: ''```

> * @empty_is_null@ - Treat any empty string query options as Null. Optional - default is @true@

## LookupBuilder class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @build@(name) - returns a [[Trigger-script-api#LookupInstance class extends Base class|LookupInstance class]] object build from:

> * @name@ - Description of the Lookup table to use

## LookupInstance class extends [[Trigger-script-api#Base class|Base class]]

Use a [[Trigger-script-api#LookupBuilder class extends Base class|LookupBuilder class]] to build a LookupInstance object.

### Properties

* @lookup_data_set_id@ - the @id@ of the lookup primary key

* @dynamic table fields@ - each of the keys and fields of lookup record.

### Methods

* @to_s@ - returns a a lookup value's class(description) attributes

* @[]=@ - Not yet implemented

## Money class extends [[Trigger-script-api#Decimal class extends Base class|Decimal class]]

Use a [[Trigger-script-api#Builder class extends Base class|Builder class]] to build a Money object.
Use a [[Trigger-script-api#MoneyBuilder class extends Base class |MoneyBuilder class]] to build a money object in the correct context.

## MoneyBuilder class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @build@(value) - returns a [[Trigger-script-api#Money extends Decimal class|Money class]] object build from:

> * @value@ - a decimal, integer or string value to be converted to a [[Trigger-script-api#Money extends Decimal class|Money class]] object

* zero - returns a [[Trigger-script-api#Money extends Decimal class|Money class]] object initialized to zero

## Patient class extends [[Trigger-script-api#Person class extends Base class|Person class]]

### Properties

* @current_admission@ - The patient's current [[Trigger-script-api#Admission class extends Base class|Admission class]] object

* @current_assessments@ - An array containing current [[Trigger-script-api#CurrentAssessment class extends Base class|CurrentAssessment class]] objects representing all the assessments attached to the patient record.

* @current_episode@ - The patient's current [[Trigger-script-api#Episode class extends Base class|Episode class]] object

* @location@ - The patient's current [[Trigger-script-api#Location class extends Base class|Location class]] object

* @person@ - The [[Trigger-script-api#Person class extends Base class|Person class]] object for this patient.  This contains things like the patient's first and last name and so on.

* @suggested_assessments@ - An array containing all suggested [[Trigger-script-api#Assessment class extends Base class|Assessment class]] objects attached to the patient

* @mrn@ - the MRN number of the patient. NOTE: Read only

* @crn@ - the CRN number of the patient. NOTE: Read only

### Methods

* @is_admitted@ - @true@ if patient is currently admitted

* @create_letter(options)@ - creates a Letter for this patient.

Options hash:
* @recipient@ (required)
** @'patient'@ will create a single correspondence records to send to the patient's postal or home address
** @'referral'@ will create a correspondence record for each active professional contact for this patient, except ones with correspondence status NC (No Copy)
* @letter_template@ (optional)
** A LetterTemplate object, or the ID or Code of a LetterTemplate
** If you do not pass a template to the constructor you MUST set the @description@ property before saving
* @location@ (optional)
** A Location object or the ID of a location
** If you do not pass a location to the constructor you MUST set the @location@ property before saving

Notes:
* If a letter template is provided, it must be approved and the right type (ie, patient letter / referral letter ticked)
* For the purposes of template expansion for referral letters, the recipient will be considered the professional contact with correspondence status OR (original)
* If a patient letter has no mailing list, or if a referral letter is for a patient with no professional contacts, then this method will return null.

See the Letter class for more information.

Example:
```javascript

// make a draft letter to the patient, append a rich text field from the assessment and create a followup due next week
var patient = assessment.current_assessment.patient
var letter = patient.create_letter({recipient: 'patient', letter_template: 'XXX'})
if (!letter) {
  script.fatal('Could not create patient letter')
}
letter.location = patient.location
letter.body = letter.body + assessment.text_field_abc
letter.create_followup(null, builder.date.today().add_days(7))
if (!letter.save()) {
  script.fatal('Could not save patient letter')
}

// make a draft letter to the patient's professional contacts, this time not from a template
var letter2 = patient.create_letter({recipient: 'referral', location: patient.location})
if (letter2) {
  letter2.description = 'My cool referral letter'
  letter2.body = '<p>Thank you for referring ' + patient.given_name + ' to our clinic.</p>'
  letter2.body = letter2.body + assessment.text_field_abc
  if (!letter2.save()) {
    script.fatal('Could not save referral letter')
  }
}
```

* @create_notice@(notice_code) - returns a new unsaved AlertNotice for this patient

* @find_notice@(notice_code) - returns an existing AlertNotice for this patient. Returns nil if no record exists.

* @line_items@(options) - finds any line items (not deleted or OB) on invoices attached to any of this patient's accounts.

Options object can contain:

> * from_date - Include only line items dated from this
> * to_date - Include only line items dated until this
> * medical_provider - Include only line items where the patient account belongs to this medical provider

* @sms_consent@ - @true@ if patient has given consent to send SMS messages.

* @send_sms@(location, message_type, date) - @true@ if SMS message successfully created. @false@ if SMS could not be created. Using:

> * @location@ - [[Trigger-script-api#Location class extends Base class|Location class]] or the @id@ of the Location - from locations table

> * @message_type@ - The code of the message type to send. Message type must exist in in a 'Patient SMS' category.

> * @date@ - The date to send the SMS message. Optional (default is current date) 

* @find_or_build_patient_account@(location, guarantor, associate) - @[[Trigger-script-api#Patient Account class extends Base class|Patient Account class]]@ if patient account could be found or created. @Null@ if error creating or finding account. Using:

> * @location@ - [[Trigger-script-api#Location class extends Base class|Location class]] or the @id@ of the Location - from locations table

> * @guarantor@ - [[Trigger-script-api#Guarantor class extends Base class|Guarantor class]] or the @ga_ref@ of the Guarantor - from F_GUARANTORS table

> * @associate@ - [[Trigger-script-api#Associate class extends Base class|Associate class]] or the @ass_numb@ of the associate - from F_ASSOCIATE table

* @has_active_referral@(associate) - @true@ if patient has a valid medical referral for the associate:

> * associate must be a [[Trigger-script-api#Associate class extends Base class|Associate class]] or the @ass_numb@ of the associate - from F_ASSOCIATE table

* @add_assessment@(_name_, _version_,_options_)
  Add the named assessment to the current patient object.  If no version is specified then the highest published and enabled version of the assessment is added to the patient.
  options is a javascript object of optional parameters. Currently the only parameter is @performed_by_user@ which takes a User object and will be set as the user to perform the assessment.
  *Returns:* the newly created [[Trigger-script-api/#CurrentAssessment-class-extends-Base-class|CurrentAssessment]] instance.  ***NOTE: this object has not yet been saved to the database and will only be saved if the [[Trigger-script-api#patient class extends Base class|patient class]] object saves successfully.***
Example code for @add_assessment@:

<pre>
// Allocate new assessment to staff member
// Get the Assessment 
var patient = assessment.current_assessment.patient;
var case_worker = assessment.case_worker.user;
  
if( patient ){
  
    console.log(patient);
    console.log(assessment);
  
    // Launch form 
     var result = patient.add_assessment( 'CM002' , undefined,  {performed_by_user: case_worker}   );
    // Return message of message_success or message_failure

 	if (result) {
 		//assessment.message  = "Success - Form regal-C001 added to Client Record";
          console.log("success");

 	} else {
   // Error Message
  	//assessment.message  = "Failed - Error Creating Form - please contact Regal support";
 	//script.fatal("Failed - Error Creating Form - please contact Regal support");
    console.log("failed to run add assessment - staff member "+case_worker);

	} // end else 2

}else {
  
  	//assessment.message_form = "Failed - Error Creating Form - Visit Type is Blank";
 	//script.fatal("Failed - Error Creating Form - Visit Type is Blank");
    console.log("failed - staff member is blank: "+case_worker);
  
}//end else ```

* @suggest_assessment@(_name_, _version_)
  Add the named assessment to the current patient object as a suggested assessment.  If no version is specified then the highest published and enabled version of the assessment is added to the patient.
  *Returns:* @true@ if the suggested assessment is added successfully. ***NOTE: this object has not yet been saved to the database and will only be saved if the [[Trigger-script-api#patient class extends Base class|patient class]] object saves successfully.***

* @add_workflow_model@(_name_, _state_,_version_)
  Add the named workflow to the current patient object in the specified state.  If no version is specified then the highest published and enabled version of the assessment is added to the patient.
  *Returns:* the newly created [[Trigger-script-api/#WorkflowModelInstance-class-extends-Base-class|WorkflowModelInstance]] instance.
  Example code for @add_workflow_model@:

<pre>
var patient = assessment.current_assessment.patient;
var result = patient.add_workflow( 'Onboarding' , 'new', undefined  )```

* @add_wait_list_item@(provider, appointment_type, priority, duration, preferred_booking, note, options)
  creates a waiting list appointment
  options is a javascript object of optional parameters. Currently the only parameter is @case@ which takes a Case object and will be set as the case attached to the appointment.
  *Returns:* the newly created current [[Trigger-script-api#Appointment class extends Base class]] object.

* @appointment_count@(options)
  options is a javascript object of optional parameters. 
  @condition@ must be of the type ['U', 'X', 'D','C', true, false]
> * @'U'@ - limit to appointment_status @Unconfirmed@
> * @'X'@ - limit to appointment_status @Cancelled@
> * @'D'@ - limit to appointment_status @Completed@
> * @'C'@ - limit to appointment_status @Confirmed@
> * @true@ -  limit to appointment_status @Unconfirmed@ or @Confirmed@
> * @false@ - limit to appointment_status @Cancelled@ or @Completed@
  @case@ will limit the count of appointments attached to the case option provided.
  *Returns:* the count of appointments patient has.

* @express_form(form_name)@ - Loads or creates an express form for a patient. This returns a [[Trigger-script-api#CurrentAssessment-class-extends-Base-class|CurrentAssessment]] object.

```javascript

var patient = assessment.current_assessment.patient

// load (or create) an form
var form = patient.express_form('FORMNAME')

// read values
var answer = form.instance.question;

// change answers
form.instance.question = 'new answer';

// if the form is saved, a new version will be created and the previous one will be archived
if (!form.save()) {
  script.fatal('could not save express form')
}
```

### Events

* Before Patient Validation: Triggered before a patient is validated.  This is a useful place to add in any default values to ensure validation will pass.
* Patient Validation
* Before Patient Creation
* Before Patient Update
* After Patient Update
* Patient Admitted
* Patient Discharged

## PatientAccount class extends [[Trigger-script-api#Base class|Base class]]

### Methods

* @build_invoice@(associate, service_location, items, options) - builds a invoice. If anything goes wrong null will be returned. Using:

> * [[Trigger-script-api#Associate class extends Base class|Associate class]] or the @ass_numb@ of the associate - from F_ASSOCIATE table

> * [[Trigger-script-api#ServiceLocation class extends Base class|ServiceLocation class]] or the @sl_ref@ of the service location - from F_SERV_LOCS table 

> * @items@ - an array of associative arrays containing:

> > * @code@ - The item number code - not optional

> > * @gl_code@ - a general ledger code - optional

> > * @price@ - the price of the item - optional. NOTE is this is not included then the price will be looked up depending on the patient account type and associate billing table

> * @options@ - optional. An associative array containing:

> > * @note@ - A note to attach to the invoice - optional

> > * @referral@ - optional. If referral is not supplied then default will be @auto@. Valid values are:

> > > * @none@ - A referral is not required

> > > * @required@ - A referral is required. If a valid referral is not required then method will return null

> > > * @auto@ - A referral will be attached if available

> > * @admission@ - [[Trigger-script-api#Admission class extends Base class|Admission class]] or the @id@ of the admission - from admissions table - optional

> > * @mpr@ - @true@ if multiple procedure rule should be applied to the invoice

<pre>
var patient = assessment.current_assessment.patient;
var associate = 1;
var guarantor = 12;
var location =  1;
var account = patient.find_or_build_patient_account(location,guarantor,associate);
var service_location = 2;
var items = new Array;
items.push({code: '33133', gl_code: '1', price: '44.75' });
items.push({code: '33100', gl_code: '2' });
var options = {referral: 'none', note: 'This is a test', mpr: true, admission: 6 };
var invoice = account.build_invoice(associate,service_location, items, options);```

* @def build_receipt@(location, transactions, options) - builds a receipt. If anything goes wrong null will be returned. Using:

> * @location@ - [[Trigger-script-api#Location class extends Base class|Location class]] or the @id@ of the Location - from locations table

> * transactions An array of associative arrays containing:

> > * @branch@ - Mandatory string must be a Prediction @Branch@ record if means is 'Q' or 'D' or 'X' - select PRE_VALUE from F_PREDICT where PRE_TYPE = 2

> > * @credit@ - [[Trigger-script-api#Money class extends Decimal class|Money class]] or a 2 decimal string

> > * @details@ - Mandatory string must be a Prediction @Bank@ record if means is 'Q' or 'D' or 'X' - select PRE_VALUE from F_PREDICT where PRE_TYPE = 1 

> > * @details@ - Mandatory string must be a Prediction @Card@ record if means is 'B' or 'E' or 'R' - select PRE_VALUE from F_PREDICT where PRE_TYPE = 3 

> > * @drawer@ - Optional string used only if means is 'Q' or 'D' or 'X'

> > * @means@ - Mandatory string matching:

> > > * 'C' = Cash

> > > * 'Q' = Cheque

> > > * 'B' = Credit Card (Manual)

> > > * 'E' = Eftpos (Savings A/C)

> > > * 'D' = Direct Deposit

> > > * 'T' = Transfer

> > > * 'X' = Cheque for External Payee

> > > * 'P' = BPAY

> > > * 'R' = Eftpos (Credit A/C)

> * @options@ - optional. An associative array containing:

> > * @gst_deposit@ - defaults to @false@

> > * @detail@ - A detail string title for Account enquiries  

> > * @note@ - A note string that is added to the receipt

<pre>
var patient = assessment.current_assessment.patient;
var associate = 1;
var guarantor = 12;
var location =  1;
var account = patient.find_or_build_patient_account(location,guarantor,associate);

transactions = new Array;
transactions.push({credit: '10', means: 'C'});
transactions.push({credit: '25', means: 'Q', details: 'Anz', branch: 'central', drawer: (patient.given_name+' '+patient.family_name)});
transactions.push({credit: '15', means: 'E', details: 'Visa'});

var options = {gst_deposit: false, detail: 'This is the detail', note: 'This is the note' };
var receipt = account.build_receipt(location, transactions, options);```

## Person class extends [[Trigger-script-api#Base class|Base class]]

***NOTE: Some Stat Reporting fields have not been finalized. These have been marked with ????????? until definitions are defined.***

### Properties

* @account_type@ - Default patient account type eg (Private, Pensioner, Veteran)

* @benefit_expiry@ - the expiry date for the benefit  

* @benefit_number@ - the benefit number 

* @benefit_type@ - the benefit type generic code 

* @clinical_email_consent@ - @true@ if the person has consented to receive clinical email  

* @clinical_sms_consent@ - @true@ if the person has consented to receive clinical sms messages  

* @country_of_birth@ - the birth country generic code 

* @crn@ - the crn

* @date_of_birth@ - the date of birth 

* @date_of_birth_accuracy_flag@ - ?????????  

* @date_of_death@ - the date of death	 

* @dva_card_type_code@ - the dva card type generic code 

* @dva_number@ - the dva number  

* @email@ - the email address  

* @ethnicity@ - the ethnicity generic code 

* @family_name@ - Surname of the patient  

* @first_name_alias@ - first name alias of the patient for medicare online 

* @gender@ - sex of the patient   

* @given_name@ - First name of the patient  

* @healthcare_fund_commenced@ - the date health cover started at 

* @healthcare_fund_cover@ - the health fund cover type generic code 

* @healthcare_fund_id@ - A Guarantor record - from F_GUARANTORS.ga_ref table   

* @healthcare_fund_irn@ - ?????????  

* @healthcare_fund_member_number@ - the health fund member number	 

* @healthcare_fund_notes@ - ????????? 

* @home_phone@ - the home phone  

* @indigenous_status@ - indigenous status   

* @last_name_alias@ - surname name alias of the patient for medicare online   

* @location@ - The location [[Trigger-script-api#Location class extends Base class|Location class]] object  

* @marital_status@ - the marital status generic code

* @marketing_email_consent@ - @true@ if the person has consented to receive marketing email  

* @marketing_sms_consent@ - @true@ if the person has consented to receive marketing sms messages  

* @medicare_concession_entitlement@ - ????????? 

* @medicare_expiry@ - the medicare expiry date 

* @medicare_irn@ - the medicare irn 

* @medicare_number@ - the medicare number 

* @medicare_suffix@ - ?????????   

* @middle_name@ - the middle name 

* @mobile_phone@ - the mobile phone number 

* @mrn@ - the mrn   

* @nationality@ - the nationality generic code

* @occupation@ - the occupation generic code  

* @pension_expiry@ - Pension card expiry date  

* @pension_number@ - Pension number

* @pension_status@ - @molpentype@ generic code 

* @place_of_death@ - @PlaceDeath@ generic code 

* @preferred_language@ - ?????????

* @religion@ - the religion generic code 

* @religious_visits@ - @true@ if the person requires religious visits

* @requires_interpreter@ - @true@ if the person requires an interpreter

* @second_language@ - the second language generic code 

* @title@ - the title generic code  

* @title_code@ - the title generic code

* @work_phone@ - the work phone number

## ProfessionalCategory class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @name@ - name of category

### Methods

* @is_specialist@ - @true@ if the category is a specialist

* @is_gp@ - @true@ if the category is a General Practitioner

## ProfessionalContact class extends [[Trigger-script-api#Base class|Base class]]

## Provider class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @associate@ - a billing provider [[Trigger-script-api#Associate class extends Base class|Associate class]]

## Referral class extends [[Trigger-script-api#Base class|Base class]]

## ServiceLocation class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @location@ - a location [[Trigger-script-api#Location class extends Base class|Location class]]

## SmsMessage class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @message@ - The message that has / will be sent

## StaffMember class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @user@ - a user record [[Trigger-script-api#User class extends Base class|User class]]
* @associate@ - *deprecated* use @medical_provider@
* @medical_provider@ - a medical provider record if the staff member has one
* @provider@ - The provider record of the staff member has one

## User class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @username@ - the login for the user
* @staff_member@ - The staff member record for the user.

### Methods

* @has_role@(_role_name_) - returns @true@ if the user has the named role

## Case class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @location@
* @patient@
* @provider@ 
* @category_name@
* @category_type@
* @current_events@
* @current_event@
* @:start@ - Read only attribute
* @:end@ - Read only attribute
* @:status@ - Read only attribute
* @:case_number@ - Read only attribute
* @:reference@
* @:provider@
* @:category_name@ - Read only attribute
* @:category_type@ - Read only attribute


### Methods

* @provider=@
* @open(start_date)@
* @close(end_date)@
* @hold@
* @cancel@
* @start_new_event(staff_member)@

* @appointment_count@(options)
  options is a javascript object of optional parameters. 
  @condition@ must be of the type ['U', 'X', 'D','C', true, false]
> * @'U'@ - limit to appointment_status @Unconfirmed@
> * @'X'@ - limit to appointment_status @Cancelled@
> * @'D'@ - limit to appointment_status @Completed@
> * @'C'@ - limit to appointment_status @Confirmed@
> * @true@ -  limit to appointment_status @Unconfirmed@ or @Confirmed@
> * @false@ - limit to appointment_status @Cancelled@ or @Completed@
  @case@ will limit the count of appointments attached to the case option provided.
  *Returns:* the count of appointments patient has.

@add_wait_list_item@(provider, appointment_type, priority, duration, preferred_booking, note, options)
  creates a waiting list appointment attached to this case
  *Returns:* the newly created current [[Trigger-script-api#Appointment class extends Base class]] object.

## Event class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @services@
* @start_date@ 
* @end_date@ 
* @deleted@ 
* @locked@
* @minutes@ - Read only attribute

### Methods

* @close@
* @create_general_service(opts)@
* @create_item_service(opts)@
* @create_dva_community_nursing_service(opts)@

## Service class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @serviceable@

### Methods

## Task class extends [[Trigger-script-api#Base class|Base class]] (added in CR 6.50.1)

Tasks can be created via the builder object, eg:

@var task = builder.task.build('TASK')@

or via an existing patient object, eg:

@var task = patient.create_task('TASK')@

In both cases the argument is the code of the task type to use, which must be enabled.

### Properties

* @author@ - User who created this object.  This defaults to the current user if the execution context provides one
* @completed_at@ - Timestamp the task is marked as completed
* @deleted_at@ - Timestamp the task was marked deleted
* @due_date@ - Due date of an associated followup
* @for_user@ - Use who is assigned this task
* @location@ - Location this tasks belongs to
* @note@ - Text note attached to the task
* @person@ - Patient or contact that this task relates to.  This must be set to a StaffMember or Patient class.  If you used @Patient#create_task@, this will already be set
* @read_at@ - Timestamp the task was marked as read
* @start_date@ - Start date of an associated followup
* @type_code@ - (read-only) code of the task's task type
* @type_name@ - (read-only) name of the task's task type

### Special Context

The task type controls which fields are required:
* If User Assignment is "required", then @for_user@ attribute is required
* If Location Assignment is "required", then @location@ attribute is required
* If Patient/Contact Assignment is "required" then @person@ attribute is required

If any of the assignment options are set to "None", then assignment to the wrapper class will be ignored.

If @start_date@ (and optionally @due_date@) is set, then a followup will be created in the system linked to the new task.

### Example

```javascript
var task = this.patient.create_task('BILLING')
task.note = 'remember to do some billing stuff'
task.location = this.patient.location

// create a followup to start tomorrow, due next week
task.start_date = builder.date.today().add_days(1)
task.due_date = task.start_date.add_days(6)

if (!task.save()) {
  script.fatal('save failed')
```

## WorkflowModelInstance class extends [[Trigger-script-api#Base class|Base class]]

### Properties

* @patient@ - The Patient linked to the WorkflowModelInstance
* @current_state@ - The current state of the WorkflowModelInstance as a String. Theses are defined on the trigger Class used to define the Workflow Model.
* @next_action@ - This is only available when a WorkflowModelInstance is transitioning from one state to another state. This is a String. This is *not* the state but the action as defined by the name of the State Transition on the Trigger Class for the Workflow Model. When avaliable this can be set to the name of a different State Transition as long as it is a valid transition for the @current_state@.

Each attribute added the the Trigger Class used the define the Workflow Model will be avaliable as a property of the WorkflowModelInstance.

### Special Context

if a trigger script is running in when a WorkflowModelInstance has relevance the global script variable of @workflow@ will be set to the instance.

Examples:
Set the Workflow Model attribute of @favorite_cake@ to "Chocolate" and save the change to the Workflow Model.
```javascript
workflow.favorite_cake = 'Chocolate';
workflow.save()
```

Set The workflow transition action based on the value of an assessment element. (This will only work when approving an Assessment used in a Workflow) 
```javascript
workflow.next_action = assessment.decision
```

*Notes:* When an assessment is approved the elements in the assessment with the same name and data type are written to the Workflow Model this will overwrite and previously set values. If you use a trigger script in a trigger button in an assessment then only modify Workflow Model attributes NOT included on the assessment or the changes will be over written. The Trigger Script executed on approval will already have the changes written from the assessment to the Workflow model so if you want to change a value you can and it will not be overwritten.