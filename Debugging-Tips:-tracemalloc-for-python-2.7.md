tracemalloc is a memory allocation tracer that allows you to correlate memory allocation with specific lines of code. it's part of the stdlib in python3.x, but it started as a python2.x project. the version for python2.x requires patching and rebuilding the interpreter. this is a recipe for building a tracemalloc-capable interpreter and utilizing that to get a handle on where memory allocation is happening.

1) `git clone https://github.com/haypo/pytracemalloc`

2) fetch and run [this script](https://raw.githubusercontent.com/kwlzn/python-build/bb5c9df6d2d9bdaa7c7484f8c8ca4aac5fbfddb3/build_tracemalloc_python2.7.10_osx_10.11.sh) to build a tracemalloc-capable 2.7.10 interpreter on OSX (be sure to adjust `$PYTRACEMALLOC_ROOT` accordingly)

3) once that's built, unzip the produced tarball into `/opt/pytracemalloc` (or a path of your choosing - just be sure to edit the code snippit below accordingly).

4) then you can inject the following code snippit into the bit of code you want to monitor:

```

def begin_dumping_mem_stats():
  import os, sys, time, threading
  print('executable is {}'.format(sys.executable))
  sys.path.append('/opt/pytracemalloc/lib/python2.7/site-packages')
  import tracemalloc

  class MemStatsDumper(threading.Thread):
    def __init__(self, frames=12, period=5, limit=20, group_by='traceback'):
      super(MemStatsDumper, self).__init__()
      self.daemon = True
      self._frames = frames
      self._period = period
      self._limit = limit
      self._group_by = group_by

    def setup(self):
      print('starting tracemalloc({}) @ {} intervals'.format(self._frames, self._period))
      tracemalloc.start(self._frames)

    def run(self):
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

  m = MemStatsDumper()
  m.setup()
  m.start()
```

5) run a `git clean -fdx` in the `pants` repo to erase the old venv (and any linkages to old python interpreters).

6) run `PY=/opt/pytracemalloc/bin/python2.7 ./pants ...` to execute pants with the tracemalloc-capable interpreter.