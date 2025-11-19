# Documentation: std_out_callback_handler.py

## File Metadata
- **Path**: `api/core/callback_handler/std_out_callback_handler.py`
- **Size**: 5702 bytes
- **Lines**: 155
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.629823

## Original Source

```python
import os
import sys
from typing import Any, Dict, List, Optional, Union

from langchain.callbacks.base import BaseCallbackHandler
from langchain.input import print_text
from langchain.schema import AgentAction, AgentFinish, LLMResult, BaseMessage


class DifyStdOutCallbackHandler(BaseCallbackHandler):
    """Callback Handler that prints to std out."""

    def __init__(self, color: Optional[str] = None) -> None:
        """Initialize callback handler."""
        self.color = color

    def on_chat_model_start(
            self,
            serialized: Dict[str, Any],
            messages: List[List[BaseMessage]],
            **kwargs: Any
    ) -> Any:
        print_text("\n[on_chat_model_start]\n", color='blue')
        for sub_messages in messages:
            for sub_message in sub_messages:
                print_text(str(sub_message) + "\n", color='blue')

    def on_llm_start(
        self, serialized: Dict[str, Any], prompts: List[str], **kwargs: Any
    ) -> None:
        """Print out the prompts."""
        print_text("\n[on_llm_start]\n", color='blue')
        print_text(prompts[0] + "\n", color='blue')

    def on_llm_end(self, response: LLMResult, **kwargs: Any) -> None:
        """Do nothing."""
        print_text("\n[on_llm_end]\nOutput: " + str(response.generations[0][0].text) + "\nllm_output: " + str(
            response.llm_output) + "\n", color='blue')

    def on_llm_new_token(self, token: str, **kwargs: Any) -> None:
        """Do nothing."""
        pass

    def on_llm_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        print_text("\n[on_llm_error]\nError: " + str(error) + "\n", color='blue')

    def on_chain_start(
        self, serialized: Dict[str, Any], inputs: Dict[str, Any], **kwargs: Any
    ) -> None:
        """Print out that we are entering a chain."""
        chain_type = serialized['id'][-1]
        print_text("\n[on_chain_start]\nChain: " + chain_type + "\nInputs: " + str(inputs) + "\n", color='pink')

    def on_chain_end(self, outputs: Dict[str, Any], **kwargs: Any) -> None:
        """Print out that we finished a chain."""
        print_text("\n[on_chain_end]\nOutputs: " + str(outputs) + "\n", color='pink')

    def on_chain_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        print_text("\n[on_chain_error]\nError: " + str(error) + "\n", color='pink')

    def on_tool_start(
        self,
        serialized: Dict[str, Any],
        input_str: str,
        **kwargs: Any,
    ) -> None:
        """Do nothing."""
        print_text("\n[on_tool_start] " + str(serialized), color='yellow')

    def on_agent_action(
        self, action: AgentAction, color: Optional[str] = None, **kwargs: Any
    ) -> Any:
        """Run on agent action."""
        tool = action.tool
        tool_input = action.tool_input
        action_name_position = action.log.index("\nAction:") + 1 if action.log else -1
        thought = action.log[:action_name_position].strip() if action.log else ''

        log = f"Thought: {thought}\nTool: {tool}\nTool Input: {tool_input}"
        print_text("\n[on_agent_action]\n" + log + "\n", color='green')

    def on_tool_end(
        self,
        output: str,
        color: Optional[str] = None,
        observation_prefix: Optional[str] = None,
        llm_prefix: Optional[str] = None,
        **kwargs: Any,
    ) -> None:
        """If not the final action, print out observation."""
        print_text("\n[on_tool_end]\n", color='yellow')
        if observation_prefix:
            print_text(f"\n{observation_prefix}")
        print_text(output, color='yellow')
        if llm_prefix:
            print_text(f"\n{llm_prefix}")
        print_text("\n")

    def on_tool_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        print_text("\n[on_tool_error] Error: " + str(error) + "\n", color='yellow')

    def on_text(
        self,
        text: str,
        color: Optional[str] = None,
        end: str = "",
        **kwargs: Optional[str],
    ) -> None:
        """Run when agent ends."""
        print_text("\n[on_text] " + text + "\n", color=color if color else self.color, end=end)

    def on_agent_finish(
        self, finish: AgentFinish, color: Optional[str] = None, **kwargs: Any
    ) -> None:
        """Run on agent end."""
        print_text("[on_agent_finish] " + finish.return_values['output'] + "\n", color='green', end="\n")

    @property
    def ignore_llm(self) -> bool:
        """Whether to ignore LLM callbacks."""
        return not os.environ.get("DEBUG") or os.environ.get("DEBUG").lower() != 'true'

    @property
    def ignore_chain(self) -> bool:
        """Whether to ignore chain callbacks."""
        return not os.environ.get("DEBUG") or os.environ.get("DEBUG").lower() != 'true'

    @property
    def ignore_agent(self) -> bool:
        """Whether to ignore agent callbacks."""
        return not os.environ.get("DEBUG") or os.environ.get("DEBUG").lower() != 'true'

    @property
    def ignore_chat_model(self) -> bool:
        """Whether to ignore chat model callbacks."""
        return not os.environ.get("DEBUG") or os.environ.get("DEBUG").lower() != 'true'


class DifyStreamingStdOutCallbackHandler(DifyStdOutCallbackHandler):
    """Callback handler for streaming. Only works with LLMs that support streaming."""

    def on_llm_new_token(self, token: str, **kwargs: Any) -> None:
        """Run on new LLM token. Only available when streaming is enabled."""
        sys.stdout.write(token)
        sys.stdout.flush()

```

## High-Level Overview

This file (`std_out_callback_handler.py`) is located at `api/core/callback_handler` and contains 155 lines of code.

## Detailed Code Analysis

### Functions Defined (20)

- `__init__()`
- `on_chat_model_start()`
- `on_llm_start()`
- `on_llm_end()`
- `on_llm_new_token()`
- `on_llm_error()`
- `on_chain_start()`
- `on_chain_end()`
- `on_chain_error()`
- `on_tool_start()`
- `on_agent_action()`
- `on_tool_end()`
- `on_tool_error()`
- `on_text()`
- `on_agent_finish()`
- `ignore_llm()`
- `ignore_chain()`
- `ignore_agent()`
- `ignore_chat_model()`
- `on_llm_new_token()`

### Classes Defined (2)

- `DifyStdOutCallbackHandler`
- `DifyStreamingStdOutCallbackHandler`

### Dependencies (10)

- `AgentAction,`
- `Any,`
- `BaseCallbackHandler`
- `langchain.callbacks.base`
- `langchain.input`
- `langchain.schema`
- `os`
- `print_text`
- `sys`
- `typing`

## Keywords and Identifiers

This file defines or uses 44 significant identifiers. See `std_out_callback_handler.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/callback_handler/`
- See folder index: `api/core/callback_handler/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 5702 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
