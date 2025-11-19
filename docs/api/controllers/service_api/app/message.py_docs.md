# Documentation: message.py

## File Metadata
- **Path**: `api/controllers/service_api/app/message.py`
- **Size**: 5240 bytes
- **Lines**: 134
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:11:17.617823

## Original Source

```python
# -*- coding:utf-8 -*-
from flask_restful import fields, marshal_with, reqparse
from flask_restful.inputs import int_range
from werkzeug.exceptions import NotFound

import services
from controllers.service_api import api
from controllers.service_api.app import create_or_update_end_user_for_user_id
from controllers.service_api.app.error import NotChatAppError
from controllers.service_api.wraps import AppApiResource
from libs.helper import TimestampField, uuid_value
from services.message_service import MessageService
from extensions.ext_database import db
from models.model import Account, Message


class MessageListApi(AppApiResource):
    feedback_fields = {
        'rating': fields.String
    }
    retriever_resource_fields = {
        'id': fields.String,
        'message_id': fields.String,
        'position': fields.Integer,
        'dataset_id': fields.String,
        'dataset_name': fields.String,
        'document_id': fields.String,
        'document_name': fields.String,
        'data_source_type': fields.String,
        'segment_id': fields.String,
        'score': fields.Float,
        'hit_count': fields.Integer,
        'word_count': fields.Integer,
        'segment_position': fields.Integer,
        'index_node_hash': fields.String,
        'content': fields.String,
        'created_at': TimestampField
    }

    message_fields = {
        'id': fields.String,
        'conversation_id': fields.String,
        'inputs': fields.Raw,
        'query': fields.String,
        'answer': fields.String,
        'feedback': fields.Nested(feedback_fields, attribute='user_feedback', allow_null=True),
        'retriever_resources': fields.List(fields.Nested(retriever_resource_fields)),
        'created_at': TimestampField
    }

    message_infinite_scroll_pagination_fields = {
        'limit': fields.Integer,
        'has_more': fields.Boolean,
        'data': fields.List(fields.Nested(message_fields))
    }

    @marshal_with(message_infinite_scroll_pagination_fields)
    def get(self, app_model, end_user):
        if app_model.mode != 'chat':
            raise NotChatAppError()

        parser = reqparse.RequestParser()
        parser.add_argument('conversation_id', required=True, type=uuid_value, location='args')
        parser.add_argument('first_id', type=uuid_value, location='args')
        parser.add_argument('limit', type=int_range(1, 100), required=False, default=20, location='args')
        parser.add_argument('user', type=str, location='args')
        args = parser.parse_args()

        if end_user is None and args['user'] is not None:
            end_user = create_or_update_end_user_for_user_id(app_model, args['user'])

        try:
            return MessageService.pagination_by_first_id(app_model, end_user,
                                                         args['conversation_id'], args['first_id'], args['limit'])
        except services.errors.conversation.ConversationNotExistsError:
            raise NotFound("Conversation Not Exists.")
        except services.errors.message.FirstMessageNotExistsError:
            raise NotFound("First Message Not Exists.")


class MessageFeedbackApi(AppApiResource):
    def post(self, app_model, end_user, message_id):
        message_id = str(message_id)

        parser = reqparse.RequestParser()
        parser.add_argument('rating', type=str, choices=['like', 'dislike', None], location='json')
        parser.add_argument('user', type=str, location='json')
        args = parser.parse_args()

        if end_user is None and args['user'] is not None:
            end_user = create_or_update_end_user_for_user_id(app_model, args['user'])

        try:
            MessageService.create_feedback(app_model, message_id, end_user, args['rating'])
        except services.errors.message.MessageNotExistsError:
            raise NotFound("Message Not Exists.")

        return {'result': 'success'}


class MessageSuggestedApi(AppApiResource):
    def get(self, app_model, end_user, message_id):
        message_id = str(message_id)
        if app_model.mode != 'chat':
            raise NotChatAppError()

        try:
            message = db.session.query(Message).filter(
                Message.id == message_id,
                Message.app_id == app_model.id,
            ).first()

            if end_user is None and message.from_account_id is not None:
                user = db.session.get(Account, message.from_account_id)
            elif end_user is None and message.from_end_user_id is not None:
                user = create_or_update_end_user_for_user_id(app_model, message.from_end_user_id)
            else:
                user = end_user

            questions = MessageService.get_suggested_questions_after_answer(
                app_model=app_model,
                user=user,
                message_id=message_id
            )
        except services.errors.message.MessageNotExistsError:
            raise NotFound("Message Not Exists.")

        return {'result': 'success', 'data': questions}


api.add_resource(MessageListApi, '/messages')
api.add_resource(MessageFeedbackApi, '/messages/<uuid:message_id>/feedbacks')
api.add_resource(MessageSuggestedApi, '/messages/<uuid:message_id>/suggested')

```

## High-Level Overview

This file (`message.py`) is located at `api/controllers/service_api/app` and contains 134 lines of code.

## Detailed Code Analysis

### Functions Defined (3)

- `get()`
- `post()`
- `get()`

### Classes Defined (3)

- `MessageListApi`
- `MessageFeedbackApi`
- `MessageSuggestedApi`

### Dependencies (23)

- `Account,`
- `AppApiResource`
- `MessageService`
- `NotChatAppError`
- `NotFound`
- `TimestampField,`
- `api`
- `controllers.service_api`
- `controllers.service_api.app`
- `controllers.service_api.app.error`
- `controllers.service_api.wraps`
- `create_or_update_end_user_for_user_id`
- `db`
- `extensions.ext_database`
- `fields,`

*...and 8 more imports*

## Keywords and Identifiers

This file defines or uses 28 significant identifiers. See `message.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `api/controllers/service_api/app/`
- See folder index: `api/controllers/service_api/app/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 5240 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
