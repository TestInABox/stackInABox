.. _service:

Services
========

.. currentmodule:: stackinabox.services.service
.. autoclass:: StackInABoxService
    :members:

Passing path captures to a handler
----------------------------------

Pass ``forward_regex_groups=True`` when registering a method to receive
the matching path's capture groups after ``headers``. The handler still
receives the original URI, including its query string.

.. doctest::

    >>> import re
    >>> from stackinabox.services.service import StackInABoxService
    >>> def get_book(self, request, uri, headers, book_id):
    ...     return (200, headers, book_id)
    >>> library = StackInABoxService('library')
    >>> books = re.compile(r'^/books/(\d+)$')
    >>> library.register('GET', books, get_book, forward_regex_groups=True)
    >>> library.request('GET', None, '/books/42?format=text', {})
    (200, {}, '42')

Captures are positional, in the order of the opening parentheses.
This includes named groups. An optional group that did not match
contributes ``None``. Use a non-capturing group such as ``(?:...)``
to group a pattern without adding an argument. Other methods on the
same route keep their original signature unless they also opt in.
