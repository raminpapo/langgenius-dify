# Documentation: test_openai_provider.py

## File Metadata
- **Path**: `api/tests/unit_tests/model_providers/test_openai_provider.py`
- **Size**: 4844 bytes
- **Lines**: 127
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.735824

## Original Source

```python
import pytest
from unittest.mock import patch, MagicMock
import json

from openai.error import AuthenticationError

from core.model_providers.providers.base import CredentialsValidateFailedError
from core.model_providers.providers.openai_provider import OpenAIProvider
from models.provider import ProviderType, Provider

PROVIDER_NAME = 'openai'
MODEL_PROVIDER_CLASS = OpenAIProvider
VALIDATE_CREDENTIAL_KEY = 'openai_api_key'


def moderation_side_effect(*args, **kwargs):
    if kwargs['api_key'] == 'valid_key':
        mock_instance = MagicMock()
        mock_instance.request = MagicMock()
        return mock_instance, {}
    else:
        raise AuthenticationError('Invalid credentials')


def encrypt_side_effect(tenant_id, encrypt_key):
    return f'encrypted_{encrypt_key}'


def decrypt_side_effect(tenant_id, encrypted_key):
    return encrypted_key.replace('encrypted_', '')


@patch('openai.ChatCompletion.create', side_effect=moderation_side_effect)
def test_is_provider_credentials_valid_or_raise_valid(mock_create):
    # assert True if api_key is valid
    credentials = {VALIDATE_CREDENTIAL_KEY: 'valid_key'}
    assert MODEL_PROVIDER_CLASS.is_provider_credentials_valid_or_raise(credentials) is None


@patch('openai.ChatCompletion.create', side_effect=moderation_side_effect)
def test_is_provider_credentials_valid_or_raise_invalid(mock_create):
    # raise CredentialsValidateFailedError if api_key is not in credentials
    with pytest.raises(CredentialsValidateFailedError):
        MODEL_PROVIDER_CLASS.is_provider_credentials_valid_or_raise({})

    # raise CredentialsValidateFailedError if api_key is invalid
    with pytest.raises(CredentialsValidateFailedError):
        MODEL_PROVIDER_CLASS.is_provider_credentials_valid_or_raise({VALIDATE_CREDENTIAL_KEY: 'invalid_key'})


@patch('core.helper.encrypter.encrypt_token', side_effect=encrypt_side_effect)
def test_encrypt_credentials(mock_encrypt):
    api_key = 'valid_key'
    result = MODEL_PROVIDER_CLASS.encrypt_provider_credentials('tenant_id', {VALIDATE_CREDENTIAL_KEY: api_key})
    mock_encrypt.assert_called_with('tenant_id', api_key)
    assert result[VALIDATE_CREDENTIAL_KEY] == f'encrypted_{api_key}'


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_get_credentials_custom(mock_decrypt):
    provider = Provider(
        id='provider_id',
        tenant_id='tenant_id',
        provider_name=PROVIDER_NAME,
        provider_type=ProviderType.CUSTOM.value,
        encrypted_config=json.dumps({VALIDATE_CREDENTIAL_KEY: 'encrypted_valid_key'}),
        is_valid=True,
    )
    model_provider = MODEL_PROVIDER_CLASS(provider=provider)
    result = model_provider.get_provider_credentials()
    assert result[VALIDATE_CREDENTIAL_KEY] == 'valid_key'


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_get_credentials_custom_str(mock_decrypt):
    """
    Only the OpenAI provider needs to be compatible with the previous case where the encrypted_config was stored as a plain string.

    :param mock_decrypt:
    :return:
    """
    provider = Provider(
        id='provider_id',
        tenant_id='tenant_id',
        provider_name=PROVIDER_NAME,
        provider_type=ProviderType.CUSTOM.value,
        encrypted_config='encrypted_valid_key',
        is_valid=True,
    )
    model_provider = MODEL_PROVIDER_CLASS(provider=provider)
    result = model_provider.get_provider_credentials()
    assert result[VALIDATE_CREDENTIAL_KEY] == 'valid_key'


@patch('core.helper.encrypter.decrypt_token', side_effect=decrypt_side_effect)
def test_get_credentials_obfuscated(mock_decrypt):
    openai_api_key = 'valid_key'
    provider = Provider(
        id='provider_id',
        tenant_id='tenant_id',
        provider_name=PROVIDER_NAME,
        provider_type=ProviderType.CUSTOM.value,
        encrypted_config=json.dumps({VALIDATE_CREDENTIAL_KEY: f'encrypted_{openai_api_key}'}),
        is_valid=True,
    )
    model_provider = MODEL_PROVIDER_CLASS(provider=provider)
    result = model_provider.get_provider_credentials(obfuscated=True)
    middle_token = result[VALIDATE_CREDENTIAL_KEY][6:-2]
    assert len(middle_token) == max(len(openai_api_key) - 8, 0)
    assert all(char == '*' for char in middle_token)


@patch('core.model_providers.providers.hosted.hosted_model_providers.openai')
def test_get_credentials_hosted(mock_hosted):
    provider = Provider(
        id='provider_id',
        tenant_id='tenant_id',
        provider_name=PROVIDER_NAME,
        provider_type=ProviderType.SYSTEM.value,
        encrypted_config='',
        is_valid=True
    )
    model_provider = MODEL_PROVIDER_CLASS(provider=provider)
    mock_hosted.api_key = 'hosted_key'
    result = model_provider.get_provider_credentials()
    assert result[VALIDATE_CREDENTIAL_KEY] == 'hosted_key'

```

## High-Level Overview

This file (`test_openai_provider.py`) is located at `api/tests/unit_tests/model_providers` and contains 127 lines of code.

## Detailed Code Analysis

### Functions Defined (10)

- `moderation_side_effect()`
- `encrypt_side_effect()`
- `decrypt_side_effect()`
- `test_is_provider_credentials_valid_or_raise_valid()`
- `test_is_provider_credentials_valid_or_raise_invalid()`
- `test_encrypt_credentials()`
- `test_get_credentials_custom()`
- `test_get_credentials_custom_str()`
- `test_get_credentials_obfuscated()`
- `test_get_credentials_hosted()`

### Dependencies (12)

- `AuthenticationError`
- `CredentialsValidateFailedError`
- `OpenAIProvider`
- `ProviderType,`
- `core.model_providers.providers.base`
- `core.model_providers.providers.openai_provider`
- `json`
- `models.provider`
- `openai.error`
- `patch,`
- `pytest`
- `unittest.mock`

## Keywords and Identifiers

This file defines or uses 24 significant identifiers. See `test_openai_provider.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/tests/unit_tests/model_providers/`
- See folder index: `api/tests/unit_tests/model_providers/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 4844 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
