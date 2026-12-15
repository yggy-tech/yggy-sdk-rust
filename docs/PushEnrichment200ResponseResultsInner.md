# PushEnrichment200ResponseResultsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **i32** | Position of the record in the request. | 
**status** | **String** | `attached`: stored for the documents in `documentIds`, at most 20 per hash or path. `pending`: no document matches yet; the record attaches when a file with this hash or connection and path arrives, within 30 days. `rejected`: see `reason`. | 
**document_ids** | Option<**Vec<String>**> |  | [optional]
**reason** | Option<**String**> | Set with `rejected`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


