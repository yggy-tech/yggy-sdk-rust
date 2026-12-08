# GetDocumentEnrichment200ResponseRecordsInnerAcl

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_system** | Option<**String**> |  | 
**everyone** | Option<**bool**> |  | 
**captured_at** | Option<**String**> |  | 
**principal_count** | **i32** |  | 
**principals** | [**Vec<models::GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner>**](getDocumentEnrichment_200_response_records_inner_acl_principals_inner.md) |  | 
**principals_truncated** | **bool** | More principals than returned; page with principalOffset. | 
**principals_hidden** | **bool** | The caller lacks `sourceAccess:read`: `principals` is empty, `principalCount` stays. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


