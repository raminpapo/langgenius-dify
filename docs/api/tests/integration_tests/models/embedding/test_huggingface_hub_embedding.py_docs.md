# Documentation: test_huggingface_hub_embedding.py

## File Metadata
- **Path**: `api/tests/integration_tests/models/embedding/test_huggingface_hub_embedding.py`
- **Size**: 5053 bytes
- **Lines**: 136
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.720824

## Original Source

```python
import json
import os
from unittest.mock import patch, MagicMock

from core.model_providers.models.entity.model_params import ModelType
from core.model_providers.models.embedding.huggingface_embedding import HuggingfaceEmbedding
from core.model_providers.providers.huggingface_hub_provider import HuggingfaceHubProvider
from models.provider import Provider, ProviderType, ProviderModel

DEFAULT_MODEL_NAME = 'obrizum/all-MiniLM-L6-v2'

def get_mock_provider():
    return Provider(
        id='provider_id',
        tenant_id='tenant_id',
        provider_name='huggingface_hub',
        provider_type=ProviderType.CUSTOM.value,
        encrypted_config='',
        is_valid=True,
    )


def get_mock_embedding_model(model_name, huggingfacehub_api_type, mocker):
    valid_api_key = os.environ['HUGGINGFACE_API_KEY']
    endpoint_url = os.environ['HUGGINGFACE_EMBEDDINGS_ENDPOINT_URL']
    model_provider = HuggingfaceHubProvider(provider=get_mock_provider())

    credentials = {
        'huggingfacehub_api_type': huggingfacehub_api_type,
        'huggingfacehub_api_token': valid_api_key,
        'task_type': 'feature-extraction'
    }

    if huggingfacehub_api_type == 'inference_endpoints':
        credentials['huggingfacehub_endpoint_url'] = endpoint_url

    mock_query = MagicMock()
    mock_query.filter.return_value.first.return_value = ProviderModel(
        provider_name='huggingface_hub',
        model_name=model_name,
        model_type=ModelType.EMBEDDINGS.value,
        encrypted_config=json.dumps(credentials),
        is_valid=True,
    )
    mocker.patch('extensions.ext_database.db.session.query',
                 return_value=mock_query)

    return HuggingfaceEmbedding(
        model_provider=model_provider,
        name=model_name
    )


def decrypt_side_effect(tenant_id, encrypted_api_key):
    return encrypted_api_key


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_hosted_inference_api_embed_documents(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        DEFAULT_MODEL_NAME,
        'hosted_inference_api',
        mocker)
    rst = embedding_model.client.embed_documents(['test', 'test1'])
    assert isinstance(rst, list)
    assert len(rst) == 2
    assert len(rst[0]) == 384


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_endpoint_url_inference_api_embed_documents(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        '',
        'inference_endpoints',
        mocker)
    mocker.patch('core.third_party.langchain.embeddings.huggingface_hub_embedding.InferenceClient.post'
                 , return_value=bytes(json.dumps([[1, 2, 3], [4, 5, 6]]), 'utf-8'))
    
    rst = embedding_model.client.embed_documents(['test', 'test1'])
    assert isinstance(rst, list)
    assert len(rst) == 2
    assert len(rst[0]) == 3

@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_endpoint_url_inference_api_embed_documents_two(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        '',
        'inference_endpoints',
        mocker)
    mocker.patch('core.third_party.langchain.embeddings.huggingface_hub_embedding.InferenceClient.post'
                 , return_value=bytes(json.dumps([[[[1,2,3],[4,5,6],[7,8,9]]],[[[1,2,3],[4,5,6],[7,8,9]]]]), 'utf-8'))
    
    rst = embedding_model.client.embed_documents(['test', 'test1'])
    assert isinstance(rst, list)
    assert len(rst) == 2
    assert len(rst[0]) == 3


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_hosted_inference_api_embed_query(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        DEFAULT_MODEL_NAME,
        'hosted_inference_api',
        mocker)
    rst = embedding_model.client.embed_query('test')
    assert isinstance(rst, list)
    assert len(rst) == 384


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_endpoint_url_inference_api_embed_query(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        '',
        'inference_endpoints',
        mocker)
    
    mocker.patch('core.third_party.langchain.embeddings.huggingface_hub_embedding.InferenceClient.post'
                 , return_value=bytes(json.dumps([[1, 2, 3]]), 'utf-8'))

    rst = embedding_model.client.embed_query('test')
    assert isinstance(rst, list)
    assert len(rst) == 3

@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_endpoint_url_inference_api_embed_query_two(mock_decrypt, mocker):
    embedding_model = get_mock_embedding_model(
        '',
        'inference_endpoints',
        mocker)
    
    mocker.patch('core.third_party.langchain.embeddings.huggingface_hub_embedding.InferenceClient.post'
                 , return_value=bytes(json.dumps([[[[1,2,3],[4,5,6],[7,8,9]]]]), 'utf-8'))

    rst = embedding_model.client.embed_query('test')
    assert isinstance(rst, list)
    assert len(rst) == 3
```

## High-Level Overview

This file (`test_huggingface_hub_embedding.py`) is located at `api/tests/integration_tests/models/embedding` and contains 136 lines of code.

## Detailed Code Analysis

### Functions Defined (9)

- `get_mock_provider()`
- `get_mock_embedding_model()`
- `decrypt_side_effect()`
- `test_hosted_inference_api_embed_documents()`
- `test_endpoint_url_inference_api_embed_documents()`
- `test_endpoint_url_inference_api_embed_documents_two()`
- `test_hosted_inference_api_embed_query()`
- `test_endpoint_url_inference_api_embed_query()`
- `test_endpoint_url_inference_api_embed_query_two()`

### Dependencies (12)

- `HuggingfaceEmbedding`
- `HuggingfaceHubProvider`
- `ModelType`
- `Provider,`
- `core.model_providers.models.embedding.huggingface_embedding`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.providers.huggingface_hub_provider`
- `json`
- `models.provider`
- `os`
- `patch,`
- `unittest.mock`

## Keywords and Identifiers

This file defines or uses 21 significant identifiers. See `test_huggingface_hub_embedding.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/tests/integration_tests/models/embedding/`
- See folder index: `api/tests/integration_tests/models/embedding/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 5053 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
