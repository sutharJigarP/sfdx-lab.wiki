# Document AI in Salesforce

## What is Document AI?

Salesforce Document AI is a native Intelligent Document Processing (IDP) capability. It converts unstructured and semi-structured documents, such as PDFs, scans, images and handwritten text, into structured data.

Let's look at an example to see why this is useful.

Say you want to save your users form-filling time. You can let them upload a document, and Document AI extracts the useful data from it and pre-fills the form fields.

You define what you want to extract, such as `InvoiceNumber`, `DueDate` and `TotalAmount`, or any other important data. Document AI uses an LLM to read the document and returns those values.

## Which Document AI option this page covers

Document AI can be set up in more than one way. This page covers one:

**Document AI schema configuration without a source object and called through the API.**

- You define the schema yourself in the Document AI builder.
- It is not tied to a Data Cloud object (no unstructured data model).
- You call it from Apex with the saved configuration's name and a file Id.

## Prerequisites

- **Data Cloud provisioned.** Without it, you can't use the Document AI feature. The schema builder shows *"Couldn't find CDP tenant ID. Please enable CDP first."*

## Steps

### Create the schema

- Open the Document AI schema builder: App Launcher > Process Content > Document AI > New.
- Choose **Without Source Object**, then **Create Manually**.
- Define the fields you want to extract from the document.
- Click **Publish**.
- Enter a name for the configuration and click **Save**.

**Note:** You can give each field a prompt, and the LLM uses it when extracting the data. For example, "Always return the date in YYYY-MM-DD format."

### Set up the External Client App

- Follow this guide to create the External Client App for Document AI: https://developer.salesforce.com/docs/ai/loan-agent/guide/aes-create-external-client-app.html

### Create Apex class and the Named Credential

- Create an External Credential and a Named Credential that use the External Client App from the previous step.
  - Set the Named Credential URL to `https://<your-my-domain>.my.salesforce.com/services/data`.
  - Add the External Credential's principal to a permission set, and assign that permission set to the users who will run the code.
- Create the Apex class that calls the API. See the code here: https://github.com/sutharJigarP/sfdx-lab/blob/main/force-app/main/default/classes/DocumentAIExtractor.cls
- For more details on the API, see the [Document AI API reference](https://developer.salesforce.com/docs/data/connectapi/references/spec#tag/Document-AI).

### Call the Apex class from an LWC, Screen Flow or Agentforce

*Last updated: 2026-10-17*
