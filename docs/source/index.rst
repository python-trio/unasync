=======
unasync
=======

The unasync project's goal is to produce a `permissively licensed <https://github.com/python-trio/unasync/blob/master/LICENSE>`__,
tool that gives you the ability to transform your
asynchronous code into synchronous code.

---------------------
Why are we doing it ?
---------------------

You can find the whole discussion `here <https://github.com/urllib3/urllib3/pull/1335/>`__.

In short the TLDR; version is, Unasync gives you the ability to transform your asynchronous code
placed in **_async** directory into into synchronous code and put it in directory named **_sync**  i.e

.. code-block:: python

   async def f():
      return await 1


will be transformed and placed in directory **_sync**

.. code-block:: python

   def f():
      return 1

------------
Installation
------------

::

    pip install unasync

-----
Usage
-----

To use the unasync project you need to install the package and then create a **_async** folder where you will place the asynchronous code that you want to transform into synchronous code.

And then in your :code:`setup.py` place the following code.

.. code-block:: python

    import unasync

    setuptools.setup(
        ...
        cmdclass={'build_py': unasync.cmdclass_build_py()},
        ...
    )

Then create a file **pyproject.toml** in the root of your project and mention **unasync** as one of your build dependency.

.. code-block:: text

    [build-system]
    requires = ["setuptools>=40.6.2", "wheel", "unasync"]
    build-backend = "setuptools.build_meta"

And when you will build your package you will get your synchronous code in **_sync** folder.

If you'd like to customize where certain rules are applied you can pass
customized :code:`unasync.Rule` instances to :code:`unasync.cmdclass_build_py()`

.. code-block:: python

    import unasync

    setuptools.setup(
        ...
        cmdclass={'build_py': unasync.cmdclass_build_py(rules=[
            # This rule transforms files within 'ahip' -> 'hip'
            # instead of the default '_async' -> '_sync'.
            unasync.Rule("/ahip/", "/hip/"),

            # This rule's 'fromdir' is more specific so will take precedent
            # over the above rule if the path is within /ahip/tests/...
            # This rule adds an additional token replacement over the default replacements.
            unasync.Rule("/ahip/tests/", "/hip/tests/", additional_replacements={"ahip": "hip"}),
        ])},
        ...
    )

---------------------------
Usage outside of setuptools
---------------------------

To convert a test suite without building a package, run this script from
the directory containing ``tests/``. Pass file names as strings to
``unasync_files``. The rule below maps ``tests/client/test_api.py`` to
``tests_sync/client/test_api.py`` and replaces the name ``ahip`` with ``hip``.

.. code-block:: python

    from pathlib import Path

    import unasync

    files = [str(path) for path in Path("tests").rglob("*.py")]
    unasync.unasync_files(
        files,
        rules=[
            unasync.Rule("tests/", "tests_sync/", additional_replacements={"ahip": "hip"}),
        ],
    )

Use ``"tests/"`` for these relative paths. A leading slash in
``"/tests/"`` would still match the directory name, but the literal path
replacement would fail and the converted code would overwrite the input file.


.. toctree::
   :maxdepth: 2

   history.rst

====================
 Indices and tables
====================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
* :ref:`glossary`
