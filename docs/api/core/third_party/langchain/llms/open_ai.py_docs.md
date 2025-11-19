# Documentation: open_ai.py

## File Metadata
- **Path**: `api/core/third_party/langchain/llms/open_ai.py`
- **Size**: 3411 bytes
- **Lines**: 83
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.676823

## Original Source

```python
import os

from typing import Dict, Any, Mapping, Optional, Union, Tuple, List, Iterator
from langchain import OpenAI
from langchain.callbacks.manager import CallbackManagerForLLMRun
from langchain.llms.openai import completion_with_retry, _stream_response_to_generation_chunk
from langchain.schema.output import GenerationChunk
from pydantic import root_validator


class EnhanceOpenAI(OpenAI):
    request_timeout: Optional[Union[float, Tuple[float, float]]] = (5.0, 300.0)
    """Timeout for requests to OpenAI completion API. Default is 600 seconds."""
    max_retries: int = 1
    """Maximum number of retries to make when generating."""

    def __new__(cls, **data: Any):  # type: ignore
        return super(EnhanceOpenAI, cls).__new__(cls)

    @root_validator()
    def validate_environment(cls, values: Dict) -> Dict:
        """Validate that api key and python package exists in environment."""
        try:
            import openai

            values["client"] = openai.Completion
        except ImportError:
            raise ValueError(
                "Could not import openai python package. "
                "Please install it with `pip install openai`."
            )
        if values["streaming"] and values["n"] > 1:
            raise ValueError("Cannot stream results when n > 1.")
        if values["streaming"] and values["best_of"] > 1:
            raise ValueError("Cannot stream results when best_of > 1.")
        return values

    @property
    def _invocation_params(self) -> Dict[str, Any]:
        return {**super()._invocation_params, **{
            "api_type": 'openai',
            "api_base": self.openai_api_base if self.openai_api_base
            else os.environ.get("OPENAI_API_BASE", "https://api.openai.com/v1"),
            "api_version": None,
            "api_key": self.openai_api_key,
            "organization": self.openai_organization if self.openai_organization else None,
        }}

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        return {**super()._identifying_params, **{
            "api_type": 'openai',
            "api_base": self.openai_api_base if self.openai_api_base
            else os.environ.get("OPENAI_API_BASE", "https://api.openai.com/v1"),
            "api_version": None,
            "api_key": self.openai_api_key,
            "organization": self.openai_organization if self.openai_organization else None,
        }}

    def _stream(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> Iterator[GenerationChunk]:
        params = {**self._invocation_params, **kwargs, "stream": True}
        self.get_sub_prompts(params, [prompt], stop)  # this mutates params
        for stream_resp in completion_with_retry(
            self, prompt=prompt, run_manager=run_manager, **params
        ):
            if 'text' in stream_resp["choices"][0]:
                chunk = _stream_response_to_generation_chunk(stream_resp)
                yield chunk
                if run_manager:
                    run_manager.on_llm_new_token(
                        chunk.text,
                        verbose=self.verbose,
                        logprobs=chunk.generation_info["logprobs"]
                        if chunk.generation_info
                        else None,
                    )

```

## High-Level Overview

This file (`open_ai.py`) is located at `api/core/third_party/langchain/llms` and contains 83 lines of code.

## Detailed Code Analysis

### Functions Defined (5)

- `__new__()`
- `validate_environment()`
- `_invocation_params()`
- `_identifying_params()`
- `_stream()`

### Classes Defined (1)

- `EnhanceOpenAI`

### Dependencies (14)

- `CallbackManagerForLLMRun`
- `Dict,`
- `GenerationChunk`
- `OpenAI`
- `completion_with_retry,`
- `langchain`
- `langchain.callbacks.manager`
- `langchain.llms.openai`
- `langchain.schema.output`
- `openai`
- `os`
- `pydantic`
- `root_validator`
- `typing`

## Keywords and Identifiers

This file defines or uses 28 significant identifiers. See `open_ai.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/third_party/langchain/llms/`
- See folder index: `api/core/third_party/langchain/llms/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3411 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
