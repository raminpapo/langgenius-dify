# Documentation: huggingface_hub_provider.py

## File Metadata
- **Path**: `api/core/model_providers/providers/huggingface_hub_provider.py`
- **Size**: 9929 bytes
- **Lines**: 252
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.659823

## Original Source

```python
import json
from typing import Type
import requests

from huggingface_hub import HfApi

from core.helper import encrypter
from core.model_providers.models.entity.model_params import KwargRule, ModelKwargsRules, ModelType, ModelMode
from core.model_providers.models.llm.huggingface_hub_model import HuggingfaceHubModel
from core.model_providers.providers.base import BaseModelProvider, CredentialsValidateFailedError

from core.model_providers.models.base import BaseProviderModel
from core.third_party.langchain.llms.huggingface_endpoint_llm import HuggingFaceEndpointLLM
from core.third_party.langchain.embeddings.huggingface_hub_embedding import HuggingfaceHubEmbeddings
from core.model_providers.models.embedding.huggingface_embedding import HuggingfaceEmbedding
from models.provider import ProviderType

HUGGINGFACE_ENDPOINT_API = 'https://api.endpoints.huggingface.cloud/v2/endpoint/'


class HuggingfaceHubProvider(BaseModelProvider):
    @property
    def provider_name(self):
        """
        Returns the name of a provider.
        """
        return 'huggingface_hub'

    def _get_fixed_model_list(self, model_type: ModelType) -> list[dict]:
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
            model_class = HuggingfaceHubModel
        elif model_type == ModelType.EMBEDDINGS:
            model_class = HuggingfaceEmbedding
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
        return ModelKwargsRules(
            temperature=KwargRule[float](min=0, max=2, default=1, precision=2),
            top_p=KwargRule[float](min=0.01, max=0.99, default=0.7, precision=2),
            presence_penalty=KwargRule[float](enabled=False),
            frequency_penalty=KwargRule[float](enabled=False),
            max_tokens=KwargRule[int](alias='max_new_tokens', min=10, max=4000, default=200, precision=0),
        )

    @classmethod
    def is_model_credentials_valid_or_raise(cls, model_name: str, model_type: ModelType, credentials: dict):
        """
        check model credentials valid.

        :param model_name:
        :param model_type:
        :param credentials:
        """
        if model_type not in [ModelType.TEXT_GENERATION, ModelType.EMBEDDINGS]:
            raise NotImplementedError

        if 'huggingfacehub_api_type' not in credentials \
                or credentials['huggingfacehub_api_type'] not in ['hosted_inference_api', 'inference_endpoints']:
            raise CredentialsValidateFailedError('Hugging Face Hub API Type invalid, '
                                                 'must be hosted_inference_api or inference_endpoints.')

        if 'huggingfacehub_api_token' not in credentials:
            raise CredentialsValidateFailedError('Hugging Face Hub API Token must be provided.')

        hfapi = HfApi(token=credentials['huggingfacehub_api_token'])

        try:
            hfapi.whoami()
        except Exception:
            raise CredentialsValidateFailedError("Invalid API Token.")

        if credentials['huggingfacehub_api_type'] == 'inference_endpoints':
            if 'huggingfacehub_endpoint_url' not in credentials:
                raise CredentialsValidateFailedError('Hugging Face Hub Endpoint URL must be provided.')

            if 'task_type' not in credentials:
                raise CredentialsValidateFailedError('Task Type must be provided.')

            if credentials['task_type'] not in ("text2text-generation", "text-generation", 'feature-extraction'):
                raise CredentialsValidateFailedError('Task Type must be one of text2text-generation, '
                                                     'text-generation, feature-extraction.')

            try:
                if credentials['task_type'] == 'feature-extraction':
                    cls.check_embedding_valid(credentials, model_name)
                else:
                    cls.check_llm_valid(credentials)    
            except Exception as e:
                raise CredentialsValidateFailedError(f"{e.__class__.__name__}:{str(e)}")
        else:
            try:
                model_info = hfapi.model_info(repo_id=model_name)
                if not model_info:
                    raise ValueError(f'Model {model_name} not found.')

                if 'inference' in model_info.cardData and not model_info.cardData['inference']:
                    raise ValueError(f'Inference API has been turned off for this model {model_name}.')

                VALID_TASKS = ("text2text-generation", "text-generation", "feature-extraction")
                if model_info.pipeline_tag not in VALID_TASKS:
                    raise ValueError(f"Model {model_name} is not a valid task, "
                                     f"must be one of {VALID_TASKS}.")
            except Exception as e:
                raise CredentialsValidateFailedError(f"{e.__class__.__name__}:{str(e)}")

    @classmethod
    def check_llm_valid(cls, credentials: dict):
        llm = HuggingFaceEndpointLLM(
            endpoint_url=credentials['huggingfacehub_endpoint_url'],
            task=credentials['task_type'],
            model_kwargs={"temperature": 0.5, "max_new_tokens": 200},
            huggingfacehub_api_token=credentials['huggingfacehub_api_token']
        )

        llm("ping")

    @classmethod
    def check_embedding_valid(cls, credentials: dict, model_name: str):

        cls.check_endpoint_url_model_repository_name(credentials, model_name)
        
        embedding_model = HuggingfaceHubEmbeddings(
            model=model_name,
            **credentials
        )

        embedding_model.embed_query("ping")

    @classmethod
    def check_endpoint_url_model_repository_name(cls, credentials: dict, model_name: str):
        try:
            url = f'{HUGGINGFACE_ENDPOINT_API}{credentials["huggingface_namespace"]}'
            headers = {
                'Authorization': f'Bearer {credentials["huggingfacehub_api_token"]}',
                'Content-Type': 'application/json'
            }

            response =requests.get(url=url, headers=headers)

            if response.status_code != 200:
                raise ValueError('User Name or Organization Name is invalid.')

            model_repository_name = ''

            for item in response.json().get("items", []):
                if item.get("status", {}).get("url") == credentials['huggingfacehub_endpoint_url']:
                    model_repository_name = item.get("model", {}).get("repository")
                    break
            
            if model_repository_name != model_name:
                raise ValueError(f'Model Name {model_name} is invalid. Please check it on the inference endpoints console.')

        except Exception as e:
            raise ValueError(str(e))
        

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
        credentials['huggingfacehub_api_token'] = encrypter.encrypt_token(tenant_id, credentials['huggingfacehub_api_token'])

        if credentials['huggingfacehub_api_type'] == 'hosted_inference_api':
            hfapi = HfApi(token=credentials['huggingfacehub_api_token'])
            model_info = hfapi.model_info(repo_id=model_name)
            if not model_info:
                raise ValueError(f'Model {model_name} not found.')

            if 'inference' in model_info.cardData and not model_info.cardData['inference']:
                raise ValueError(f'Inference API has been turned off for this model {model_name}.')

            credentials['task_type'] = model_info.pipeline_tag

        return credentials

    def get_model_credentials(self, model_name: str, model_type: ModelType, obfuscated: bool = False) -> dict:
        """
        get credentials for llm use.

        :param model_name:
        :param model_type:
        :param obfuscated:
        :return:
        """
        if self.provider.provider_type != ProviderType.CUSTOM.value:
            raise NotImplementedError

        provider_model = self._get_provider_model(model_name, model_type)

        if not provider_model.encrypted_config:
            return {
                'huggingfacehub_api_token': None,
                'task_type': None
            }

        credentials = json.loads(provider_model.encrypted_config)

        if 'task_type' not in credentials:
            credentials['task_type'] = 'text-generation'

        if credentials['huggingfacehub_api_token']:
            credentials['huggingfacehub_api_token'] = encrypter.decrypt_token(
                self.provider.tenant_id,
                credentials['huggingfacehub_api_token']
            )

            if obfuscated:
                credentials['huggingfacehub_api_token'] = encrypter.obfuscated_token(credentials['huggingfacehub_api_token'])

        return credentials

    @classmethod
    def is_provider_credentials_valid_or_raise(cls, credentials: dict):
        return

    @classmethod
    def encrypt_provider_credentials(cls, tenant_id: str, credentials: dict) -> dict:
        return {}

    def get_provider_credentials(self, obfuscated: bool = False) -> dict:
        return {}

```

