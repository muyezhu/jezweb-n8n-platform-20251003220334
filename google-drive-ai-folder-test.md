# Google Drive Node - AI Generation for Folder Name

## Summary of Changes

Added AI generation capability (sparkle icon ✨) to the "Folder Name" field in the Google Drive node when:
- Resource is set to "Folder"
- Operation is set to "Create"

## Implementation Details

### Files Modified

1. **packages/nodes-base/nodes/Google/Drive/v2/actions/folder/create.operation.ts**
   - Added `typeOptions: { rows: 2 }` to the folder name field configuration
   - This converts the single-line input to a multi-line text area
   - The AI generation button automatically appears when AI features are enabled

2. **packages/nodes-base/nodes/Google/Drive/v1/GoogleDriveV1.node.ts**
   - Added the same `typeOptions: { rows: 2 }` configuration to the v1 node
   - Ensures consistency across both versions of the Google Drive node

### How It Works

In n8n, text fields can be enhanced with AI generation capabilities by adding the `typeOptions` property with a `rows` value. This:
1. Converts the field from a single-line input to a multi-line text area
2. Automatically enables the AI generation button (sparkle icon) when the AI features are available
3. Allows users to leverage AI to generate or suggest folder names dynamically

### Before and After

**Before:**
```typescript
{
  displayName: 'Folder Name',
  name: 'name',
  type: 'string',
  default: '',
  placeholder: 'e.g. New Folder',
  description: "The name of the new folder. If not set, 'Untitled' will be used.",
}
```

**After:**
```typescript
{
  displayName: 'Folder Name',
  name: 'name',
  type: 'string',
  default: '',
  placeholder: 'e.g. New Folder',
  description: "The name of the new folder. If not set, 'Untitled' will be used.",
  typeOptions: {
    rows: 2,
  },
}
```

## Testing

To test this feature:
1. Open n8n with AI features enabled
2. Add a Google Drive node to your workflow
3. Set Resource to "Folder"
4. Set Operation to "Create"
5. The "Folder Name" field should now display as a multi-line text area with the AI generation button (sparkle icon) visible

## Notes

- The `rows: 2` value was chosen to provide a compact multi-line field suitable for folder names
- This pattern is consistent with other nodes in n8n that have AI generation capabilities
- The feature requires AI capabilities to be enabled in the n8n instance