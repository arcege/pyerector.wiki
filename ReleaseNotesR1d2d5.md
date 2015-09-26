# Downloads

# Major changes

## Issues

  * Issue 35 (on Google Code)

## Other fixes/enhancements

  * Exclusions handle usedefaults better; usedefaults=False, add vcs names, usedefaults=None, nothing added.
  * Fix vcs.base.Base.vcs\_check to search each directory for a vcs before moving up to prevent nfs mount issues.
  * Small redesign of the Egg task internals.