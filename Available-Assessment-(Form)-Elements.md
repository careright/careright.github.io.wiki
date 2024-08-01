<blockquote style="color: darkorange;">This article is part of the assessment builder guide. You will require administration access to view the pages mentioned in this article.</blockquote>

The following elements are available to build assessments (forms):

<table class="table-bordered" style="margin-left: calc(0%); width: 100%;"><thead><tr><th style="background-color: rgb(204, 204, 204); width: 16.7322%;"><p><span><strong>Element Name</strong></span></p>
</th><th style="background-color: rgb(204, 204, 204); width: 29.5276%;"><p><span><strong>Description</strong></span></p>
</th><th style="background-color: rgb(204, 204, 204); width: 53.7011%;"><p><span><strong>Element options / Comments / Examples</strong></span></p>
</th></tr>
</thead><tbody><tr><td style="width: 16.7322%;"><p><span>Group box</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1699ec161c9777599764/n/1553667736961.png" class="fr-fic fr-dii img-responsive"></span></p>
<p><br></p>
</td><td style="width: 29.5276%;"><p>Use a group box to place a set of logically related questions together</p>
</td><td style="width: 53.7011%;"><p>Position: order this appears in the assessment.</p>
<p>Title: The title will display at the top of the group as a header.</p>
<p>&nbsp;</p>
<p>Panel Style: Choose from the following:</p>
<p><span>•</span><span>Framed</span>: (Default) Render the group using "panel" styling with headers and borders. &nbsp;</p>
<p><span>•</span><span>Plain</span>: Render with no header or borders.</p>
<p><span>•</span><span>Information</span>: Render using "Panel" styling. Colour border and title light blue. Restrict width of panel to 500 pixels.</p>
<p><span>•</span><span>Warning</span>: Render using "Panel" styling. Colour border and title yellow. Restrict width of panel to 500 pixels.</p>
<p><span>•</span><span>Success</span>: Render using "Panel" styling. Colour border and title green. Restrict width of panel to 500 pixels.</p>
<p><span>•</span><span>Error</span>: Render using "Panel" styling. Colour border and title red. Restrict width of panel to 500 pixels.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Static text</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b16adad121caa540e4959/n/1553667756817.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The static text box displays text to the user, with a grey background. This is good for adding instructional text</p>
</td><td style="width: 53.7011%;"><br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Dynamic text</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b16cf6e121c1131645f71/n/1553667789964.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The dynamic text element allows the results of calculations to be displayed to the user. Any text placed between curly braces - { and } - is interpreted as a calculation result.</p>
<p>See <a href="/help/performing-calculations" name="Performing%20Calculations%20(Expression%20Language)" title="Performing Calculations (Expression Language)">calculations</a> for more details</p>
<p><strong>Note: This element requires javascript and a executes in your web browser. This means it will not be available in printed form.</strong></p>
</td><td style="width: 53.7011%;"><p>Example:</p>
<p>BMI = {BMI}</p>
<p>&nbsp;Will display "BMI = {BMI VARIABLE}"</p>
<p>HTML is allowed in this element, see <a href="/help/html-formatting" title="HTML Formatting">HTML Formatting</a>.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Show if</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b16eb6e121c1231645f6a/n/1553667819203.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The show_if element displays any elements it contains if it’s condition property evaluates to true. This can be useful to show or hide sections of an assessment based on answers to questions in the assessment.</p>
</td><td style="width: 53.7011%;"><p><span>Add a Condition</span></p>
<p>&nbsp;</p>
<p>Drag and drop the “show if” button onto the assessment definition Click on the heading and the condition builder will display on the right hand side.</p>
<p>&nbsp;</p>
<p>Select the question to which the condition will apply</p>
<p>&nbsp;</p>
<p>Two further fields display – most commonly you will choose “equals” in the next field and type in Yes in the last field.</p>
<p>&nbsp;</p>
<p>Then you need to drag and drop what you want to display &nbsp;into the show if box. e.g. a Text field or static text element</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Label</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b172b8e121c6b7eeab713/n/1553667882379.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>Displays a simple piece of text in the assessment. This is useful for a simple description of an element and as column headers in tables.</p>
</td><td style="width: 53.7011%;"><p>HTML is allowed in this element, see <a href="/help/html-formatting" title="HTML Formatting">HTML Formatting</a>.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Text field</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17568e121c7e7eeab715/n/1553667925705.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The text field element can contain small amounts of free text. It can be restricted in what types of values it may contain using the&nbsp;</span><span>assessment</span><span>&nbsp;property.&nbsp;</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Display format</span><span>: This allows you to control the number of decimal places a field displays. &nbsp;For 2 decimal places use the following code:&nbsp;</span><span>%0.2f</span></p>
<p><span>Size:&nbsp;</span><span>enter the number of characters for the field to accept</span></p>
<p><span>Required:</span><span>&nbsp;Yes makes the field mandatory for user to complete before approving the assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – &nbsp;that you don’t wish the user to alter.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>Format:</span><span>&nbsp;– It can be restricted in what types of values it may contain using the&nbsp;</span><span>format</span><span>&nbsp;property.</span></p>
<table><tbody><tr><td style="width: 5.0197%;"><p><span>Option</span></p>
</td><td style="width: 29.0354%;"><p><span>Meaning</span></p>
</td></tr>
<tr><td style="width: 5.0197%;"><p><span>any</span></p>
</td><td style="width: 29.0354%;"><p><span>Any type of data may be entered into the field</span></p>
</td></tr>
<tr><td style="width: 5.0197%;"><p><span>integer</span></p>
</td><td style="width: 29.0354%;"><p><span>Only whole numbers may be entered</span></p>
</td></tr>
<tr><td style="width: 5.0197%;"><p><span>number</span></p>
</td><td style="width: 29.0354%;"><p><span>Any number may be entered</span></p>
</td></tr>
</tbody></table><p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Text area</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17736e121c5831645f68/n/1553667954686.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The text_area element is used to enter large amounts of free text into an assessment. This is useful for things such as comments and notes.</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Columns:&nbsp;</span><span>enter the number of columns for the field to accept – this adjusts the width of the text area</span></p>
<p><span>Rows:&nbsp;</span><span>enter the number of rows for the field to accept – this adjusts the depth of the text area</span></p>
<p><span>Min Length - A mimimum required input. Not applicable for Rich Text</span></p>
<p><span>Max Length - A maximum allowed input. Not applicable for Rich Text</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
<p>&nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Image</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b178dec161c1f7b599731/n/1553667979953.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The image element allows an image to be embedded into an assessment. The image can either be referenced via an&nbsp;</span><span>URL</span><span>&nbsp;or uploaded directly into the system. Unless you control the server where the images are stored it is not recommended to use the&nbsp;</span><span>URL</span><span>&nbsp;property.</span></p>
</td><td style="width: 53.7011%;"><br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>Yes no</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17a6ad121cb1540e4956/n/1553668005979.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The yes_no element displays a pair of radio buttons pre-configured to answer “Yes or No” type questions.</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Description:</span><span>&nbsp;Enter the question required for yes/no</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Date picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17c88e121c827eeab71b/n/1553668039690.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The date_picker element allows a date and time to be embedded into an assessment.&nbsp;</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Size:</span><span>&nbsp;enter a number for preferred size – around 15 is minimum size to display full date</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;">Time picker</td><td style="width: 29.5276%;">The time_picker allows a time to be embedded into an assessment</td><td><p>Name:&nbsp;name given to the field by user</p>
<p>Position:&nbsp;position number in the list of elements</p>
<p>Title:&nbsp;Enter the field title to be displayed</p>
<p>Size: enter a number for preferred size</p>
<p>Required:&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</p>
<p>Read Only: Yes – indicates &nbsp;that you don’t wish the user to alter this field.</p>
<p>Show in reports:&nbsp;Yes – the default option – change to No if the item is not required for reports.</p>
<p>On change: allows advanced users to add code</p>
<br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>Hidden field</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17e4ec161c1f7b599733/n/1553668067618.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Hidden fields can contain data that you want to attach to an assessment that you do not necessarily want the users of the assessment to have access to directly. The hidden field element also assessments the basis of linking an assessment to a patient. If you have a field called&nbsp;</span><span>patient_id</span><span>&nbsp;it will be linked to the current patient when the assessment is initiated.</span></p>
<p><span>NB: All assessments for use in the&nbsp;</span><span>patient</span><span>&nbsp;record should have the hidden field patient_id</span></p>
</td><td style="width: 53.7011%;"><p><span>Size:</span><span>&nbsp;n/a</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>format</span></p>
<p><span>•</span><span>Any</span></p>
<p><span>•</span><span>Number</span></p>
<p><span>•</span><span>Integer</span></p>
<p><span>•</span><span>Date</span></p>
<p><span>•</span><span>Time</span></p>
<p><span>•</span><span>Timestamp</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Generic code</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b17f9ad121ca5540e4960/n/1553668089227.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The Generic Code button allows for the selection of items from any of the existing Generic Codes. &nbsp;These are the drop down lists that appear through CareRight. &nbsp;</span></p>
<p><span>You can create your own Generic Codes tables for use in assessments.&nbsp;</span></p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Table</span><span>: table name in Generic Codes</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
<p><span>&nbsp;</span></p>
<p>&nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Calculation</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b180bad121cb1540e495a/n/1553668106502.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The assessment system allows calculations to be performed based on the answers to the questions contained in the assessment.&nbsp;</span></p>
<p><span>Calculations do not display the value, you may use a Dynamic Text field to display the data.</span></p>
</td><td style="width: 53.7011%;"><p><span>See Performing Calculations for an example.</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Radio Group</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b181bec161c8d7d599722/n/1553668122320.png" class="fr-fic fr-dib img-responsive"></span><br></p>
<p>&nbsp;</p>
</td><td style="width: 29.5276%;"><p><span>The radio group element displays a set of mutually exclusive options and allows the user to choose&nbsp;</span><span>only one&nbsp;</span><span>of them. Each option can have a value applied if required which can then be used to calculate results.</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Select</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b18326e121c2131645fa9/n/1553668145440.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The select element enables the setup of a list of mutually exclusive options and allows the user to choose one of them.</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
<p>&nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Check Box</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1844ec161cfb7a59974d/n/1553668164278.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The check_box element allows presents the user with a “Tick the box” on the assessment.</span></p>
<p><span>Check box lists allow multiple selections.</span></p>
<p><span>You need to add a new check box item for every check box required</span></p>
<p><span>They are either&nbsp;</span><span>true&nbsp;</span><span>or</span><span>&nbsp;false</span></p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Description:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Suggest</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b185ead121c68520e4968/n/1553668189648.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The suggest element allows the results of an assessment to be used to suggest new assessments.</span></p>
<p>&nbsp;</p>
<p><span>A condition must be set which triggers the system to add the required assessment(s).</span></p>
<p>&nbsp;</p>
<p><span>This will fire on approval. &nbsp;</span></p>
<p>&nbsp;</p>
<p><span>The resulting assessment appears under the “suggested” tab.</span></p>
</td><td style="width: 53.7011%;"><p><span>Condition</span><span>:&nbsp;</span><span>Set the condition for which the Assessment &nbsp;</span></p>
<p>&nbsp;</p>
<p><span>Assessment</span><span>:&nbsp;</span><span>enter the code of the suggested assessment (latest version is used).&nbsp;</span><span>Use commas to add multiple assessments &nbsp;</span></p>
<p><span>OR</span></p>
<p><span>Plan item</span><span>:&nbsp;</span><span>no longer used.&nbsp;</span></p>
<p>&nbsp;</p>
<p><span>Extra care plan text</span><span>:&nbsp;</span><span>no longer used. &nbsp;&nbsp;</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Patient Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b188aad121caa540e4961/n/1553668233945.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Insertion of this item enables the user to select any patient in the database to display on the assessment. It uses the same search functions as elsewhere in the application.</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span><span class="ko-glossary-term" data-toggle="popover" data-content="Physical location of the practice." data-original-title="" title="">Location</span> Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b189b6e121c1431645f88/n/1553668250474.png" class="fr-fic fr-dib img-responsive"></span><br></p>
<p><span>&nbsp;</span></p>
</td><td style="width: 29.5276%;"><p><span>Inserting this item enables the user to select any location within the organisation to add to an assessment.</span></p>
<p><span>The search feature works the same as elsewhere in the application.</span></p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;Staff Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b18f36e121c5831645f6d/n/1553668338589.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Adding this item to an assessment enables the user to select a staff member of <span class="ko-glossary-term" data-toggle="popover" data-content="A provider (or medical provider) is a clinical, doctor, or similar individual.

