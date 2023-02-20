# Jython Old Fork

Unsupported (friendly) fork of [Jython ](http://jython.org) 2.2 code, to modernize it so it runs under Windows 7 and includes a few 2.3/2.4 standard modules to
aid in backporting scripts to run under 2.2.

This is a quick wiki for some old ports/forks of Jython.

Main things are:

  * See https://hg.sr.ht/~clach04/jython/rev/2.2 for code - [Patched jython 2.2.1](https://github.com/clach04/jython/releases/tag/v2.2.1) for Java 1.4 - support more modern Windows operating systems and Python code; Windows 7, 8 and 10 support, adds libraries to make running code easier (e.g. logging, shlex.split(), optparse/optik, and Decimal) - see patch_jython221.py  for how to build a new jar file
  * [Patched jython 2.5.1](https://github.com/clach04/jython/releases/tag/v2.5.1) for Java 5 - remove PyDoc, pydoc as included with 2.5.1 does NOT work, causing failures with things like [(older) CherryPy release](https://github.com/clach04/cherrypy/releases/v3.8.2_modjy) if it finds a pydoc implementation (it works fine if its missing, it expects it to work if it is present). This was built by hand by removing pydoc.

This used to be hosted at https://bitbucket.org/clach04/jython/ along with pre-built downloads, no longer since Mercurial support was removed.

NOTE code in this repo is not synced (regularly/at-all) with upstream. Upstream could be:

 * https://bitbucket.org/jython/jython
 * http://hg.python.org/
 * https://github.com/jython/jython
 * https://github.com/jythontools/jython
