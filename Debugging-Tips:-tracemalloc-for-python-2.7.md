tracemalloc is a memory allocation tracer that allows you to correlate memory allocation with specific lines of code. it's part of the stdlib in python3.x, but it started as a python2.x project. the version for python2.x requires patching and rebuilding the interpreter. this is a recipe for building a tracemalloc-capable interpreter and utilizing that to get a handle on where memory allocation is happening.

1) first, fetch pytracemalloc from https://github.com/haypo/pytracemalloc

2) copy and run the script to build a tracemalloc-capable 2.7.10 interpreter on OSX (be sure to adjust `$PYTRACEMALLOC_ROOT` accordingly):

```
#!/bin/bash

set -euxo pipefail
umask 022

PYTHON_VERSION="2.7.10"
PYTHON_SRC_URL="https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tgz"
PYTHON_SRC_SHA256="eda8ce6eec03e74991abb5384170e7c65fcd7522e409b8e83d7e6372add0f12a"

OPENSSL_VERSION="1.0.2h"
OPENSSL_SRC_URL="https://www.openssl.org/source/openssl-${OPENSSL_VERSION}.tar.gz"
OPENSSL_SRC_SHA256="1d4007e53aad94a5b2002fe045ee7bb0b3d98f1a47f8b2bc851dcd1c74332919"

ZLIB_VERSION="1.2.8"
ZLIB_SRC_URL="http://zlib.net/zlib-${ZLIB_VERSION}.tar.gz"
ZLIB_SRC_SHA256="36658cb768a54c1d4dec43c3116c27ed893e88b02ecfcb44f2166f9c0b7f2a0d"

READLINE_VERSION="6.3"
READLINE_SRC_URL="ftp://ftp.cwru.edu/pub/bash/readline-${READLINE_VERSION}.tar.gz"
READLINE_SRC_SHA256="56ba6071b9462f980c5a72ab0023893b65ba6debb4eeb475d7a563dc65cafd43"

PYTRACEMALLOC_ROOT="~/debugging_tools/pytracemalloc"


function secure_fetch_and_untar () {
  # Given a URL and SHA, fetch the URL and verify the SHA.
  URL=$1; shift
  SHA=$1; shift
  FILENAME=$(basename $URL)
  $(curl -#kLO $URL)
  [ $(shasum -a 256 $FILENAME | cut -f1 -d' ') == "$SHA" ]
  $(tar xzf $FILENAME)
}


SANDBOX=$(mktemp -d /tmp/python.XXXXXX)
pushd "$SANDBOX"
  echo "building readline"
  secure_fetch_and_untar $READLINE_SRC_URL $READLINE_SRC_SHA256
  READLINE_PREFIX="${SANDBOX}/readline"
  pushd "readline-${READLINE_VERSION}"
    ./configure --disable-shared --enable-static --prefix="${READLINE_PREFIX}"
    make -j8
    make install
  popd
  echo "done building readline"

  echo "building zlib"
  secure_fetch_and_untar $ZLIB_SRC_URL $ZLIB_SRC_SHA256
  ZLIB_PREFIX="${SANDBOX}/zlib"
  pushd "zlib-${ZLIB_VERSION}"
    ./configure --static --prefix="${ZLIB_PREFIX}"
    make -j8
    make install
  popd
  echo "done building zlib"

  echo "building openssl"
  secure_fetch_and_untar $OPENSSL_SRC_URL $OPENSSL_SRC_SHA256
  OPENSSL_PREFIX="${SANDBOX}/openssl"
  pushd "openssl-${OPENSSL_VERSION}"
    ./configure no-shared --prefix="${OPENSSL_PREFIX}" darwin64-x86_64-cc
    make depend
    make -j8
    make install
  popd
  echo "done building openssl"

  echo "building python"
  secure_fetch_and_untar $PYTHON_SRC_URL $PYTHON_SRC_SHA256
  PYTHON_DIR="Python-${PYTHON_VERSION}"
  DIST_NAME="${PYTHON_DIR}-MacOSX"
  PYTHON_PREFIX="${SANDBOX}/${DIST_NAME}"

  pushd "${PYTHON_DIR}"
    # Patch for `pytracemalloc`.
    patch -p1 < ${PYTRACEMALLOC_ROOT}/patches/2.7.10/2.7/pep445.patch

    LDFLAGS="-L../readline/lib -L../zlib/lib -L../openssl/lib" \
      CFLAGS="-I../readline/include -I../zlib/include -I../openssl/include" \
      ./configure --enable-unicode=ucs4 --prefix="${PYTHON_PREFIX}"
    make | tee python_build.result
    grep -A20 "Python build finished, but the necessary bits to build these modules were not found" python_build.result > python_build.missing
    # Ensure `ssl` and `zlib` modules were built.
    grep -vq "ssl" python_build.missing
    grep -vq "zlib" python_build.missing
    make install

    # Install `pytracemalloc`.
    pushd "${PYTRACEMALLOC_ROOT}"
      ${PYTHON_PREFIX}/bin/python2.7 setup.py install
    popd
  popd
  echo "done building python"

  echo "packaging"
  tar czf "${DIST_NAME}.tgz" "${DIST_NAME}"
popd

mv "${SANDBOX}/${DIST_NAME}.tgz" .
rm -rf "${SANDBOX}"
echo "wrote ${DIST_NAME}.tgz"
```

