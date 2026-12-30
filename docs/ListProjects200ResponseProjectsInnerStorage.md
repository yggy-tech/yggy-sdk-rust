# ListProjects200ResponseProjectsInnerStorage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **String** | `archiving` and `restoring` run in the background; anything but `active` is read-only. | 
**archived_at** | Option<**String**> | Null unless the project is archived | 
**archive_bytes** | Option<**i32**> | Size of the archive; null unless archived | 
**search_incomplete** | **bool** | True after a restore while search by meaning is still being completed. The facts are already back. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


