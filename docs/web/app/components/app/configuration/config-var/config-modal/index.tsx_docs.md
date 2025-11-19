# Documentation: index.tsx

## File Metadata
- **Path**: `web/app/components/app/configuration/config-var/config-modal/index.tsx`
- **Size**: 3970 bytes
- **Lines**: 126
- **Extension**: `.tsx`
- **Last Modified**: 2025-11-19T02:11:17.853825

## Original Source

```typescript
'use client'
import type { FC } from 'react'
import React, { useEffect, useState } from 'react'
import { useTranslation } from 'react-i18next'
import { useContext } from 'use-context-selector'
import ModalFoot from '../modal-foot'
import type { Options } from '../config-select'
import ConfigSelect from '../config-select'
import ConfigString from '../config-string'
import SelectTypeItem from '../select-type-item'
import s from './style.module.css'
import Toast from '@/app/components/base/toast'
import type { PromptVariable } from '@/models/debug'
import { getNewVar } from '@/utils/var'
import ConfigContext from '@/context/debug-configuration'

import Modal from '@/app/components/base/modal'

export type IConfigModalProps = {
  payload: PromptVariable
  type?: string
  isShow: boolean
  onClose: () => void
  onConfirm: (newValue: { type: string; value: any }) => void
}

const ConfigModal: FC<IConfigModalProps> = ({
  payload,
  isShow,
  onClose,
  onConfirm,
}) => {
  const { modelConfig } = useContext(ConfigContext)
  const { t } = useTranslation()
  const { type, name, key, options, max_length } = payload || getNewVar('')

  const [tempType, setTempType] = useState(type)
  useEffect(() => {
    setTempType(type)
  }, [type])
  const handleTypeChange = (type: string) => {
    return () => {
      setTempType(type)
    }
  }

  const isStringInput = tempType === 'string' || tempType === 'paragraph'
  const title = isStringInput ? t('appDebug.variableConig.maxLength') : t('appDebug.variableConig.options')

  // string type
  const [tempMaxLength, setTempMaxValue] = useState(max_length)
  useEffect(() => {
    setTempMaxValue(max_length)
  }, [max_length])

  // select type
  const [tempOptions, setTempOptions] = useState<Options>(options || [])
  useEffect(() => {
    setTempOptions(options || [])
  }, [options])

  const handleConfirm = () => {
    if (isStringInput) {
      onConfirm({ type: tempType, value: tempMaxLength })
    }
    else {
      if (tempOptions.length === 0) {
        Toast.notify({ type: 'error', message: 'At least one option requied' })
        return
      }
      const obj: Record<string, boolean> = {}
      let hasRepeatedItem = false
      tempOptions.forEach((o) => {
        if (obj[o]) {
          hasRepeatedItem = true
          return
        }
        obj[o] = true
      })
      if (hasRepeatedItem) {
        Toast.notify({ type: 'error', message: 'Has repeat items' })
        return
      }
      onConfirm({ type: tempType, value: tempOptions })
    }
  }

  return (
    <Modal
      title={t('appDebug.variableConig.modalTitle')}
      isShow={isShow}
      onClose={onClose}
    >
      <div className='mb-8'>
        <div className='mt-2 mb-8 text-sm text-gray-500'>{t('appDebug.variableConig.description', { varName: `{{${name || key}}}` })}</div>
        <div className='mb-2'>
          <div className={s.title}>{t('appDebug.variableConig.fieldType')}</div>
          <div className='flex space-x-2'>
            <SelectTypeItem type='string' selected={tempType === 'string'} onClick={handleTypeChange('string')} />
            <SelectTypeItem type='paragraph' selected={tempType === 'paragraph'} onClick={handleTypeChange('paragraph')} />
            <SelectTypeItem type='select' selected={tempType === 'select'} onClick={handleTypeChange('select')} />
          </div>
        </div>

        {tempType !== 'paragraph' && (
          <div className='mt-6'>
            <div className={s.title}>{title}</div>
            {isStringInput
              ? (
                <ConfigString modelId={modelConfig.model_id} value={tempMaxLength} onChange={setTempMaxValue} />
              )
              : (
                <ConfigSelect options={tempOptions} onChange={setTempOptions} />
              )}
          </div>
        )}
      </div>
      <ModalFoot
        onConfirm={handleConfirm}
        onCancel={onClose}
      />
    </Modal>
  )
}
export default React.memo(ConfigModal)

```

## High-Level Overview

This file (`index.tsx`) is located at `web/app/components/app/configuration/config-var/config-modal` and contains 126 lines of code.

## Detailed Code Analysis

### Dependencies (24)

- `'../config-select'`
- `'../config-string'`
- `'../modal-foot'`
- `'../select-type-item'`
- `'./style.module.css'`
- `'@/app/components/base/modal'`
- `'@/app/components/base/toast'`
- `'@/context/debug-configuration'`
- `'@/models/debug'`
- `'@/utils/var'`
- `'react'`
- `'react-i18next'`
- `'use-context-selector'`
- `ConfigContext`
- `ConfigSelect`

*...and 9 more imports*

## Keywords and Identifiers

This file defines or uses 20 significant identifiers. See `index.tsx_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `web/app/components/app/configuration/config-var/config-modal/`
- See folder index: `web/app/components/app/configuration/config-var/config-modal/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3970 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
