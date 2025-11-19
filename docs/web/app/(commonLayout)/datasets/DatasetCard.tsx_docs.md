# Documentation: DatasetCard.tsx

## File Metadata
- **Path**: `web/app/(commonLayout)/datasets/DatasetCard.tsx`
- **Size**: 3772 bytes
- **Lines**: 99
- **Extension**: `.tsx`
- **Last Modified**: 2025-11-19T02:11:17.781825

## Original Source

```typescript
'use client'

import { useContext } from 'use-context-selector'
import Link from 'next/link'
import type { MouseEventHandler } from 'react'
import { useCallback, useState } from 'react'
import { useTranslation } from 'react-i18next'
import cn from 'classnames'
import style from '../list.module.css'
import Confirm from '@/app/components/base/confirm'
import { ToastContext } from '@/app/components/base/toast'
import { deleteDataset } from '@/service/datasets'
import AppIcon from '@/app/components/base/app-icon'
import type { DataSet } from '@/models/datasets'
import Tooltip from '@/app/components/base/tooltip'

export type DatasetCardProps = {
  dataset: DataSet
  onDelete?: () => void
}

const DatasetCard = ({
  dataset,
  onDelete,
}: DatasetCardProps) => {
  const { t } = useTranslation()
  const { notify } = useContext(ToastContext)

  const [showConfirmDelete, setShowConfirmDelete] = useState(false)
  const onDeleteClick: MouseEventHandler = useCallback((e) => {
    e.preventDefault()
    setShowConfirmDelete(true)
  }, [])
  const onConfirmDelete = useCallback(async () => {
    try {
      await deleteDataset(dataset.id)
      notify({ type: 'success', message: t('dataset.datasetDeleted') })
      if (onDelete)
        onDelete()
    }
    catch (e: any) {
      notify({ type: 'error', message: `${t('dataset.datasetDeleteFailed')}${'message' in e ? `: ${e.message}` : ''}` })
    }
    setShowConfirmDelete(false)
  }, [dataset.id])

  return (
    <>
      <Link href={`/datasets/${dataset.id}/documents`} className={cn(style.listItem)}>
        <div className={style.listItemTitle}>
          <AppIcon size='small' className={cn(!dataset.embedding_available && style.unavailable)} />
          <div className={cn(style.listItemHeading, !dataset.embedding_available && style.unavailable)}>
            <div className={style.listItemHeadingContent}>
              {dataset.name}
            </div>
          </div>
          {!dataset.embedding_available && (
            <Tooltip
              selector={`dataset-tag-${dataset.id}`}
              htmlContent={t('dataset.unavailableTip')}
            >
              <span className='px-1 border boder-gray-200 rounded-md text-gray-500 text-xs font-normal leading-[18px]'>{t('dataset.unavailable')}</span>
            </Tooltip>
          )}
          <span className={style.deleteDatasetIcon} onClick={onDeleteClick} />
        </div>
        <div className={cn(style.listItemDescription, !dataset.embedding_available && style.unavailable)}>{dataset.description}</div>
        <div className={cn(style.listItemFooter, style.datasetCardFooter, !dataset.embedding_available && style.unavailable)}>
          <span className={style.listItemStats}>
            <span className={cn(style.listItemFooterIcon, style.docIcon)} />
            {dataset.document_count}{t('dataset.documentCount')}
          </span>
          <span className={style.listItemStats}>
            <span className={cn(style.listItemFooterIcon, style.textIcon)} />
            {Math.round(dataset.word_count / 1000)}{t('dataset.wordCount')}
          </span>
          <span className={style.listItemStats}>
            <span className={cn(style.listItemFooterIcon, style.applicationIcon)} />
            {dataset.app_count}{t('dataset.appCount')}
          </span>
        </div>

        {showConfirmDelete && (
          <Confirm
            title={t('dataset.deleteDatasetConfirmTitle')}
            content={t('dataset.deleteDatasetConfirmContent')}
            isShow={showConfirmDelete}
            onClose={() => setShowConfirmDelete(false)}
            onConfirm={onConfirmDelete}
            onCancel={() => setShowConfirmDelete(false)}
          />
        )}
      </Link>
    </>
  )
}

export default DatasetCard

```

## High-Level Overview

This file (`DatasetCard.tsx`) is located at `web/app/(commonLayout)/datasets` and contains 99 lines of code.

## Detailed Code Analysis

### Dependencies (20)

- `'../list.module.css'`
- `'@/app/components/base/app-icon'`
- `'@/app/components/base/confirm'`
- `'@/app/components/base/toast'`
- `'@/app/components/base/tooltip'`
- `'@/models/datasets'`
- `'@/service/datasets'`
- `'classnames'`
- `'next/link'`
- `'react'`
- `'react-i18next'`
- `'use-context-selector'`
- `AppIcon`
- `Confirm`
- `Link`

*...and 5 more imports*

## Keywords and Identifiers

This file defines or uses 12 significant identifiers. See `DatasetCard.tsx_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `web/app/(commonLayout)/datasets/`
- See folder index: `web/app/(commonLayout)/datasets/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 3772 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
