# actorSchemas/optionsFiles

Generated from the platform's runtime types. Do not edit.

The generic `configuration.options.files` model: an interpolated list of `{ path, content }` files, where `content` is inline text or a file. The ReactAppTriggerActor overlays them onto its project; the AiAgentActor mounts them read-only at `/mnt/files`.

See also: [actorSchemas/codeDir](codeDir.md), [schemas/file](../schemas/file.md).

## actorSchemas/optionsFiles

**Source:** `actorSchemas/optionsFiles.ts`

```typescript
import { z } from 'zod';

// Concrete leaf modules only, never the `../schemas/index.js` barrel: `reactApp.ts` re-exports from
// here, and the barrel reaches back into `reactApp.ts` through `runtime.js` (see the note at the top
// of that file).
import { BIQFileSchema } from '../schemas/file.js';
import { BIQJsonSchemaType } from '../schemas/jsonSchema.js';
import type { BIQArrayJsonSchema } from '../schemas/jsonSchema.js';
import { normalizeCodePath } from './codeDir.js';

/**
 * The generic, actor-type-independent `configuration.options.files` model: an interpolatable list
 * of `{ path, content }` files, where `content` is inline text or a BIQFile handle. Unlike
 * `configuration.codeDir` (see `./codeDir.ts`) it IS interpolated, so `content` is typically
 * `${{ assets["<key>"] }}` or a file from an upstream actor.
 *
 * What an actor does with the files is its own business: the React app overlays them onto its
 * project at build time, the AI Agent mounts them read-only beside its workspace.
 */

/** Maximum number of files in `configuration.options.files`. */
export const MAX_OPTIONS_FILES = 50;

/** An interpolatable options file: inline text OR a BIQFile handle (typically `${{ assets.<key> }}`). */
export const OptionsFileSchema = z.object({
  /** relative path; '/' separates nested folders. Same path rules as codeDir (`normalizeCodePath`) */
  path: z.string().min(1).max(255),
  /** inline text OR a BIQFile handle (typically produced by `${{ assets.<key> }}`) */
  content: z.union([z.string(), BIQFileSchema]),
});

export type OptionsFile = z.infer<typeof OptionsFileSchema>;

/** One path problem in an options-file list, located by the entry's index. */
export interface OptionsFilePathIssue {
  index: number;
  message: string;
}

/**
 * The path rules for an options-file list: every `path` must pass `normalizeCodePath` (relative,
 * '/'-separated, no '.'/'..' or empty segments) and no two entries may share a normalized path.
 * Returns one issue per offending entry, an empty array when the list is clean.
 *
 * Kept as a plain function rather than baked into `OptionsFileSchema` so each consumer decides
 * where it runs: an options schema's `superRefine`, or a runtime re-checking after interpolation.
 */
export function findOptionsFilePathIssues(files: readonly Pick<OptionsFile, 'path'>[]): OptionsFilePathIssue[] {
  const issues: OptionsFilePathIssue[] = [];
  const seen = new Set<string>();
  files.forEach((file, index) => {
    const result = normalizeCodePath(file.path);
    if ('error' in result) {
      issues.push({ index, message: result.error });
      return;
    }
    if (seen.has(result.path)) {
      issues.push({ index, message: `duplicate path '${result.path}' in files` });
    }
    seen.add(result.path);
  });
  return issues;
}

/**
 * The ids of the BIQFiles an options-file list references, deduplicated, in first-seen order.
 * Inline-text entries contribute nothing. Tolerates a non-array (`undefined`, or the `{}` an empty
 * array becomes on a cjson round-trip) by returning an empty list.
 */
export function getOptionsFileIds(files: unknown): string[] {
  if (!Array.isArray(files)) return [];
  const ids = new Set<string>();
  for (const file of files) {
    const content = (file as { content?: unknown } | null)?.content;
    if (content && typeof content === 'object') {
      const id = (content as { id?: unknown }).id;
      if (typeof id === 'string' && id) ids.add(id);
    }
  }
  return [...ids];
}

/** The per-actor wording of the shared `files` editor control. */
export interface OptionsFilesJsonSchemaText {
  title: string;
  description: string;
  pathDescription: string;
  contentDescription: string;
}

/**
 * The JSON-schema fragment that renders `options.files` in the actor Settings pane: a structured
 * array of `{ path, content }` rows. One shape for every actor that carries the option; only the
 * wording (and, when given, the `ui.order`) differs.
 */
export function buildOptionsFilesJsonSchema(text: OptionsFilesJsonSchemaText, order?: number): BIQArrayJsonSchema {
  return {
    type: BIQJsonSchemaType.Array,
    title: text.title,
    description: text.description,
    items: {
      type: BIQJsonSchemaType.Object,
      properties: {
        path: {
          type: BIQJsonSchemaType.String,
          title: 'Path',
          description: text.pathDescription,
        },
        content: {
          type: BIQJsonSchemaType.String,
          title: 'Content',
          description: text.contentDescription,
          ui: {
            options: {
              placeholder: '${{ assets["my-asset"] }}',
            },
          },
        },
      },
      required: ['path'],
    },
    ...(order === undefined ? {} : { ui: { order } }),
  };
}
```
