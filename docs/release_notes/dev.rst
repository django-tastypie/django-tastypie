dev
===

The current in-progress version. Put your notes here so they can be easily
copied to the release notes for the next release.

Major changes
-------------

Bugfixes
--------

* #1535, #1708 When a ``ValidationError`` reaches ``wrap_view``, the ``error`` value in
  the response is once again a list of messages, as it was before 0.11.1, rather
  than a string containing the Python representation of that list. Each message
  is still HTML-escaped. Clients that parse the old string will need updating.

