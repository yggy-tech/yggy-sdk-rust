# ListProjects200ResponseProjectsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**slug** | **String** |  | 
**name** | **String** |  | 
**color** | **String** |  | 
**icon** | Option<**String**> | Shown in place of the initials; null shows the initials | 
**image** | Option<**String**> | Path of the uploaded image, shown before icon and initials; null without one | 
**organization_id** | **String** |  | 
**external_id** | Option<**String**> |  | [optional]
**kind** | Option<**String**> |  | [optional]
**visibility** | **String** | Who in the organization can see that this project exists. `private` (the default): only project members and organization owners and admins. `public`: every organization member sees its name in the project list, but only members can open it. A personal project (My space) is always `private`. | 
**extraction_purpose** | Option<**String**> |  | [optional]
**extraction_include** | Option<**Vec<String>**> |  | [optional]
**extraction_skip** | Option<**Vec<String>**> |  | [optional]
**extraction_guidance_revision** | Option<**i32**> |  | [optional]
**entity_merge_mode** | Option<**String**> |  | [optional]
**never_archive** | Option<**bool**> | True when the rule for unused projects never archives this one | [optional]
**created_at** | Option<**String**> |  | [optional]
**updated_at** | Option<**String**> |  | [optional]
**document_count** | Option<**i32**> | Documents in the project. Null when `isMember` is false: a public project's numbers are for its members only. | 
**triple_count** | Option<**i32**> | Relations (triples) in the project. Null when `isMember` is false: a public project's numbers are for its members only. Also null while it is archived. | 
**entity_count** | Option<**i32**> | Entities in the project. Null when `isMember` is false: a public project's numbers are for its members only. Also null while it is archived. | 
**fingerprint** | Option<[**Vec<models::ListProjects200ResponseProjectsInnerFingerprintInner>**](listProjects_200_response_projects_inner_fingerprint_inner.md)> | The project's biggest groups, up to 6, largest first, without names or ids. An empty list for a project without entities; null while the project's groups are being prepared, when your organization has no groups to read, and when `isMember` is false. | 
**storage** | [**models::ListProjects200ResponseProjectsInnerStorage**](listProjects_200_response_projects_inner_storage.md) |  | 
**archivable** | **bool** | False for the default project, My space, migration projects, and while `isMember` is false | 
**archives_at** | Option<**String**> | When the rule for unused projects archives it, once its admins were told. Using the project clears it. | 
**is_member** | **bool** | True when the caller can open the project: a project member, an organization owner or admin, or an organization API key. False for a public project the caller is not a member of. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


