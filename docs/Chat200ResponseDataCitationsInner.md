# Chat200ResponseDataCitationsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **String** | Document that grounded the answer | 
**source** | Option<**String**> | Caller-supplied source id when present | [optional]
**snippet** | Option<**String**> | Evidence text when the tool returned it | [optional]
**image_id** | Option<**String**> | Document image the cited passage came from, read from the document text; set with imagePlace | [optional]
**image_place** | Option<**String**> | Where that image sits in the document, e.g. \"Slide 3\" | [optional]
**external_id** | Option<**String**> | Your own id for the document, as sent on upload | [optional]
**origin_system** | Option<**String**> | Business system the data originates from | [optional]
**web_url** | Option<**String**> | Link to the document in your system | [optional]
**metadata** | Option<[**std::collections::HashMap<String, models::GetDocumentEnrichment200ResponseRecordsInnerExtraValue>**](getDocumentEnrichment_200_response_records_inner_extra_value.md)> | Your own key-value pairs, as sent on upload. Imported documents carry fields of their source here. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


