.. _latest:

ChangeLog for Stack-In-A-Box (latest)
=====================================

New
---
- Add ``forward_regex_groups`` to let individual service methods
  receive capture groups from the route match.

Breaking Changes
----------------
- Refactored the Utility APIs to have a consistent interface so one can
  switch just by changing the imports. Previously the utility being supported
  had its name in the methods, thus requiring more significant code changes
  if one decided to change utilities.
- Moved the HelloService example from stackinabox proper to the test suite

Fixed
-----
- Fixed the project setup to detect when optional dependencies are installed
  and advertise itself appropriately.
