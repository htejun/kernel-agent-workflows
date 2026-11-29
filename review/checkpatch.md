# Checkpatch

- **Load when:** running scripts/checkpatch.pl on patches, or deciding what
  to do about a checkpatch warning.
- **Parameters:** `$WIDTHS`
- **Depends on:** [patches/line-widths](../patches/line-widths.md)

## Procedure
1. From the top of the kernel tree, run checkpatch on the commits of the
   patchset. It reads them from git and needs no patch files:

   ```
   scripts/checkpatch.pl -g <base>..HEAD
   ```

2. For patch files, such as a received patchset, pass them all in one
   call: `scripts/checkpatch.pl <dir>/*.patch`. Feed a patch file that git
   tracks in the current repository through stdin instead:
   `scripts/checkpatch.pl - < <file>`. checkpatch's git_is_single_file()
   check treats a tracked file as source code, not as a patch, and reports
   bogus errors such as trailing whitespace on blank context lines.
3. Leave out the [ignored warnings](#ignored-warnings) and report the rest
   with the patch each came from. checkpatch is advisory and many of its
   warnings are false positives, so ask before changing a patch for one.

## Reference
### Ignored warnings
- COMMIT_LOG_LONG_LINE, description lines over 75 columns, when the
  description width in `$WIDTHS` is above 75 and the descriptions pass the
  audit of
  [patches/line-widths](../patches/line-widths.md#auditing-a-patchset).
  Pass `--ignore COMMIT_LOG_LONG_LINE` then. The warnings below are set
  aside by hand.
- The commit description style error (GIT_COMMIT_ID) on a reference written
  as `<sha12> ("subject")`
  ([patches/commit-tags](../patches/commit-tags.md#commit-references)),
  the default form, which leaves out the word "commit". The same error also
  reports a wrong ID or a subject that doesn't match the commit, and those
  are real, so it isn't passed to `--ignore`.
- VOLATILE, "Use of volatile is usually wrong", in BPF programs, where
  `const volatile` globals hold values that the loader sets before the
  program runs. Kernel code keeps the warning.
