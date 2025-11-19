# Documentation: replicate_model.py

## File Metadata
- **Path**: `api/core/model_providers/models/llm/replicate_model.py`
- **Size**: 3729 bytes
- **Lines**: 97
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.652823

## Original Source

```python
import decimal
from functools import wraps
from typing import List, Optional, Any

from langchain.callbacks.manager import Callbacks
from langchain.schema import LLMResult, get_buffer_string
from replicate.exceptions import ReplicateError, ModelError

from core.model_providers.providers.base import BaseModelProvider
from core.model_providers.error import LLMBadRequestError
from core.third_party.langchain.llms.replicate_llm import EnhanceReplicate
from core.model_providers.models.llm.base import BaseLLM
from core.model_providers.models.entity.message import PromptMessage, MessageType
from core.model_providers.models.entity.model_params import ModelMode, ModelKwargs


class ReplicateModel(BaseLLM):
    def __init__(self, model_provider: BaseModelProvider,
                 name: str,
                 model_kwargs: ModelKwargs,
                 streaming: bool = False,
                 callbacks: Callbacks = None):
        self.model_mode = ModelMode.CHAT if name.endswith('-chat') else ModelMode.COMPLETION

        super().__init__(model_provider, name, model_kwargs, streaming, callbacks)

    def _init_client(self) -> Any:
        provider_model_kwargs = self._to_model_kwargs_input(self.model_rules, self.model_kwargs)

        return EnhanceReplicate(
            model=self.name + ':' + self.credentials.get('model_version'),
            input=provider_model_kwargs,
            streaming=self.streaming,
            replicate_api_token=self.credentials.get('replicate_api_token'),
            callbacks=self.callbacks,
        )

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
        extra_kwargs = {}
        if isinstance(prompts, list):
            system_messages = [message for message in messages if message.type == 'system']
            if system_messages:
                system_message = system_messages[0]
                extra_kwargs['system_prompt'] = system_message.content
                prompts = [message for message in messages if message.type != 'system']

            prompts = get_buffer_string(prompts)

        # The maximum length the generated tokens can have.
        # Corresponds to the length of the input prompt + max_new_tokens.
        if 'max_length' in self._client.input:
            self._client.input['max_length'] = min(
                self._client.input['max_length'] + self.get_num_tokens(messages),
                self.model_rules.max_tokens.max
            )

        return self._client.generate([prompts], stop, callbacks, **extra_kwargs)

    def get_num_tokens(self, messages: List[PromptMessage]) -> int:
        """
        get num tokens of prompt messages.

        :param messages:
        :return:
        """
        prompts = self._get_prompt_from_messages(messages)
        if isinstance(prompts, list):
            prompts = get_buffer_string(prompts)

        return self._client.get_num_tokens(prompts)

    def _set_model_kwargs(self, model_kwargs: ModelKwargs):
        provider_model_kwargs = self._to_model_kwargs_input(self.model_rules, model_kwargs)
        self.client.input = provider_model_kwargs

    def handle_exceptions(self, ex: Exception) -> Exception:
        if isinstance(ex, (ModelError, ReplicateError)):
            return LLMBadRequestError(f"Replicate: {str(ex)}")
        else:
            return ex

    @property
    def support_streaming(self):
        return True

```

## High-Level Overview

This file (`replicate_model.py`) is located at `api/core/model_providers/models/llm` and contains 97 lines of code.

## Detailed Code Analysis

### Functions Defined (7)

- `__init__()`
- `_init_client()`
- `_run()`
- `get_num_tokens()`
- `_set_model_kwargs()`
- `handle_exceptions()`
- `support_streaming()`

### Classes Defined (1)

- `ReplicateModel`

### Dependencies (23)

- `BaseLLM`
- `BaseModelProvider`
- `Callbacks`
- `EnhanceReplicate`
- `LLMBadRequestError`
- `LLMResult,`
- `List,`
- `ModelMode,`
- `PromptMessage,`
- `ReplicateError,`
- `core.model_providers.error`
- `core.model_providers.models.entity.message`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.models.llm.base`
- `core.model_providers.providers.base`

*...and 8 more imports*

## Keywords and Identifiers

This file defines or uses 30 significant identifiers. See `replicate_model.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/model_providers/models/llm/`
- See folder index: `api/core/model_providers/models/llm/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3729 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
