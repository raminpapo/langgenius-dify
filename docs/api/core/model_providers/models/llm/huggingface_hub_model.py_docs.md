# Documentation: huggingface_hub_model.py

## File Metadata
- **Path**: `api/core/model_providers/models/llm/huggingface_hub_model.py`
- **Size**: 3127 bytes
- **Lines**: 85
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.651823

## Original Source

```python
from typing import List, Optional, Any

from langchain.callbacks.manager import Callbacks
from langchain.schema import LLMResult

from core.model_providers.error import LLMBadRequestError
from core.model_providers.models.llm.base import BaseLLM
from core.model_providers.models.entity.message import PromptMessage
from core.model_providers.models.entity.model_params import ModelMode, ModelKwargs
from core.third_party.langchain.llms.huggingface_endpoint_llm import HuggingFaceEndpointLLM
from core.third_party.langchain.llms.huggingface_hub_llm import HuggingFaceHubLLM


class HuggingfaceHubModel(BaseLLM):
    model_mode: ModelMode = ModelMode.COMPLETION

    def _init_client(self) -> Any:
        provider_model_kwargs = self._to_model_kwargs_input(self.model_rules, self.model_kwargs)
        if self.credentials['huggingfacehub_api_type'] == 'inference_endpoints':
            streaming = self.streaming

            if 'baichuan' in self.name.lower():
                streaming = False

            client = HuggingFaceEndpointLLM(
                endpoint_url=self.credentials['huggingfacehub_endpoint_url'],
                task=self.credentials['task_type'],
                model_kwargs=provider_model_kwargs,
                huggingfacehub_api_token=self.credentials['huggingfacehub_api_token'],
                callbacks=self.callbacks,
                streaming=streaming
            )
        else:
            client = HuggingFaceHubLLM(
                repo_id=self.name,
                task=self.credentials['task_type'],
                model_kwargs=provider_model_kwargs,
                huggingfacehub_api_token=self.credentials['huggingfacehub_api_token'],
                callbacks=self.callbacks,
            )

        return client

    def _run(self, messages: List[PromptMessage],
             stop: Optional[List[str]] = None,
             callbacks: Callbacks = None,
             **kwargs) -> LLMResult:
        """
        run predict by prompt messages and stop words.

        :param messages:
        :param stop:
        :param callbacks:
        :return:
        """
        prompts = self._get_prompt_from_messages(messages)
        return self._client.generate([prompts], stop, callbacks)

    def get_num_tokens(self, messages: List[PromptMessage]) -> int:
        """
        get num tokens of prompt messages.

        :param messages:
        :return:
        """
        prompts = self._get_prompt_from_messages(messages)
        return self._client.get_num_tokens(prompts)

    def _set_model_kwargs(self, model_kwargs: ModelKwargs):
        provider_model_kwargs = self._to_model_kwargs_input(self.model_rules, model_kwargs)
        self.client.model_kwargs = provider_model_kwargs

    def handle_exceptions(self, ex: Exception) -> Exception:
        return LLMBadRequestError(f"Huggingface Hub: {str(ex)}")

    @property
    def support_streaming(self):
        if self.credentials['huggingfacehub_api_type'] == 'inference_endpoints':
            if 'baichuan' in self.name.lower():
                return False

            return True
        else:
            return False

```

## High-Level Overview

This file (`huggingface_hub_model.py`) is located at `api/core/model_providers/models/llm` and contains 85 lines of code.

## Detailed Code Analysis

### Functions Defined (6)

- `_init_client()`
- `_run()`
- `get_num_tokens()`
- `_set_model_kwargs()`
- `handle_exceptions()`
- `support_streaming()`

### Classes Defined (1)

- `HuggingfaceHubModel`

### Dependencies (18)

- `BaseLLM`
- `Callbacks`
- `HuggingFaceEndpointLLM`
- `HuggingFaceHubLLM`
- `LLMBadRequestError`
- `LLMResult`
- `List,`
- `ModelMode,`
- `PromptMessage`
- `core.model_providers.error`
- `core.model_providers.models.entity.message`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.models.llm.base`
- `core.third_party.langchain.llms.huggingface_endpoint_llm`
- `core.third_party.langchain.llms.huggingface_hub_llm`

*...and 3 more imports*

## Keywords and Identifiers

This file defines or uses 24 significant identifiers. See `huggingface_hub_model.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/model_providers/models/llm/`
- See folder index: `api/core/model_providers/models/llm/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3127 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
