# Documentation: agent_loop_gather_callback_handler.py

## File Metadata
- **Path**: `api/core/callback_handler/agent_loop_gather_callback_handler.py`
- **Size**: 9140 bytes
- **Lines**: 219
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.626823

## Original Source

```python
import json
import logging
import time

from typing import Any, Dict, List, Union, Optional

from langchain.agents import openai_functions_agent, openai_functions_multi_agent
from langchain.callbacks.base import BaseCallbackHandler
from langchain.schema import AgentAction, AgentFinish, LLMResult, ChatGeneration, BaseMessage

from core.callback_handler.entity.agent_loop import AgentLoop
from core.conversation_message_task import ConversationMessageTask
from core.model_providers.models.entity.message import PromptMessage
from core.model_providers.models.llm.base import BaseLLM


class AgentLoopGatherCallbackHandler(BaseCallbackHandler):
    """Callback Handler that prints to std out."""
    raise_error: bool = True

    def __init__(self, model_instance: BaseLLM, conversation_message_task: ConversationMessageTask) -> None:
        """Initialize callback handler."""
        self.model_instance = model_instance
        self.conversation_message_task = conversation_message_task
        self._agent_loops = []
        self._current_loop = None
        self._message_agent_thought = None
        self.current_chain = None

    @property
    def agent_loops(self) -> List[AgentLoop]:
        return self._agent_loops

    def clear_agent_loops(self) -> None:
        self._agent_loops = []
        self._current_loop = None
        self._message_agent_thought = None

    @property
    def always_verbose(self) -> bool:
        """Whether to call verbose callbacks even if verbose is False."""
        return True

    @property
    def ignore_chain(self) -> bool:
        """Whether to ignore chain callbacks."""
        return True

    def on_chat_model_start(
            self,
            serialized: Dict[str, Any],
            messages: List[List[BaseMessage]],
            **kwargs: Any
    ) -> Any:
        if not self._current_loop:
            # Agent start with a LLM query
            self._current_loop = AgentLoop(
                position=len(self._agent_loops) + 1,
                prompt="\n".join([message.content for message in messages[0]]),
                status='llm_started',
                started_at=time.perf_counter()
            )

    def on_llm_start(
        self, serialized: Dict[str, Any], prompts: List[str], **kwargs: Any
    ) -> None:
        """Print out the prompts."""
        # serialized={'name': 'OpenAI'}
        # prompts=['Answer the following questions...\nThought:']
        # kwargs={}
        if not self._current_loop:
            # Agent start with a LLM query
            self._current_loop = AgentLoop(
                position=len(self._agent_loops) + 1,
                prompt=prompts[0],
                status='llm_started',
                started_at=time.perf_counter()
            )

    def on_llm_end(self, response: LLMResult, **kwargs: Any) -> None:
        """Do nothing."""
        # kwargs={}
        if self._current_loop and self._current_loop.status == 'llm_started':
            self._current_loop.status = 'llm_end'
            if response.llm_output:
                self._current_loop.prompt_tokens = response.llm_output['token_usage']['prompt_tokens']
            else:
                self._current_loop.prompt_tokens = self.model_instance.get_num_tokens(
                    [PromptMessage(content=self._current_loop.prompt)]
                )
            completion_generation = response.generations[0][0]
            if isinstance(completion_generation, ChatGeneration):
                completion_message = completion_generation.message
                if 'function_call' in completion_message.additional_kwargs:
                    self._current_loop.completion \
                        = json.dumps({'function_call': completion_message.additional_kwargs['function_call']})
                else:
                    self._current_loop.completion = response.generations[0][0].text
            else:
                self._current_loop.completion = completion_generation.text

            if response.llm_output:
                self._current_loop.completion_tokens = response.llm_output['token_usage']['completion_tokens']
            else:
                self._current_loop.completion_tokens = self.model_instance.get_num_tokens(
                    [PromptMessage(content=self._current_loop.completion)]
                )

    def on_llm_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        logging.debug("Agent on_llm_error: %s", error)
        self._agent_loops = []
        self._current_loop = None
        self._message_agent_thought = None

    def on_tool_start(
        self,
        serialized: Dict[str, Any],
        input_str: str,
        **kwargs: Any,
    ) -> None:
        """Do nothing."""
        # kwargs={'color': 'green', 'llm_prefix': 'Thought:', 'observation_prefix': 'Observation: '}
        # input_str='action-input'
        # serialized={'description': 'A search engine. Useful for when you need to answer questions about current events. Input should be a search query.', 'name': 'Search'}
        pass

    def on_agent_action(
        self, action: AgentAction, color: Optional[str] = None, **kwargs: Any
    ) -> Any:
        """Run on agent action."""
        tool = action.tool
        tool_input = json.dumps({"query": action.tool_input}
                                if isinstance(action.tool_input, str) else action.tool_input)
        completion = None
        if isinstance(action, openai_functions_agent.base._FunctionsAgentAction) \
                or isinstance(action, openai_functions_multi_agent.base._FunctionsAgentAction):
            thought = action.log.strip()
            completion = json.dumps({'function_call': action.message_log[0].additional_kwargs['function_call']})
        else:
            action_name_position = action.log.index("Action:") if action.log else -1
            thought = action.log[:action_name_position].strip() if action.log else ''

        if self._current_loop and self._current_loop.status == 'llm_end':
            self._current_loop.status = 'agent_action'
            self._current_loop.thought = thought
            self._current_loop.tool_name = tool
            self._current_loop.tool_input = tool_input
            if completion is not None:
                self._current_loop.completion = completion

            self._message_agent_thought = self.conversation_message_task.on_agent_start(
                self.current_chain,
                self._current_loop
            )

    def on_tool_end(
        self,
        output: str,
        color: Optional[str] = None,
        observation_prefix: Optional[str] = None,
        llm_prefix: Optional[str] = None,
        **kwargs: Any,
    ) -> None:
        """If not the final action, print out observation."""
        # kwargs={'name': 'Search'}
        # llm_prefix='Thought:'
        # observation_prefix='Observation: '
        # output='53 years'

        if self._current_loop and self._current_loop.status == 'agent_action' and output and output != 'None':
            self._current_loop.status = 'tool_end'
            self._current_loop.tool_output = output
            self._current_loop.completed = True
            self._current_loop.completed_at = time.perf_counter()
            self._current_loop.latency = self._current_loop.completed_at - self._current_loop.started_at

            self.conversation_message_task.on_agent_end(
                self._message_agent_thought, self.model_instance, self._current_loop
            )

            self._agent_loops.append(self._current_loop)
            self._current_loop = None
            self._message_agent_thought = None

    def on_tool_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        logging.debug("Agent on_tool_error: %s", error)
        self._agent_loops = []
        self._current_loop = None
        self._message_agent_thought = None

    def on_agent_finish(self, finish: AgentFinish, **kwargs: Any) -> Any:
        """Run on agent end."""
        # Final Answer
        if self._current_loop and (self._current_loop.status == 'llm_end' or self._current_loop.status == 'agent_action'):
            self._current_loop.status = 'agent_finish'
            self._current_loop.completed = True
            self._current_loop.completed_at = time.perf_counter()
            self._current_loop.latency = self._current_loop.completed_at - self._current_loop.started_at
            self._current_loop.thought = '[DONE]'
            self._message_agent_thought = self.conversation_message_task.on_agent_start(
                self.current_chain,
                self._current_loop
            )

            self.conversation_message_task.on_agent_end(
                self._message_agent_thought, self.model_instance, self._current_loop
            )

            self._agent_loops.append(self._current_loop)
            self._current_loop = None
            self._message_agent_thought = None
        elif not self._current_loop and self._agent_loops:
            self._agent_loops[-1].status = 'agent_finish'

```