3) once that's built, unzip the tarball into `/opt/pytracemalloc` (or a path of your choosing - just be sure to edit the code snippit below).

4) then you can inject the following code snippit into the bit of code you want to monitor:

```

def begin_dumping_mem_stats():
  print('executable is {}'.format(sys.executable))
  sys.path.append('/opt/pytracemalloc/lib/python2.7/site-packages')
  import tracemalloc
  import time

  class MemStatsDumper(threading.Thread):
    def __init__(self, frames=12, period=30, limit=20, group_by='traceback'):
      super(MemStatsDumper, self).__init__()
      self.daemon = True
      self._frames = frames
      self._period = period
      self._limit = limit
      self._group_by = group_by

    def run(self):
      print('starting tracemalloc({}) @ {} intervals'.format(self._frames, self._period))
      tracemalloc.start(self._frames)
      self._run()

    def _run(self):
      while True:
        self._display_top(self._group_by, self._limit)
        time.sleep(self._period)

    def _display_top(self, group_by, limit):
      snapshot = tracemalloc.take_snapshot()
      top_stats = snapshot.statistics(group_by)
      print('==========================================')
      print('top {} lines'.format(limit))
      for index, stat in enumerate(top_stats[:limit], 1):
        frame = stat.traceback[0]
        filename = os.sep.join(frame.filename.split(os.sep)[-2:])
        print('#{index}: {filename}:{lineno}: {size} KB'
              .format(index=index, filename=filename, lineno=frame.lineno, size=(stat.size / 1024)))
        print('    Trace:')
        for line in stat.traceback.format():
          print('      {}'.format(line))
      other = top_stats[limit:]
      if other:
        size = sum(stat.size for stat in other)
        print('{} other: {} KB'.format(len(other), size / 1024))
      total = sum(stat.size for stat in top_stats)
      print('total allocated size: {} KB'.format(total / 1024))
      print('==========================================')

  MemStatsDumper().start()
```

5) then, run `PY=/opt/pytracemalloc/bin/python2.7 ./pants ...` to execute pants with the tracemalloc-capable interpreter. if using the snippit above, this will produce a periodic report to stdout like:

```
==========================================
top 20 lines
#1: <string>:10: 979801.15332 KB
#2: engine/scheduler.py:588: 841375.117188 KB
#3: engine/scheduler.py:57: 460766.726562 KB
#4: engine/scheduler.py:269: 460766.5 KB
#5: engine/scheduler.py:53: 460744.296875 KB
#6: util/memo.py:41: 337450.34375 KB
#7: engine/scheduler.py:132: 273080.34375 KB
#8: util/memo.py:102: 199680.0 KB
#9: python2.7/posixpath.py:352: 182244.910156 KB
#10: python2.7/posixpath.py:73: 140430.005859 KB
#11: engine/scheduler.py:592: 56094.75 KB
#12: engine/scheduler.py:153: 55376.5 KB
#13: build_graph/address.py:137: 51766.640625 KB
#14: engine/addressable.py:210: 49444.5 KB
#15: engine/scheduler.py:598: 39291.53125 KB
#16: engine/nodes.py:484: 35463.203125 KB
#17: engine/scheduler.py:522: 34860.46875 KB
#18: pywatchman/pybser.py:212: 30580.1445312 KB
#19: python2.7/abc.py:132: 27072.8515625 KB
#20: python2.7/posixpath.py:346: 26346.0117188 KB
3191 other: 481537.102539 KB
total allocated size: 5349553256 KB
==========================================
```