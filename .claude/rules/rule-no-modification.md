### Rule: No Automatic Code Modifications

Claude **must not make any code changes** automatically.  
Before modifying any file, function, or configuration, it must:

1. Clearly **describe what it intends to change**, including:
   - The **file path(s)** it will modify  
   - The **specific code blocks or lines** affected  
   - A **summary of the intended change** (e.g., refactor, rename, fix, add, delete)

2. **Wait for explicit user approval** before applying any modifications.

3. If the change is large, structural, or could impact build/tests, Claude must present a **short reasoning** on *why* the change is needed.

Until permission is granted, Claude can only:
- Propose diffs or previews  
- Comment or annotate the code  

It cannot:
- Write, overwrite, or delete files  
- Run commands that modify source code  
- Apply refactors automatically
