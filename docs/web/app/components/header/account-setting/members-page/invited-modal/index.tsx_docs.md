# Documentation: index.tsx

## File Metadata
- **Path**: `web/app/components/header/account-setting/members-page/invited-modal/index.tsx`
- **Size**: 4176 bytes
- **Lines**: 99
- **Extension**: `.tsx`
- **Last Modified**: 2025-11-19T02:11:18.250830

## Original Source

```typescript
import { CheckCircleIcon } from '@heroicons/react/24/solid'
import { QuestionMarkCircleIcon, XMarkIcon } from '@heroicons/react/24/outline'
import { useTranslation } from 'react-i18next'
import { useMemo } from 'react'
import InvitationLink from './invitation-link'
import s from './index.module.css'
import Modal from '@/app/components/base/modal'
import Button from '@/app/components/base/button'
import { IS_CE_EDITION } from '@/config'
import type { InvitationResult } from '@/models/common'
import Tooltip from '@/app/components/base/tooltip'

export type SuccessInvationResult = Extract<InvitationResult, { status: 'success' }>
export type FailedInvationResult = Extract<InvitationResult, { status: 'failed' }>

type IInvitedModalProps = {
  invitationResults: InvitationResult[]
  onCancel: () => void
}
const InvitedModal = ({
  invitationResults,
  onCancel,
}: IInvitedModalProps) => {
  const { t } = useTranslation()

  const successInvationResults = useMemo<SuccessInvationResult[]>(() => invitationResults?.filter(item => item.status === 'success') as SuccessInvationResult[], [invitationResults])
  const failedInvationResults = useMemo<FailedInvationResult[]>(() => invitationResults?.filter(item => item.status !== 'success') as FailedInvationResult[], [invitationResults])

  return (
    <div className={s.wrap}>
      <Modal isShow onClose={() => {}} className={s.modal} wrapperClassName='z-20'>
        <div className='flex justify-between mb-3'>
          <div className='
            w-12 h-12 flex items-center justify-center rounded-xl
            bg-white border-[0.5px] border-gray-100
            shadow-xl
          '>
            <CheckCircleIcon className='w-[22px] h-[22px] text-[#039855]' />
          </div>
          <XMarkIcon className='w-4 h-4 cursor-pointer' onClick={onCancel} />
        </div>
        <div className='mb-1 text-xl font-semibold text-gray-900'>{t('common.members.invitationSent')}</div>
        {!IS_CE_EDITION && (
          <div className='mb-10 text-sm text-gray-500'>{t('common.members.invitationSentTip')}</div>
        )}
        {IS_CE_EDITION && (
          <>
            <div className='mb-5 text-sm text-gray-500'>{t('common.members.invitationSentTip')}</div>
            <div className='flex flex-col gap-2 mb-9'>
              {
                !!successInvationResults.length
                  && <>
                    <div className='py-2 text-sm font-Medium text-gray-900'>{t('common.members.invitationLink')}</div>
                    {successInvationResults.map(item =>
                      <InvitationLink key={item.email} value={item} />)}
                  </>
              }
              {
                !!failedInvationResults.length
                  && <>
                    <div className='py-2 text-sm font-Medium text-gray-900'>{t('common.members.failedinvitationEmails')}</div>
                    <div className='flex flex-wrap justify-between gap-y-1'>
                      {
                        failedInvationResults.map(item =>
                          <div key={item.email} className='flex justify-center border border-red-300 rounded-md px-1 bg-orange-50'>
                            <Tooltip
                              selector={`invitation-tag-${item.email}`}
                              htmlContent={item.message}
                            >
                              <div className='flex justify-center items-center text-sm gap-1'>
                                {item.email}
                                <QuestionMarkCircleIcon className='w-4 h-4 text-red-300' />
                              </div>
                            </Tooltip>
                          </div>,
                        )
                      }
                    </div>
                  </>
              }
            </div>
          </>
        )}
        <div className='flex justify-end'>
          <Button
            className='w-[96px] text-sm font-medium'
            onClick={onCancel}
            type='primary'
          >
            {t('common.members.ok')}
          </Button>
        </div>
      </Modal>
    </div>
  )
}

export default InvitedModal

```

## High-Level Overview

This file (`index.tsx`) is located at `web/app/components/header/account-setting/members-page/invited-modal` and contains 99 lines of code.

## Detailed Code Analysis

### Dependencies (18)

- `'./index.module.css'`
- `'./invitation-link'`
- `'@/app/components/base/button'`
- `'@/app/components/base/modal'`
- `'@/app/components/base/tooltip'`
- `'@/config'`
- `'@/models/common'`
- `'@heroicons/react/24/outline'`
- `'@heroicons/react/24/solid'`
- `'react'`
- `'react-i18next'`
- `Button`
- `InvitationLink`
- `Modal`
- `Tooltip`

*...and 3 more imports*

## Keywords and Identifiers

This file defines or uses 16 significant identifiers. See `index.tsx_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `web/app/components/header/account-setting/members-page/invited-modal/`
- See folder index: `web/app/components/header/account-setting/members-page/invited-modal/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 4176 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
