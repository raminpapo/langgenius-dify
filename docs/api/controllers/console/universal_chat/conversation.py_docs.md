# Documentation: conversation.py

## File Metadata
- **Path**: `api/controllers/console/universal_chat/conversation.py`
- **Size**: 4127 bytes
- **Lines**: 105
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.609823

## Original Source

```python
# -*- coding:utf-8 -*-
from flask_login import current_user
from flask_restful import fields, reqparse, marshal_with
from flask_restful.inputs import int_range
from werkzeug.exceptions import NotFound

from controllers.console import api
from controllers.console.universal_chat.wraps import UniversalChatResource
from fields.conversation_fields import conversation_with_model_config_infinite_scroll_pagination_fields, \
    conversation_with_model_config_fields
from libs.helper import TimestampField, uuid_value
from services.conversation_service import ConversationService
from services.errors.conversation import LastConversationNotExistsError, ConversationNotExistsError
from services.web_conversation_service import WebConversationService


class UniversalChatConversationListApi(UniversalChatResource):

    @marshal_with(conversation_with_model_config_infinite_scroll_pagination_fields)
    def get(self, universal_app):
        app_model = universal_app

        parser = reqparse.RequestParser()
        parser.add_argument('last_id', type=uuid_value, location='args')
        parser.add_argument('limit', type=int_range(1, 100), required=False, default=20, location='args')
        parser.add_argument('pinned', type=str, choices=['true', 'false', None], location='args')
        args = parser.parse_args()

        pinned = None
        if 'pinned' in args and args['pinned'] is not None:
            pinned = True if args['pinned'] == 'true' else False

        try:
            return WebConversationService.pagination_by_last_id(
                app_model=app_model,
                user=current_user,
                last_id=args['last_id'],
                limit=args['limit'],
                pinned=pinned
            )
        except LastConversationNotExistsError:
            raise NotFound("Last Conversation Not Exists.")


class UniversalChatConversationApi(UniversalChatResource):
    def delete(self, universal_app, c_id):
        app_model = universal_app
        conversation_id = str(c_id)

        try:
            ConversationService.delete(app_model, conversation_id, current_user)
        except ConversationNotExistsError:
            raise NotFound("Conversation Not Exists.")

        WebConversationService.unpin(app_model, conversation_id, current_user)

        return {"result": "success"}, 204


class UniversalChatConversationRenameApi(UniversalChatResource):

    @marshal_with(conversation_with_model_config_fields)
    def post(self, universal_app, c_id):
        app_model = universal_app
        conversation_id = str(c_id)

        parser = reqparse.RequestParser()
        parser.add_argument('name', type=str, required=True, location='json')
        args = parser.parse_args()

        try:
            return ConversationService.rename(app_model, conversation_id, current_user, args['name'])
        except ConversationNotExistsError:
            raise NotFound("Conversation Not Exists.")


class UniversalChatConversationPinApi(UniversalChatResource):

    def patch(self, universal_app, c_id):
        app_model = universal_app
        conversation_id = str(c_id)

        try:
            WebConversationService.pin(app_model, conversation_id, current_user)
        except ConversationNotExistsError:
            raise NotFound("Conversation Not Exists.")

        return {"result": "success"}


class UniversalChatConversationUnPinApi(UniversalChatResource):
    def patch(self, universal_app, c_id):
        app_model = universal_app
        conversation_id = str(c_id)
        WebConversationService.unpin(app_model, conversation_id, current_user)

        return {"result": "success"}


api.add_resource(UniversalChatConversationRenameApi, '/universal-chat/conversations/<uuid:c_id>/name')
api.add_resource(UniversalChatConversationListApi, '/universal-chat/conversations')
api.add_resource(UniversalChatConversationApi, '/universal-chat/conversations/<uuid:c_id>')
api.add_resource(UniversalChatConversationPinApi, '/universal-chat/conversations/<uuid:c_id>/pin')
api.add_resource(UniversalChatConversationUnPinApi, '/universal-chat/conversations/<uuid:c_id>/unpin')

```

## High-Level Overview

This file (`conversation.py`) is located at `api/controllers/console/universal_chat` and contains 105 lines of code.

## Detailed Code Analysis

### Functions Defined (5)

- `get()`
- `delete()`
- `post()`
- `patch()`
- `patch()`

### Classes Defined (5)

- `UniversalChatConversationListApi`
- `UniversalChatConversationApi`
- `UniversalChatConversationRenameApi`
- `UniversalChatConversationPinApi`
- `UniversalChatConversationUnPinApi`

### Dependencies (22)

- `ConversationService`
- `LastConversationNotExistsError,`
- `NotFound`
- `TimestampField,`
- `UniversalChatResource`
- `WebConversationService`
- `api`
- `controllers.console`
- `controllers.console.universal_chat.wraps`
- `conversation_with_model_config_infinite_scroll_pagination_fields,`
- `current_user`
- `fields,`
- `fields.conversation_fields`
- `flask_login`
- `flask_restful`

*...and 7 more imports*

## Keywords and Identifiers

This file defines or uses 23 significant identifiers. See `conversation.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/controllers/console/universal_chat/`
- See folder index: `api/controllers/console/universal_chat/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 4127 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
