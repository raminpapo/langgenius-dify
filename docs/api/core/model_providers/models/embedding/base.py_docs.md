# Documentation: base.py

## File Metadata
- **Path**: `api/core/model_providers/models/embedding/base.py`
- **Size**: 3313 bytes
- **Lines**: 103
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.643823

## Original Source

```python
from abc import abstractmethod
from typing import Any
import decimal

import tiktoken
from langchain.schema.language_model import _get_token_ids_default_method

from core.model_providers.models.base import BaseProviderModel
from core.model_providers.models.entity.model_params import ModelType
from core.model_providers.providers.base import BaseModelProvider
import logging
logger = logging.getLogger(__name__)

class BaseEmbedding(BaseProviderModel):
    name: str
    type: ModelType = ModelType.EMBEDDINGS

    def __init__(self, model_provider: BaseModelProvider, client: Any, name: str):
        super().__init__(model_provider, client)
        self.name = name

    @property
    def base_model_name(self) -> str:
        """
        get base model name
        
        :return: str
        """
        return self.name

    @property
    def price_config(self) -> dict:
        def get_or_default():
            default_price_config = {
                    'completion': decimal.Decimal('0'),
                    'unit': decimal.Decimal('0'),
                    'currency': 'USD'
                }
            rules = self.model_provider.get_rules()
            price_config = rules['price_config'][self.base_model_name] if 'price_config' in rules else default_price_config
            price_config = {
                'completion': decimal.Decimal(price_config['completion']),
                'unit': decimal.Decimal(price_config['unit']),
                'currency': price_config['currency']
            }
            return price_config
        
        self._price_config = self._price_config if hasattr(self, '_price_config') else get_or_default()

        logger.debug(f"model: {self.name} price_config: {self._price_config}")
        return self._price_config

    def calc_tokens_price(self, tokens: int) -> decimal.Decimal:
        """
        calc tokens total price.

        :param tokens:
        :return: decimal.Decimal('0.0000001')
        """
        unit_price = self.price_config['completion']
        unit = self.price_config['unit']
        total_price = tokens * unit_price * unit
        total_price = total_price.quantize(decimal.Decimal('0.0000001'), rounding=decimal.ROUND_HALF_UP)
        logging.debug(f"tokens={tokens}, unit_price={unit_price}, unit={unit}, total_price:{total_price}")
        return total_price

    def get_tokens_unit_price(self) -> decimal.Decimal:
        """
        get token price.

        :return: decimal.Decimal('0.0001')
        
        """
        unit_price = self.price_config['completion']
        unit_price = unit_price.quantize(decimal.Decimal('0.0001'), rounding=decimal.ROUND_HALF_UP)
        logger.debug(f'unit_price:{unit_price}')
        return unit_price

    def get_num_tokens(self, text: str) -> int:
        """
        get num tokens of text.

        :param text:
        :return:
        """
        if len(text) == 0:
            return 0

        return len(_get_token_ids_default_method(text))

    def get_currency(self):
        """
        get token currency.

        :return: get from price config, default 'USD'
        """
        currency = self.price_config['currency']
        return currency

    @abstractmethod
    def handle_exceptions(self, ex: Exception) -> Exception:
        raise NotImplementedError

```

## High-Level Overview

This file (`base.py`) is located at `api/core/model_providers/models/embedding` and contains 103 lines of code.

## Detailed Code Analysis

### Functions Defined (9)

- `__init__()`
- `base_model_name()`
- `price_config()`
- `get_or_default()`
- `calc_tokens_price()`
- `get_tokens_unit_price()`
- `get_num_tokens()`
- `get_currency()`
- `handle_exceptions()`

### Classes Defined (1)

- `BaseEmbedding`

### Dependencies (16)

- `Any`
- `BaseModelProvider`
- `BaseProviderModel`
- `ModelType`
- `_get_token_ids_default_method`
- `abc`
- `abstractmethod`
- `core.model_providers.models.base`
- `core.model_providers.models.entity.model_params`
- `core.model_providers.providers.base`
- `decimal`
- `langchain.schema.language_model`
- `logging`
- `price`
- `tiktoken`

*...and 1 more imports*

## Keywords and Identifiers

This file defines or uses 17 significant identifiers. See `base.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/core/model_providers/models/embedding/`
- See folder index: `api/core/model_providers/models/embedding/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3313 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