They can have access to Statutory Reporting, Calendar Sessions, Cases, Secure Messaging" data-original-title="" title="">provider</span> from the system e.g. Doctor.</span></p>
<p><span>The search function works the same as elsewhere in the application.</span></p>
<p><span>&nbsp;</span></p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span><span>name given to the field by user</span></p>
<p><span>Position:</span><span>&nbsp;position number in the list of elements</span></p>
<p><span>Title:</span><span>&nbsp;Enter the field title to be displayed</span></p>
<p><span>Required:</span><span>&nbsp;Yes - makes the field mandatory for user to complete before approving an assessment.</span></p>
<p><span>Read Only:</span><span>&nbsp;Yes – indicates &nbsp;that you don’t wish the user to alter this field.</span></p>
<p><span>Show in reports:</span><span>&nbsp;Yes – the default option – change to No if the item is not required for reports.</span></p>
<p><span>On change:</span><span>&nbsp;allows advanced users to add code</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;Professional Contact Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b19066e121c1131645f81/n/1553668358196.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Adding this item to an assessment enables the user to select a Professional Contact from the system.</span></p>
</td><td style="width: 53.7011%;"><br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Table Layout</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1921ad121caa540e4967/n/1553668385104.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Tables provide the ability to display fields horizontally across the screen but care needs to be taken that too many fields are not placed across the page causing spill over off the screen.</span></p>
<p><span>Groups are used to represent a row in a table. Show if elements can also be used as a row in a table. Consideration needs to be given to any “show if” elements that may also be part of the row. &nbsp;</span></p>
<p><span>In general for average size fields, 3 -4 columns is the maximum that will reasonably fit on an average screen.</span></p>
<p><span>If questions or field headings are particularly long, reduce the number of columns accordingly.</span></p>
<p><span>WARNING: Tables are not recommended if you are building assessments for mobile devices and tablets as they will cause layout issues. &nbsp;</span></p>
</td><td style="width: 53.7011%;"><p>An example of how to lay out a table is found in the next section - Tables</p>
<p>&nbsp;</p>
<p><span>&nbsp;</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Trigger Script (button)</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1939ec161cfd7a599737/n/1553668408383.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>This element allows you to add a button into the form that fires a Trigger Script.</p>
<p>&nbsp;</p>
<p><span>Important information</span></p>
<p>When creating the associated trigger script, the following needs to be set for it to be available as a trigger script button:</p>
<p><span>•</span>The Trigger Script needs to be included under the assessment details &gt; trigger-able classes</p>
<p>In the Trigger Script Class Setup:</p>
<p><span>•</span>Trigger Class &gt; Type = Assessment</p>
<p><span>•</span>Trigger Script &gt; Trigger = Manual Script</p>
<p><span>•</span>Trigger Script &gt; State = User Initiated</p>
<p>&nbsp;</p>
<p>This is an advanced field and will require Clintel 's involvement to implement Trigger Scripts.</p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Button Caption:&nbsp;</span>the title that appears on the button</p>
<p><span>Trigger Action:</span> Set to manual for the user to initiate the script via clicking the button.</p>
<p><span>Script:&nbsp;</span>Choose the script that the button will fire. &nbsp;The criteria in "Important information" needs to be met for the trigger script to be selectable here. &nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Admission Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b194bad121ca6540e495b/n/1553668427293.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>Adding this item to an assessment enables the user to select an Admission from the system.</span></p>
</td><td style="width: 53.7011%;"><br></td></tr>
<tr><td style="width: 16.7322%;"><p><span><span class="ko-glossary-term" data-toggle="popover" data-content="A scheduled time between a Patient and Provider; with statuses (Booked, Cancelled, etc)" data-original-title="" title="">Appointment</span> Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1961ad121ca6540e495c/n/1553668448894.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>This element links an appointment to the form via a drop down box that appears in the form.</p>
<p>&nbsp;</p>
<p>If the appointment selected in the form is a "<span class="ko-glossary-term" data-toggle="popover" data-content="It is an appointment that is not attached to a patient, used to show an individual is Busy/Unavailable" data-original-title="" title="">Reservation</span>" (a reservation is a reserved appointment slot that is not yet linked to a patient) then upon Approval of the form, the reservation is converted into an appointment for the patient.</p>
<p>&nbsp;</p>
<p>As a result, this element should only be used in Patient Forms.</p>
<p>&nbsp;</p>
<p><span>Please Note - Hidden Field required:</span></p>
<p>This element requires a hidden field to represent the appointment id. If you are using multiple Appointment Pickers then you will need multiple hidden fields to represent each appointment id.</p>
<p><span>Using a Single Appointment Picker:</span></p>
<p>Hidden field element example name:</p>
<p><span>•</span> appointment_id</p>
<p><span>Multiple appointment Pickers</span>:</p>
<p>Hidden field element example names:</p>
<p><span>•</span> appointment_1_id</p>
<p><span>•</span> appointment_2_id</p>
<p><span>•</span> appointment_3_id</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>Element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>next to the field.</p>
<p><span>Appointment ID Field:&nbsp;</span> Select the hidden field that represents the appointment_id in your form</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Medicare <span class="ko-glossary-term" data-toggle="popover" data-content=" Online Patient Verification" data-original-title="" title="">OPV</span> (button)</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b19756e121c0732645f5a/n/1553668468828.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The &nbsp;Medicare OPV button allows you to perform an Online Patient Verification (OPV) on the patient from within a form.</p>
<p>&nbsp;</p>
<p>The OPV checked to see if the patient's medicare details are correct.</p>
<p>&nbsp;</p>
<p>After performing an OPV request any updates from Medicare can be applied to the form data.</p>
<p>&nbsp;</p>
<p>This element must be used in conjunction with the following Patient Field elements that reference:</p>
<p>&nbsp;</p>
<p><span>•</span>Given_name</p>
<p><span>•</span>Family_name</p>
<p><span>•</span>Date_of_birth</p>
<p><span>•</span>Medicare_Number</p>
<p><span>•</span>Medicare_IRN</p>
<p>and optionally</p>
<p><span>•</span>medication_concession_entitlement</p>
<p>&nbsp;</p>
<p>After performing an OPV or CEV request any updates from Medicare can be applied to the assessment data.</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>Element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Button Text:&nbsp;</span>text that displays on the OPV button in the form.</p>
<p><span>&nbsp;</span></p>
</td></tr>
<tr><td style="width: 16.7322%;">Medicare OEC</td><td style="width: 29.5276%;">An assessment control to perform an OEC.<br><br>This element must be used with the following patient field elements:<br><p>•Given_name</p>
<p>•Family_name</p>
<p>•Date_of_birth</p>
<p>Sex</p>
<p>Health Fund</p>
<p>Health Member Number</p>
<p>Health IRN</p>
<br>*&nbsp;</td><td>Tutorial: <a href="/help/assessments-perform-an-opv-and-oec" name="Assessments%20-%20Perform%20an%20OPV%20and%20OEC" title="Assessments - Perform an OPV and OEC">Assessments - Perform an OPV and OEC</a></td></tr>
<tr><td style="width: 16.7322%;"><p><span>Metric</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b19896e121c1f31645f86/n/1553668488949.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>This allows you to input and display Patient Measurements in an Assessment.</span></p>
</td><td style="width: 53.7011%;"><br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>Consent</span></p>
<p><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1a43ad121ca9540e4952/n/1553668674464.png" class="fr-fic fr-dib img-responsive"></p>
</td><td style="width: 29.5276%;"><p>This is used in conjunction with the <span class="ko-glossary-term" data-toggle="popover" data-content="Communication by means of letters or e-mail" data-original-title="" title="">Correspondence</span> element and show if the patient has consented to SMS or Email correspondence.</p>
<p>&nbsp;</p>
<p>This will require input from Clintel so please contact us if you wish to use this element.</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>Element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>next to the consent result.</p>
<p><span>Consent available message:&nbsp;</span>text that displays if the patient has given the appropriate consent</p>
<p><span>Consent not available message:&nbsp;</span>text that displays if the patient has <span>not</span> given the appropriate consent</p>
<p><span>Consent Type</span>: Select from:</p>
<p><span>•</span>Clinical SMS</p>
<p><span>•</span>Clinical Email</p>
<p><span>•</span>Marketing SMS</p>
<p><span>•</span>Marketing Email</p>
<p><span>Patient ID field</span>: &nbsp;Select the correct Patient_ID field from your form.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;Import data</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1a57ec161c9777599779/n/1553668695222.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The import_data element allows data entered on previous assessments to be copied into the current assessment.</span></p>
<p><span>The values will be copied from the most recently approved instance of the chosen assessment.</span></p>
<p><span>&nbsp;</span></p>
<p><span>&nbsp;</span></p>
</td><td style="width: 53.7011%;"><p>The <span>Assessment code</span> field contains the <span>assessment name</span> to copy values from and optionally the <span>Assessment version field</span> contains the minimum assessment version.</p>
<p>&nbsp;</p>
<p>If the Assessment version field is not specified then the latest approved assessment will be used.</p>
<p>&nbsp;</p>
<p>Each field to be imported must be defined here with the name of the <span>Source field</span> and the <span>Destination field</span> (NB: They can have the same name)</p>
<p>&nbsp;</p>
<p>The destination field should be the same element type as the source field e.g. if source is Yes/No then the destination should be Yes/No</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Patient Detail</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1a6ead121cb7550e4946/n/1553668717595.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>Inserting this item allows the user to automate insertion of patient details into the form including:-</p>
<p><span>•</span>Address - read only view - superseded by Address Field element</p>
<p><span>•&nbsp;</span><span class="ko-glossary-term" data-toggle="popover" data-content="Alerts are flags that let users know important information (usually clinical) relating to the patient." data-original-title="" title="">Alerts</span> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; • Diagnoses</p>
<p><span>•&nbsp;</span><span class="ko-glossary-term" data-toggle="popover" data-content="Allergies can also be attached to a patient so users know of any adverse reactions to drugs, food, animals, materials, etc." data-original-title="" title="">Allergies</span> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; • Phone</p>
<p><span>•&nbsp;</span>Notices &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;• Problems</p>
<p>• Cases&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;•&nbsp; Professional contacts</p>
<p>• Working Diagnoses &nbsp; &nbsp; &nbsp;* Relationships</p>
<p>Insertion of any of these items provide access to the active grids so items can be added to the client record via the assessment in real time. &nbsp; Once an assessment has been Approved, these items become read only in the assessment, ensuring they correctly reflect the client’s status at the date and time of the assessment.</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>Element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>above the grid - this can usually be left blank as the grids have titles already.</p>
<p><span>Patient Detail</span>: type of detail to add e.g. Alerts..</p>
<p><strong>Note: As of 6.84; Patient details are only populated on assessment creation</strong>. If you wish to refresh patient details, add a <strong>Before Edit</strong> Trigger Script or similar control to your assessment.</p>
<p><br></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Journal Log</span><br><span>(Clinical Notes)</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1a886e121c0732645f60/n/1553668743498.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The Journal log enables you to specify what assessment details are included in the Clinical Notes entry.</p>
<p>It operates in similar fashion to the Dynamic text fields.</p>
</td><td style="width: 53.7011%;"><p>Example:</p>
<p>Comments: {comments}</p>
<p>&nbsp;</p>
<p>This would add the text "Comments: " plus the contents of the field <span>comments</span>, as a progress notes entry upon approval.</p>
<p>See <a href="https://careright.knowledgeowl.com/help/assessments-capturing-rich-text-clinical-notes" name="" title="">Tutorial</a></p>
<p><br></p>
<p><br></p>
</td></tr>
<tr><td style="width: 16.7322%;">Clinical Note History</td><td style="width: 29.5276%;">Shows recent clinical notes<br></td><td><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/6240fec58f708e78317b2502/n/1648426702581.png" class="fr-fic fr-dib img-responsive"><br>Allows quick examination of previous clinical notes.<br></td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Correspondence</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1aa26e121c3631645f74/n/1553668768720.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>Allows generation of correspondence (SMS and Letters) in the form however this element needs to be used in conjunction with trigger scripts (it cannot be used alone).</p>
<p>&nbsp;</p>
<p>This will require input from Clintel so please contact us if you wish to use this element.</p>
</td><td style="width: 53.7011%;"><p><span>&nbsp;</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;Patient Field</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1ab5ad121ca7540e4963/n/1553668788307.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>Inserting this item allows the user to automate insertion of patient details including:</p>
<p><span>•</span><span class="ko-glossary-term" data-toggle="popover" data-content="Medical reference number" data-original-title="" title="">MRN</span></p>
<p><span>•</span>Given Name</p>
<p><span>•</span>Family Name</p>
<p><span>•</span>DOB</p>
<p><span>•</span>Gender</p>
<p><span>•</span>Mobile Phone (from Summary &gt; Contact Details section)</p>
<p><span>•</span>Work Phone (from Summary &gt; Contact Details section)</p>
<p><span>•</span>Plus many more</p>
<p>&nbsp;</p>
<p>These fields all appear on the patient summary screen.</p>
<p>&nbsp;</p>
<p>You can also include custom fields.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p><span>Name</span>: name given to the field by user</p>
<p><span>Position</span>: position number in the list of elements</p>
<p><span>Title</span>: Enter the field title to be displayed</p>
<p><span>Required:</span> Field is mandatory and form cannot be approved without it being filled in</p>
<p><span>Read Only</span>: Field is read only</p>
<p><span>Show in reports</span>: Yes – the default option – change to No if the field is not required for reports.</p>
<p><span>Source Field</span>: &nbsp;select which Patient field this element uses &nbsp;to e.g. MRN</p>
<p>&nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>File upload</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1ad5ec161c977759977b/n/1553668820974.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><br></p>
<p>The file upload button enables the user to upload any file type to an assessment &nbsp;e.g. PDF, word, zip, etc</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>above the Browse button</p>
<p><span>Show Preview:</span> show a thumbnail preview of the file</p>
<p><span>Show in Reports:&nbsp;</span>this field will appear in report if yes</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Prerequisite</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1aeb8e121c1010eab652/n/1553668843133.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>The prerequisite element allows the creation of an assessment instance to be dependent on another assessment being performed.</p>
<p>&nbsp;</p>
<p>TIP: If more than one pre-requisite assessment required modify custom message to prompt user about BOTH assessments.</p>
<p>&nbsp;</p>
<p>The default warning message will only warn for the first pre-requisite.</p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;"><p>The Assessment code field contains the assessment name required and optionally the Assessment version field contains the minimum assessment version.</p>
<p>&nbsp;</p>
<p>If the Assessment version field is not specified then any approved assessment will be used.</p>
<p>&nbsp;</p>
<p>The Message field contains an optional message to be displayed if the required assessment is not found.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span>Image Upload</span><br><span>Full Width Image Upload</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1afe8e121cb50feab65b/n/1553668862343.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p><span>The image upload button enables the user to upload a jpg image to an assessment&nbsp;</span></p>
<p><span>e.g an image of a wound&nbsp;</span></p>
<p>&nbsp;</p>
</td><td style="width: 53.7011%;">Deprecated (6.76): It is recommended new and existing Assessments use the <em>Full Width Image Upload</em> moving forward.</td></tr>
<tr><td style="width: 16.7322%;"><p><span>&nbsp;</span><span>Address Field</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1b116e121c1f31645f8c/n/1553668880465.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>Allows you to add a field to the form which updates the patient's address in CareRight.</p>
<p>The following source fields are available:</p>
<p><span>•</span>Address1</p>
<p><span>•</span>Address2</p>
<p><span>•</span>Suburb</p>
<p><span>•</span>Postcode</p>
<p><span>•</span>Phone</p>
<p><span>•</span>Fax</p>
<p><span>•</span>Email</p>
<p><span>•</span>Mobile</p>
<p><span>•</span>longitude</p>
<p><span>•</span>Latitude</p>
<p><span>•</span>State</p>
<p><span>•</span>Country Code</p>
<p><span>•</span>Clinical SMS Consent</p>
<p><span>•</span>Clinical Email Consent</p>
<p><span>•</span>Marketing SMS Consent</p>
<p><span>•</span>Marketing Email Consent</p>
<p>&nbsp;</p>
<p>These source fields will be linked to one of the different types of address in CareRight (set by your system administrator) - examples are:</p>
<p><span>•</span>Home</p>
<p><span>•</span>Postal</p>
<p><span>•</span>Work</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>on the left of the element</p>
<p><span>Show Preview:</span> show a thumbnail preview of the file</p>
<p><span>Show in Reports:&nbsp;</span>this field will appear in report if yes</p>
<p><span>Source Field</span>: The field you wish to include in the form e.g. Address1</p>
<p><span>Address Type</span>: The Address Type the source field is nested under. e.g. Home Address</p>
<p>&nbsp;</p>
<p><span>Use of this element:</span></p>
<p>When this element is used in a form, changes to the address field are only saved to the patient's address record when the form is approved. &nbsp;If the user saves and continues, the next time they open the form up again the changes will be lost and the value from the real time value from address record will be displayed.</p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><br></p>
<p><span>Lookup Picker</span></p>
<p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5c9b1b25ec161cfc7a599741/n/1553668900854.png" class="fr-fic fr-dib img-responsive"></span><br></p>
</td><td style="width: 29.5276%;"><p>This element displays a drop down box with values populated from a lookup table.</p>
<p>&nbsp;</p>
<p>This will require input from Clintel so please contact us if you wish to use this element.</p>
</td><td style="width: 53.7011%;"><p><span>Name:&nbsp;</span>Element name, must be unique within this form.</p>
<p><span>Position:&nbsp;</span>Position in the group of elements - 0 will appear first, 1 will appear second, etc</p>
<p><span>Title:&nbsp;</span>Title<span>&nbsp;</span>appears<span>&nbsp;</span>next to the field.</p>
<p><span>Lookup Field:&nbsp;</span> <span>contact Clintel</span></p>
<p><span>Lookup Table</span>: <span>contact Clintel</span></p>
<p><span>Lookup Key</span>: <span>contact Clintel</span></p>
</td></tr>
<tr><td style="width: 16.7322%;"><p><span><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5efd91916e121cd1208055a8/n/1593676177328.png" alt="http://cr.test.clintelsystems.com/assets/file_upload-4e74a20fb1eddaec84c1812d7679af32c72acc6c9018789c69fc591ef5da47c5.png" class="fr-fic fr-dii img-responsive">&nbsp;File Upload<br></span></p>
</td><td style="width: 29.5276%;"><p><span>The file upload button enables the user to upload any file type to an assessment &nbsp;e.g. PDF, word, zip, etc&nbsp;</span></p>
</td><td style="width: 53.7011%;"><p>&nbsp;</p>
</td></tr>
<tr><td style="width: 16.7322%;"><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/5efd91a6ad121ce13ade2d70/n/1593676198753.png" alt="http://cr.test.clintelsystems.com/assets/express_form-dfd3bb8ec040ed0d1d747cea1c79b512e5da6d54e10632f9deb492680ec37856.png" class="fr-fic fr-dii img-responsive">&nbsp;Express Form<br></td><td style="width: 29.5276%;">Creates a link to an existing express form for this patient.<br></td><td><p>This element will display either:</p>
<ul><li>The last completed express form of the type for the patient, or &nbsp;</li><li>If no form has exists, then a link to create and perform the express form. &nbsp;The latest published and enabled version will be used.</li></ul><p>Both links will open in a new window.</p>
<p>Once this assessment is approved, this element will display a link to<br>the last completed express form at the time of approval.</p>
</td></tr>
<tr><td style="width: 16.7322%;">Signature</td><td style="width: 29.5276%;">Creates the ability to capture a signature by drawing on screen, saves as an attachment</td><td>Demo: <a href="https://youtu.be/4G_56PTqOqI">https://youtu.be/4G_56PTqOqI</a><br></td></tr>
<tr><td style="width: 16.7322%;"><img src="//dyzz9obi78pm5.cloudfront.net/app/image/id/65b1cfee0744a13ddf5ee995/n/1706151919431.png" class="fr-fic fr-dib img-responsive fr-fil" style="width: 20%;">&nbsp;Drawable image</td><td style="width: 29.5276%;">A diagramming tools specifically designed for assessments. Users have the flexibility to incorporate any diagram relevant to the assessment, enabling clinicians and patients &nbsp;to pinpoint and indicate more accurately.<br></td><td><p>Name:&nbsp;element name, must be unique within this form.</p>
<p>Position: Position in the group of elements &nbsp;eg: 0 will appear first, 1 will appear second, and so on.</p>
<p>Title: Title appears on the left of the element</p>
<p>Extra CSS classes: Allows a user for extra CSS classes.</p>
<p>Image width: Add required width of an image.&nbsp;</p>
<p>Image height: Add required height of an image.</p>
<p>Pen Colour: Allows a user to set the pen colour for picture.</p>
<p>Background Image: Choose the picture you wish to upload. Once you added the picture click upload.</p>
<p>Show in Reports: this field will appear in report if yes.</p>
<p><br></p>
<br></td></tr>
</tbody></table>
