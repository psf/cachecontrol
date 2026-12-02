..
  SPDX-FileCopyrightText: SPDX-FileCopyrightText: 2015 Eric Larson

  SPDX-License-Identifier: Apache-2.0

====================
 Using CacheControl
====================

.. important::

    You **must** read the :doc:`security` page before using CacheControl.

CacheControl assumes you are using a `requests.Session` for your
requests. If you are making ad-hoc requests using `requests.get` then
you probably are not terribly concerned about caching.

There are two ways to use CacheControl: via the ``CacheControl`` helper
function or by mounting ``CacheControlAdapter`` directly.


Helper Function (``CacheControl``)
==================================

The easiest way to enable caching on a session is to call the
``CacheControl`` function. Here is an example: ::

  import requests
  import cachecontrol

  sess = cachecontrol.CacheControl(requests.Session())
  resp = sess.get('http://google.com')

This uses the default cache store, a thread safe in-memory dictionary.

``CacheControl`` is a helper function with a CamelCase name. It mutates
the provided ``requests.Session`` in place by mounting
``CacheControlAdapter`` for ``'http://'`` and ``'https://'`` and returns
that same session object.

.. warning::

    Calling ``CacheControl(sess)`` overwrites any adapters already
    mounted for ``'http://'`` and ``'https://'`` on ``sess``. If you
    have custom transport adapters mounted on those prefixes, configure
    or subclass ``CacheControlAdapter`` directly instead.


Adapter
=======

The other way to use CacheControl is via a requests `Transport
Adapter`_.

Here is how the adapter works: ::

  import requests
  import cachecontrol

  sess = requests.Session()
  sess.mount('http://', cachecontrol.CacheControlAdapter())

  resp = sess.get('http://google.com')


Under the hood, the ``CacheControl`` helper function mentioned above
mounts a ``CacheControlAdapter`` for ``'http://'`` and ``'https://'``
and returns the session.


Use a Different Cache Store
===========================

Both the ``CacheControl`` helper function and the
``CacheControlAdapter`` class allow providing a custom cache store
object for storing your cached data. Here is an example using the
provided `FileCache` from CacheControl: ::

  import requests

  from cachecontrol import CacheControl

  # NOTE: This requires filelock be installed
  from cachecontrol.caches import FileCache

  sess = CacheControl(requests.Session(),
                      cache=FileCache('.webcache'))


The `FileCache` will create a directory called `.webcache` and store a
file for each cached request.



.. _Transport Adapter: http://docs.python-requests.org/en/latest/user/advanced/#transport-adapters