## High-Level Overview

This file (`agent_loop_gather_callback_handler.py`) is located at `api/core/callback_handler` and contains 219 lines of code.

## Detailed Code Analysis

### Functions Defined (14)

- `__init__()`
- `agent_loops()`
- `clear_agent_loops()`
- `always_verbose()`
- `ignore_chain()`
- `on_chat_model_start()`
- `on_llm_start()`
- `on_llm_end()`
- `on_llm_error()`
- `on_tool_start()`
- `on_agent_action()`
- `on_tool_end()`
- `on_tool_error()`
- `on_agent_finish()`

### Classes Defined (1)

- `AgentLoopGatherCallbackHandler`

### Dependencies (19)

- `AgentAction,`
- `AgentLoop`
- `Any,`
- `BaseCallbackHandler`
- `BaseLLM`
- `ConversationMessageTask`
- `PromptMessage`
- `core.callback_handler.entity.agent_loop`
- `core.conversation_message_task`
- `core.model_providers.models.entity.message`
- `core.model_providers.models.llm.base`
- `json`
- `langchain.agents`
- `langchain.callbacks.base`
- `langchain.schema`

*...and 4 more imports*

## Keywords and Identifiers

This file defines or uses 50 significant identifiers. See `agent_loop_gather_callback_handler.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/callback_handler/`
- See folder index: `api/core/callback_handler/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 9140 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