## High-Level Overview

This file (`huggingface_hub_provider.py`) is located at `api/core/model_providers/providers` and contains 252 lines of code.

## Detailed Code Analysis

### Functions Defined (14)

- `provider_name()`
- `_get_fixed_model_list()`
- `_get_text_generation_model_mode()`
- `get_model_class()`
- `get_model_parameter_rules()`
- `is_model_credentials_valid_or_raise()`
- `check_llm_valid()`
- `check_embedding_valid()`
- `check_endpoint_url_model_repository_name()`
- `encrypt_model_credentials()`
- `get_model_credentials()`
- `is_provider_credentials_valid_or_raise()`
- `encrypt_provider_credentials()`
- `get_provider_credentials()`

### Classes Defined (2)

- `HuggingfaceHubProvider`
- `def`

### Dependencies (24)

- `BaseModelProvider,`
- `BaseProviderModel`
- `HfApi`
- `HuggingFaceEndpointLLM`
- `HuggingfaceEmbedding`
- `HuggingfaceHubEmbeddings`
- `HuggingfaceHubModel`
- `KwargRule,`
- `ProviderType`
- `Type`
- `core.helper`
- `core.model_providers.models.base`
- `core.model_providers.models.embedding.huggingface_embedding`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.models.llm.huggingface_hub_model`

*...and 9 more imports*

## Keywords and Identifiers

This file defines or uses 54 significant identifiers. See `huggingface_hub_provider.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/model_providers/providers/`
- See folder index: `api/core/model_providers/providers/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 9929 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
