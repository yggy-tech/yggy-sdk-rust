# \EnrichmentApi

All URIs are relative to *https://api.yggy.tech*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_document_enrichment**](EnrichmentApi.md#get_document_enrichment) | **GET** /api/v1/documents/{id}/enrichment | Read a document's enrichment
[**list_enrichment_services**](EnrichmentApi.md#list_enrichment_services) | **GET** /api/v1/enrichment/services | List enrichment services
[**push_enrichment**](EnrichmentApi.md#push_enrichment) | **PUT** /api/v1/enrichment | Send enrichment records for documents



## get_document_enrichment

> models::GetDocumentEnrichment200Response get_document_enrichment(id, principal_limit, principal_offset, x_yggy_organization_id)
Read a document's enrichment

The current record from each enrichment service for the document: labels, PII types and counts, who has access in the source, and extra keys.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**principal_limit** | Option<**i32**> |  |  |
**principal_offset** | Option<**i32**> |  |  |
**x_yggy_organization_id** | Option<**String**> |  |  |

### Return type

[**models::GetDocumentEnrichment200Response**](getDocumentEnrichment_200_response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_enrichment_services

> models::ListEnrichmentServices200Response list_enrichment_services(x_yggy_organization_id)
List enrichment services

Services that sent enrichment records in this organization, with document count and last delivery.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_yggy_organization_id** | Option<**String**> |  |  |

### Return type

[**models::ListEnrichmentServices200Response**](listEnrichmentServices_200_response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## push_enrichment

> models::PushEnrichment200Response push_enrichment(push_enrichment_request, x_yggy_organization_id)
Send enrichment records for documents

Stores `yggy.enrichment/v1` records from a classification, PII or permissions service. The subject is a document id, the SHA-256 of the file, or a connection id with the file's source path. A newer record from the same producer replaces the current one for that document. Only documents in projects the caller can see are matched. PII is kept as types and counts; a `mask` list is ignored. `extra` keys appear in the document's source metadata as `ext.<producer>.<key>`. Unknown fields are ignored. Needs an API key with `enrichment:write`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**push_enrichment_request** | [**PushEnrichmentRequest**](PushEnrichmentRequest.md) |  | [required] |
**x_yggy_organization_id** | Option<**String**> |  |  |

### Return type

[**models::PushEnrichment200Response**](pushEnrichment_200_response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

