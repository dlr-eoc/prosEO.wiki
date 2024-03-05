<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ProcessingOrder</td>
<td><p>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>actualCompletionTime</td>
<td>Instant</td>
<td><p>Date and time when the output product(s) was/were available for download from the (OD)PRIP (mandatory for ProcessingOrders created via the ODIP, once they are in state "COMPLETED"; "CompletedDate" in ODPRIP ICD)</p></td>
</tr>
<tr class="even">
<td id="123">dynamicProcessingParameters</td>
<td>Parameter</td>
<td><p>Processing option settings (for on-demand processing called "WorkflowOptions" in the ICD); these options will be passed to the data processors in the "Dynamic Processing Parameter" section of the Job Order file.</p>
<p>If derived from a WorkflowOptions object, then the "Type" value given in that object will be mapped to parameterType as follows (this mapping will be reversed when creating the Job Order file):</p>
"string" --&gt; "STRING"<br />
"number" --&gt; if parameterValue is a valid integer then "INTEGER" else "DOUBLE"<br />
"datenumber" --&gt; "INTEGER"</p></td>
</tr>
</tbody>
</table>
</tbody>
</table>