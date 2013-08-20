## Introduction

The Rally REST API for .NET provides an intuitive interface to your Rally Data.  It supports querying items in addition to individual item creates, reads, updates and deletes.  It is compatible with any .NET 4.0 language (C#, VB.NET, F#, etc.)

[Download](https://github.com/RallyTools/RallyRestToolkitFor.NET/releases/download/v2.0/rally-rest-api.net-2.0.zip)

[Full API documentation](http://rallytools.github.io/RallyRestToolkitFor.NET/Index.html)

[Web Services API documentation](https://rally1.rallydev.com/slm/doc/webservice)

## Usage

Create a new project in Visual Studio and add a reference to the Rally.RestApi.dll library downloaded above:

![alt text](https://developer.help.rallydev.com/sites/default/files/multimedia/reference.PNG "Reference")

<p>Set your Project Target Framework to .NET Framework 4:

![alt text](https://developer.help.rallydev.com/sites/default/files/multimedia/vs-targetframework.png "vs-targetframework")

Instantiate a new [RallyRestApi](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_RallyRestApi.htm):

<p><font face =Courier, Courier New, monospace>RallyRestApi restApi = <font color=#0000FF>**new**</font> RallyRestApi(<font color=#0000FF>"myuser@company.com"</font>, <font color=0000FF>"password"</font>,

&nbsp;&nbsp;<font color=#0000FF>"https://rally1.rallydev.com"</font>, <font color=#0000FF>"1.40"</font>);
</font>

<p>The parameters for [RallyRestApi](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_RallyRestApi.htm) are as follows:

<table><tbody>
<tr>
<th>Parameter</th>
<th>Description</th>
<th>Example</th>
</tr>
<tr>
<td>userName*</td>
<td>The username to connect to Rally with.</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"myuser@company.com"</font></font></td>
</tr>
<tr>
<td>password*</td>
<td>The password to connect to Rally with.</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"password"</font></font></td>
</tr>
<tr>
<td>server</td>
<td>The Rally server to connect to.

Default is 
[https://rally1.rallydev.com](https://rally1.rallydev.com)

</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"https://rally1.rallydev.com"</font></font></td>
</tr>
<tr>
<td>WSAPI version</td>
<td>The Web Services API version to use.

Default is 1.24.</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"1.40"</font></font></td>
</tr>
</tbody></table>
 &nbsp; * = required parameter

## <a name=".NET-PublicMethods"></a>Public Methods

[RallyRestApi](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_RallyRestApi.htm) exposes the following public methods:

#### [Query](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Query_1_e7c29648.htm)
- Parameters: <code>[Request](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Request.htm) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Search Rally for items matching the specified query. Returns a <code>[QueryResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_QueryResult.htm)</code>object containing the results of the request.
- Example:

<code>

	// Build request
	Request request = new Request("defect"); 
	request.Fetch = new List<string>() {
		"Name","Description","FormattedID"};
	
	request.Query = new Query("Name", Query.Operator.Equals, "My Defect").And(new Query("State", Query.Operator.Equals, "Submitted"));

 	// Make request and process results 
	QueryResult queryResult = restApi.Query(request); 
	foreach (var result in queryResult.Results) { 
		string itemName = result["Name"];
	}

</code>

- Example Request for Portfolio Items:

<code>

	// Build Portfolio Item Request
	Request request = new Request("PortfolioItem/Initiative");
	request.Fetch = new List<string>() {
		"Name","Description","FormattedID"};

</code>

#### [GetByReference](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_GetByReference_2_f5a7332b.htm)
- Parameters: <code>string ref*, params string[] fetchFields</code>
- <div>&nbsp; * = required parameter</div>
- Description: Retrieve the Rally object represented by the specified ref. If fetchFields is specified those fields will be included in the returned object. Returns the resulting <code>[DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm)</code>.
- Example:

<code>

	DynamicJsonObject item = restApi.GetByReference("https://preview.rallydev.com/slm/webservice/1.40/defect/12345.js", "Name", "FormattedID");
	string itemName = item["Name"];

</code>

#### [GetByReference](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_GetByReference_3_f5cd4999.htm)
- Parameters: <code>string type*, long oid*, params string[] fetchFields</code>
- <div>&nbsp; * = required parameter</div>
- Description: Overload of GetByReference using type and object id instead of a reference. If fetchFields is specified those fields will be included in the returned object. Returns the resulting <code>[DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm)</code>.
- Example:

<code>

	DynamicJsonObject item = restApi.GetByReference("defect", 12345, "Name", "FormattedID");
	string itemName = item["Name"];
	string itemFormattedID = item["FormattedID"];

</code>

#### [Create](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Create_2_39c5ba29.htm)
- Parameters: <code>string reference*, string type*, [DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm) object*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Create an object of the specified type with the specified data in Rally. Returns a <code>[CreateResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_CreateResult.htm)</code> object with the results of the request.
- Example:

<code>

	String workspaceRef = "/workspace/12345678910"; DynamicJsonObject toCreate = new DynamicJsonObject();
	toCreate["Name"] = "My Defect";
	CreateResult createResult = restApi.Create(workspaceRef,"defect", toCreate);

</code>

#### [Update](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Update_2_39c5ba29.htm)
- Parameters: <code>string reference*, [DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm) data*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Update the specified item in Rally. Returns an <code>[OperationResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_OperationResult.htm)</code> object with the results of the request.
- Example:

<code>

	DynamicJsonObject toUpdate = new DynamicJsonObject(); 
	toUpdate["Description"] = "This is my defect."; 
	OperationResult updateResult = restApi.Update("https://preview.rallydev.com/slm/webservice/1.40/defect/12345.js", toUpdate);

</code>

#### [Update (Overloaded)](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Update_3_024c7b0f.htm)
- Parameters: <code>string type*, long oid*, [DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm) data*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Overload of Update using type and object id instead of a reference. Update the specified item in Rally. Returns an <code>[OperationResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_OperationResult.htm)</code> object with the results of the request.</td>

- Example:

<code>

	DynamicJsonObject toUpdate = new DynamicJsonObject();
	toUpdate["Description"] = "This is my defect.";
	OperationResult updateResult = restApi.Update("defect", 12345L, toUpdate);

</code>

#### [Delete](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Delete_1_bb3a7a4f.htm)
- Parameters: <code>string reference*, string reference*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Delete the specified object in Rally. Returns an <code>[OperationResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_OperationResult.htm)</code> object with the results of the request.</td>
</code> object with the results of the request.</td>

- Example:

<code>

	String workspaceRef="/workspace/12345678910";
	String objectRef="/defect/12345678912";
	OperationResult deleteResult = restApi.Delete(workspaceRef, objectRef);

</code>

#### [Delete (Overloaded)](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_Delete_2_a98329ad.htm)
- Parameters: <code>string reference*, string type*, long oid*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Overload of Delete using type and object id instead of a reference. Delete the specified object in Rally. Returns an <code>[OperationResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_OperationResult.htm)</code> object with the results of the request.</td>
</td>

- Example:

<code>

	String workspaceRef="/workspace/12345678910";
	Long objectID=12345678912L;
	String itemType="Defect";
	OperationResult deleteResult = restApi.Delete(workspaceRef, itemType objectID);

</code>

#### [GetAllowedAttributeValues](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_GetAllowedAttributeValues_2_f3570541.htm)
- Parameters: <code>string type*, string attribute*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Returns a <code>[DynamicJsonObject](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_DynamicJsonObject.htm)</code> containing the allowed values for the specified type and attribute.
- Example:

<code>

	DynamicJsonObject allowedValues = restApi.GetAllowedAttributeValues("defect", "severity");

</code>

#### [GetAttributesByType](https://docs.rallydev.com/restapinet/html/M_Rally_RestApi_RallyRestApi_GetAttributesByType_1_bb3a7a4f.htm)
- Parameters: <code>string typeName*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Returns a <code>[QueryResult](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_Response_QueryResult.htm)</code> object containing the attribute definitions for the specified type.
- Example:

<code>

	DynamicJsonObject allowedValues = restApi.GetAllowedAttributeValues("defect", "severity");

</code>

### <a name=".NET-Logging"></a>Logging

The Rally REST API for .NET provides the ability to log all requests and responses to aid in troubleshooting.

To enable this behavior simply configure one or more trace listeners at the Information level.

Below is an example App.config which will enable this:

<code>
>
	   {
		configuration:{
	        system:{
	            value:undefined,
	            diagnostics:{
	                trace:{
	                    autoflush:'true',
	                    indentsize:4,
	                    listeners:{
	                        add:{
								name:'requestResponseLogger",
								type="System.Diagnostics.TextWriterTraceListener',
								initializedata: 'RallyRestApi.log',
	                            filter:{
									type:'System.Diagnostics.EventTypeFilter',
	                                initializedata:'Information'
	                            }
	                        },
	                        remove:{
	                            name:'Default'
	                        }
	                    }
	                }
	            }
	        }
	    }
	}

</code>

### <a name=".NET-Example"></a>Example

The following code illustrates how to create, update, read, query and delete using the [RallyRestApi](https://docs.rallydev.com/restapinet/html/T_Rally_RestApi_RallyRestApi.htm) object.

<code>

	//Initialize the REST API
	RallyRestApi restApi = new RallyRestApi("username", "password", "https://rally1.rallydev.com", "1.40");

	//Create an item
	DynamicJsonObject toCreate = new DynamicJsonObject();
	toCreate["Name"] = "My Defect";
	CreateResult createResult = restApi.Create("defect", toCreate);

	//Update the item DynamicJsonObject toUpdate = new DynamicJsonObject();
	toUpdate["Description"] = "This is my defect.";
	OperationResult updateResult = restApi.Update(createResult.Reference, toUpdate);

	//Get the item
	DynamicJsonObject item = restApi.GetByReference(createResult.Reference, "Name");
	string name = item["Name"];

	//Query for items
	Request request = new Request("defect");
	request.Fetch = new List() {
			"Name",
			"Description",
			"FormattedID"
		};
		
	request.Query = new Query("Name", Query.Operator.Equals, "My Defect");
	QueryResult queryResult = restApi.Query(request);
	foreach(var result in queryResult.Results)
	{
	  //Process item
	  string formattedID = result["FormattedID"];
	}

	//Delete the item
	OperationResult deleteResult = restApi.Delete(createResult.Reference);


</code>