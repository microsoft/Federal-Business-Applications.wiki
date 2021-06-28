# This example is using Azure Blob Storage as an example.

## Overview
1) In Power Apps create a custom connector using Azure Rest API, in this case blob storage
2) Create a Power Automate create a Flow that will convert the response from the Custom Connector into a format that can be displayed in Power Apps Canvas App
3) From Power Apps Canvas App, call the Flow to display the response from the Rest API

## Security
* When doing this, careful thought should be put into security
* Azure Blob Storage - creating a SAS token and setting the appropriate permissions for the use case. [Creating Blob SAS token](https://docs.microsoft.com/en-us/rest/api/storageservices/create-account-sas?redirectedfrom=MSDN)
* Power Apps for custom connectors by default are limited to the creator but can have expanded. [Sharing Custom Connectors](https://docs.microsoft.com/en-us/connectors/custom-connectors/share)
* Power Automate Flows can be given permissions as well, typically permissions should be set to match permissions set on the Power App. [Sharing Power Automate Flows](https://docs.microsoft.com/en-us/power-automate/create-team-flows#:~:text=%20Share%20a%20flow%20%201%20Prerequisites.%20You,access%20Power%20Automate%20services%2C%20you%20should...%20See%20More.)

## Creating a Custom Connector that connects to Azure Blob Storage
1. [Create a SAS token](https://docs.microsoft.com/en-us/rest/api/storageservices/create-account-sas?redirectedfrom=MSDN)
2. Get the SAS URI should look like: `https://myaccount.blob.core.windows.net/?restype=service&comp=properties&sv=2019-02-02&ss=bf&srt=s&st=2019-08-01T22%3A18%3A26Z&se=2019-08-10T02%3A23%3A26Z&sr=b&sp=rw&sip=168.1.5.60-168.1.5.70&spr=https&sig=JBoQmAOAz7qROPEawv%2Bh0bn9ZIWe747N8NnhGQQPNxU%3D`
3. When entering the SAS URI into Custom Connector it UTF-8 encodes it. Yet the SAS URI is already UTF-8 encoded. So to work properly the `<some value>` part of `sig=<some value>` needs to be un-encoded, in this case `JBoQmAOAz7qROPEawv%2Bh0bn9ZIWe747N8NnhGQQPNxU%3D`
4. Use [UTF-8 Decoder](https://www.boxentriq.com/code-breaking/utf8-decoder) to decode the values that are `% + number + letter` pattern. 
5. Continuing with the same example the values to un-encode are `%2B` and `%3D` which become `+` and `=`
6. Resulting in `JBoQmAOAz7qROPEawv+h0bn9ZIWe747N8NnhGQQPNxU=` this is what needs to be entered into the connector.
7. When testing the connector you can validate that the SAS token is encoded back to the expected format. Note there maybe some values that do not need to be converted.
8. In the custom connector you want to make sure that the Azure Blob Storage URI is in the format documented for [Azure Blob Storage Rest API.](https://docs.microsoft.com/en-us/rest/api/storageservices/list-blobs) 
`Tip: You can use Postman to validate you have the calls right before entering them into Custom Connector.`
9. Here is an example for Get List Blobs: `https://myaccount.blob.core.windows.net/containername?restype=container&comp=list&sp=racwdl&st=2021-05-13T17:38:06Z&se=2022-06-02T01:38:06Z&spr=https&sv=2020-02-10&sr=c&sig=JBoQmAOAz7qROPEawv%2Bh0bn9ZIWe747N8NnhGQQPNxU%3D`

## Create Power Automate Flow
![End 2 End Flow](https://user-images.githubusercontent.com/29576756/123679238-48123e00-d815-11eb-8797-853943699a04.png)
1. Create a new Flow
2. Create a PowerApps trigger
3. Add the custom connector from above, search by the connectors name
4. Add a 'Compose' task
* name it 'Response Body - XML to JSON'
* click on 'Inputs'
* select 'Expression'
* enter `json(xml(outputs('GetBlobList').body))`
* ![Compose Task Example](https://user-images.githubusercontent.com/29576756/123679728-d5ee2900-d815-11eb-8609-599bf162866e.png)
5. Save the Flow and Run the Flow. In the run results go to the 'Response Body - XML to JSON' and copy the Raw Output of the 'Outputs'
6. Add 'Parse Json' task
* In Content select 'Outputs' from 'Response Body - XML to JSON'
* For the Schema click 'Generate from sample' paste in the Raw Output.
* ![Parse Json Example](https://user-images.githubusercontent.com/29576756/123680506-cae7c880-d816-11eb-8b10-d4a3ee8f1441.png)
7. Add 'Initialize Variable' task
* Give it a name
* Select 'Array' for the Type
* ![Initialize Variable Example](https://user-images.githubusercontent.com/29576756/123680671-fbc7fd80-d816-11eb-8398-a14b559d20c8.png)
8. Add 'Apply to each' task
* In the 'Select an output from previous steps' click and select expression 
* Enter `body('Parse_JSON')?['EnumerationResults']?['Blobs']?['Blob']`
* Click 'Add an Action' in the 'Apply to each' task
* Choose 'Append to array variable' task
* In the Name select the variable created in the previous step
* In the Value select Name from the Dynamic content from 'Parse Json'
* ![Apply to each Example](https://user-images.githubusercontent.com/29576756/123682143-9f65dd80-d818-11eb-9b07-1f5f2155b2f6.png)
9. Add a 'Response' task
* In the Body select the variable
* In the 'Response Body JSON Schema'
```
{
    "type": "array",
    "items": {
        "type": "string"
    }
}
```
* ![Response Task Example](https://user-images.githubusercontent.com/29576756/123690853-e527a380-d822-11eb-8677-6110caa06ca1.png)

## Call Power Automate Flow from Power Apps Canvas App
1. In a Canvas App create a Button
2. Configure the button to [call the Flow](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/using-logic-flows)
* OnSelect fx= ClearCollect(MyResults, MyFlow.Run())
* ![Calling a Flow Example](https://user-images.githubusercontent.com/29576756/123691380-8e6e9980-d823-11eb-9e75-d604012e39bb.png)
3. Create an empty Gallery
4. Set the Gallery Data Source to the collection MyResults used on the button.
4. Add a text Label to the Gallery
* ![Text Label in Gallery Example](https://user-images.githubusercontent.com/29576756/123695735-e956bf80-d828-11eb-9f3d-301bd5323110.png)

## Make the Blob name clickable to download file
1. Add a Label 'baseUrlLabel' and set its text to be the first half of the download blob url `https://myaccount.blob.core.windows.net/containername/`
2. Add a Label 'queryStringLabel' and set its text to be the last half of the blob url `?sp=racwdl&st=2021-05-13T17:38:06Z&se=2022-06-02T01:38:06Z&spr=https&sv=2020-02-10&sr=c&sig=JBoQmAOAz7qROPEawv%2Bh0bn9ZIWe747N8NnhGQQPNxU%3D`
3. Edit the Gallery Label's 'OnSelect' to be `Launch(baseUrlLabel.Text & ThisItem.Value & queryStringLabel.Text)`
4. You can change the properties of the Gallery Textbox to show as underlined and the text as blue to show as a hyperlink
* ![Clickable blob storage file download example](https://user-images.githubusercontent.com/29576756/123697091-80704700-d82a-11eb-840f-b6ca3cce3d18.png)




