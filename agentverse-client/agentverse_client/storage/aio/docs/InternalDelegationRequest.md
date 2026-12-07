# InternalDelegationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner_id** | **str** | Hub user id the agent creates assets on behalf of (hosting-api is authoritative for ownership). | 

## Example

```python
from agentverse_client.storage.aio.models.internal_delegation_request import InternalDelegationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of InternalDelegationRequest from a JSON string
internal_delegation_request_instance = InternalDelegationRequest.from_json(json)
# print the JSON string representation of the object
print(InternalDelegationRequest.to_json())

# convert the object into a dict
internal_delegation_request_dict = internal_delegation_request_instance.to_dict()
# create an instance of InternalDelegationRequest from a dict
internal_delegation_request_from_dict = InternalDelegationRequest.from_dict(internal_delegation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


