# Documentation: tongyi_provider.py

## File Metadata
- **Path**: `api/core/model_providers/providers/tongyi_provider.py`
- **Size**: 5248 bytes
- **Lines**: 163
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.661823

## Original Source

```python
import json
from json import JSONDecodeError
from typing import Type

from core.helper import encrypter
from core.model_providers.models.base import BaseProviderModel
from core.model_providers.models.entity.model_params import ModelKwargsRules, KwargRule, ModelType, ModelMode
from core.model_providers.models.llm.tongyi_model import TongyiModel
from core.model_providers.providers.base import BaseModelProvider, CredentialsValidateFailedError
from core.third_party.langchain.llms.tongyi_llm import EnhanceTongyi
from models.provider import ProviderType


class TongyiProvider(BaseModelProvider):

    @property
    def provider_name(self):
        """
        Returns the name of a provider.
        """
        return 'tongyi'

    def _get_fixed_model_list(self, model_type: ModelType) -> list[dict]:
        if model_type == ModelType.TEXT_GENERATION:
            return [
                {
                    'id': 'qwen-turbo',
                    'name': 'qwen-turbo',
                    'mode': ModelMode.COMPLETION.value,
                },
                {
                    'id': 'qwen-plus',
                    'name': 'qwen-plus',
                    'mode': ModelMode.COMPLETION.value,
                }
            ]
        else:
            return []

    def _get_text_generation_model_mode(self, model_name) -> str:
        return ModelMode.COMPLETION.value

    def get_model_class(self, model_type: ModelType) -> Type[BaseProviderModel]:
        """
        Returns the model class.

        :param model_type:
        :return:
        """
        if model_type == ModelType.TEXT_GENERATION:
            model_class = TongyiModel
        else:
            raise NotImplementedError

        return model_class

    def get_model_parameter_rules(self, model_name: str, model_type: ModelType) -> ModelKwargsRules:
        """
        get model parameter rules.

        :param model_name:
        :param model_type:
        :return:
        """
        model_max_tokens = {
            'qwen-turbo': 6000,
            'qwen-plus': 6000
        }

        return ModelKwargsRules(
            temperature=KwargRule[float](min=0.01, max=1, default=1, precision=2),
            top_p=KwargRule[float](min=0.01, max=0.99, default=0.5, precision=2),
            presence_penalty=KwargRule[float](enabled=False),
            frequency_penalty=KwargRule[float](enabled=False),
            max_tokens=KwargRule[int](enabled=False, max=model_max_tokens.get(model_name)),
        )

    @classmethod
    def is_provider_credentials_valid_or_raise(cls, credentials: dict):
        """
        Validates the given credentials.
        """
        if 'dashscope_api_key' not in credentials:
            raise CredentialsValidateFailedError('Dashscope API Key must be provided.')

        try:
            credential_kwargs = {
                'dashscope_api_key': credentials['dashscope_api_key']
            }

            llm = EnhanceTongyi(
                model_name='qwen-turbo',
                max_retries=1,
                **credential_kwargs
            )

            llm("ping")
        except Exception as ex:
            raise CredentialsValidateFailedError(str(ex))

    @classmethod
    def encrypt_provider_credentials(cls, tenant_id: str, credentials: dict) -> dict:
        credentials['dashscope_api_key'] = encrypter.encrypt_token(tenant_id, credentials['dashscope_api_key'])
        return credentials

    def get_provider_credentials(self, obfuscated: bool = False) -> dict:
        if self.provider.provider_type == ProviderType.CUSTOM.value:
            try:
                credentials = json.loads(self.provider.encrypted_config)
            except JSONDecodeError:
                credentials = {
                    'dashscope_api_key': None
                }

            if credentials['dashscope_api_key']:
                credentials['dashscope_api_key'] = encrypter.decrypt_token(
                    self.provider.tenant_id,
                    credentials['dashscope_api_key']
                )

                if obfuscated:
                    credentials['dashscope_api_key'] = encrypter.obfuscated_token(credentials['dashscope_api_key'])

            return credentials

        return {}

    @classmethod
    def is_model_credentials_valid_or_raise(cls, model_name: str, model_type: ModelType, credentials: dict):
        """
        check model credentials valid.

        :param model_name:
        :param model_type:
        :param credentials:
        """
        return

    @classmethod
    def encrypt_model_credentials(cls, tenant_id: str, model_name: str, model_type: ModelType,
                                  credentials: dict) -> dict:
        """
        encrypt model credentials for save.

        :param tenant_id:
        :param model_name:
        :param model_type:
        :param credentials:
        :return:
        """
        return {}

    def get_model_credentials(self, model_name: str, model_type: ModelType, obfuscated: bool = False) -> dict:
        """
        get credentials for llm use.

        :param model_name:
        :param model_type:
        :param obfuscated:
        :return:
        """
        return self.get_provider_credentials(obfuscated)

```

## High-Level Overview

This file (`tongyi_provider.py`) is located at `api/core/model_providers/providers` and contains 163 lines of code.

## Detailed Code Analysis

### Functions Defined (11)

- `provider_name()`
- `_get_fixed_model_list()`
- `_get_text_generation_model_mode()`
- `get_model_class()`
- `get_model_parameter_rules()`
- `is_provider_credentials_valid_or_raise()`
- `encrypt_provider_credentials()`
- `get_provider_credentials()`
- `is_model_credentials_valid_or_raise()`
- `encrypt_model_credentials()`
- `get_model_credentials()`

### Classes Defined (2)

- `TongyiProvider`
- `def`

### Dependencies (18)

- `BaseModelProvider,`
- `BaseProviderModel`
- `EnhanceTongyi`
- `JSONDecodeError`
- `ModelKwargsRules,`
- `ProviderType`
- `TongyiModel`
- `Type`
- `core.helper`
- `core.model_providers.models.base`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.models.llm.tongyi_model`
- `core.model_providers.providers.base`
- `core.third_party.langchain.llms.tongyi_llm`
- `encrypter`

*...and 3 more imports*

## Keywords and Identifiers

This file defines or uses 33 significant identifiers. See `tongyi_provider.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/model_providers/providers/`
- See folder index: `api/core/model_providers/providers/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 5248 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
