h2. Create a contact

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$contact = new MoneybirdContact;
$contact->company_name = 'Company name';
$contact->firstname = 'First name';
$contact->lastname = 'Last name';
$contact->attention = 'For attention of John Doe';
$contact->address1 = 'Address line 1';
$contact->address2 = 'Address line 2';
$contact->zipcode = '1234AA';
$contact->city = 'Amsterdam';
$contact->country = 'Nederland';
$contact->email = 'moneybirdtest@mydomain.tld';
$contact->phone = '0612345678';
//
$contact = $mbapi->saveContact($contact);
echo 'Contact ID: '.$contact->id;
?>

h2. Edit a contact

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$contact = $mbapi->getContact(4741);
$contact->name = 'New name';
$contact = $mbapi->saveContact($contact);
// Or:
$contact->save();
?>

h2. Delete a contact 

_Note: this is only possible if the contact has no invoices_

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$contact = $mbapi->getContact(4741);
$mbapi->deleteContact($contact);
// Or:
$contact->delete();
?>

h2. Create an invoice

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$contact = $mbapi->getContact(4741);
//
$invoice = new MoneybirdInvoice;
$invoice->setContact($contact);
//
$lines = array();
$invoiceLine = new MoneybirdInvoiceLine($invoice);
$invoiceLine->description = 'Invoice line descr';
$invoiceLine->amount = 2;
$invoiceLine->price = 8.4;
$invoiceLine->tax = 0.19;
$lines[] = $invoiceLine;
// Repeat for more lines
//
$invoice->details = $lines;
$invoice->po_number = 'Reference';
//
$invoice = $mbapi->saveInvoice($invoice);
echo 'Invoice ID: '.$invoice->id;
?>

h2. Create an invoice

_Alternative_

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$contact = $mbapi->getContact(4741);
//
$invoice = new MoneybirdInvoice;
//
$lines = array();
$invoiceLine = new MoneybirdInvoiceLine($invoice);
$invoiceLine->description = 'Invoice line descr';
$invoiceLine->amount = 2;
$invoiceLine->price = 8.4;
$invoiceLine->tax = 0.19;
$lines[] = $invoiceLine;
// Repeat for more lines
//
$invoice->details = $lines;
//
$invoice = $mbapi->saveInvoice($invoice);
echo 'Invoice ID: '.$invoice->id;
?>

h2. Edit an invoice

_Note: only possible if the invoice has not been sent_

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$invoice = $mbapi->getInvoice(7577);
//
$invoiceLines = $invoice->details;
$invoiceLine = new MoneybirdInvoiceLine();
$invoiceLine->description = 'New invoice line descr';
$invoiceLine->amount = 5;
$invoiceLine->price = 8.4;
$invoiceLine->tax = 0.19;
$invoiceLines[] = $invoiceLine;
$invoice->details = $invoiceLines;
//
$mbapi->saveInvoice($invoice);
// Or:
$invoice->save();
?>

h2. Delete an invoice

_Note: only possible if the invoice has not been sent_

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$invoice = $mbapi->getInvoice(7577);
$mbapi->deleteInvoice($invoice);
// Or:
$invoice->delete();
?>

h2. Send an invoice

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$invoice = $mbapi->getInvoice(7577);
$sendInfo = new MoneybirdInvoiceSendInformation(
    'email',
    'email@mydomain.tld', // Optional
    'Message in e-mail'   // Optional
);
//
$mbapi->sendInvoice($sendInfo);
// Or:
$invoice->send($sendInfo);
?>

h2. Send a reminder

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$invoice = $mbapi->getInvoice(7577);
$sendInfo = new MoneybirdInvoiceSendInformation(
    'email',
    'email@mydomain.tld', // Optional
    'Message in e-mail'   // Optional
);
//
$mbapi->sendInvoiceReminder($sendInfo);
// Or:
$invoice->remind($sendInfo);
?>

h2. Register a payment

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$invoice = $mbapi->getInvoice(7577);
$payment = new MoneybirdInvoicePayment();
$payment->price = 10.94;
$payment->payment_method = 'bank_transfer';
$payment->payment_date = new DateTime();
//
$mbapi->registerInvoicePayment($payment);
// Or:
$invoice->registerPayment($payment);
?>

h2. Getting invoices using an advanced filter

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
//
$filter = new MoneybirdAdvancedInvoiceFilter(
    new DateTime('2011-06-23'),
    new DateTime('2011-06-23'),
    'open'
);
//
$invoices = $mbapi->getInvoices($filter);
foreach ($invoices as $invoice)
{
    echo $invoice->invoice_id.PHP_EOL;
}
?>

h2. Create a recurring template

bc. <?php
$mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
$recurringTemplate = new MoneybirdRecurringTemplate;
//
// The day in which the recurring template should be generated first (in future please)
$recurringTemplate->start_date = "2010-10-01";
// The id of the contact this recurring template belongs to
$recurringTemplate->contact_id = 1;
// Frequency type:
// weekly         = MoneybirdRecurringTemplate::FREQUENCY_WEEKLY
// monthly        = MoneybirdRecurringTemplate::FREQUENCY_MONTH
// quarterly      = MoneybirdRecurringTemplate::FREQUENCY_QUARTER
// half_yearly    = MoneybirdRecurringTemplate::FREQUENCY_6MONTHS
// yearly         = MoneybirdRecurringTemplate::FREQUENCY_YEAR
// each x days    = blank (no value)
$recurringTemplate->frequency_type = MoneybirdRecurringTemplate::FREQUENCY_WEEKLY;
// Frequency, if frequency type is blank, generate every 6 days:
$recurringTemplate->frequency = 6;
// Maximum number of occurences (e.g. invoice is generated 2 times)
$recurringTemplate->occurences = 2;
//
$lines = array();
$invoiceLine = new MoneybirdRecurringTemplateLine($recurringTemplate);
$invoiceLine->description = 'Invoice line descr';
$invoiceLine->amount = 2;
$invoiceLine->price = 8.4;
$invoiceLine->tax = 0.19;
$lines[] = $invoiceLine;
// Repeat for more lines
$recurringTemplate->details = $lines;
//
$recurringTemplate = $mbapi->saveRecurringTemplate($recurringTemplate);
?>

h2. Error handling

In case of an error, an exception will be thrown. All exceptions thrown by this library extend the MoneybirdException. For a list of exceptions, see Exceptions.php.

bc. <?php
try
{
    $mbapi = new MoneybirdApi('subdomain', 'email', 'pass');
    $invoice = $mbapi->getInvoice(1); // Unexisting invoice
}
catch (MoneybirdAuthorizationRequiredException $e)
{
    // Authorization failure!
}
catch (MoneybirdItemNotFoundException $e)
{
    // Invoice not found
}
?>

When the MoneybirdUnprocessableEntityException exception is thrown, an array of errors is available:

bc. <?php
print_r($mbapi->getErrorMessages());
?>