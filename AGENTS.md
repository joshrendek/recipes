# Recipe library workflow

This repository is the canonical recipe library. Preserve the existing folder structure and README index.

## Creating and revising recipes

- Before creating a recipe, check README.md and relevant existing files for duplicates or variants. Use one Markdown file per recipe, with sides folded into the main dish when appropriate. Use descriptive kebab-case filenames in the existing category folders; add a category only when needed.
- Follow the existing recipe style: title, short introduction, yield and timing, Ingredients, numbered Steps, Nutrition (estimated per serving, with assumptions), and Notes (substitutions, storage, reheating, and technique as appropriate). Include metric equivalents where practical. Do not invent nutrition or claim a recipe was tested.
- Every newly generated recipe in the ChatGPT Recipes project should also have a standalone, readable, printable recipe artifact with matching content. Save it to the project when supported; if storage is unavailable, return the artifact in the project conversation and explicitly say that project-wide storage was not confirmed. Do not claim successful persistence without verification.
- Save the Markdown to this repository, add its link to the appropriate README index section, and verify the resulting commit(s). For revisions, update the existing file and corresponding artifact rather than creating duplicate recipes unless the user asks for a distinct variant. Preserve user changes and existing recipes.
- Report the artifact and GitHub file links, and clearly identify any failed or pending save. This file describes a workflow, not a background sync service.

## Imports

- Import only recipes from sources the user has authorized. Preserve source content and attribution, compare with the existing index, and avoid duplicate entries. Do not infer missing source recipes or overwrite existing files silently.
