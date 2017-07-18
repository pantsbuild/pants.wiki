currently, `PANTS_PROFILE` is limited to profiling of the main thread only. in order to profile multi-threaded operations, you'll need to use a profiler that is multithread capable. the best I've found for this is [yappi](https://github.com/sumerc/yappi) (Yet Another Python Profiler).

1) add `yappi` to 3rdparty/python/requirements.txt in your working copy to pull this into the available deps in the pants venv.

2) drop the following snippit into your code:

```
def init_yappi():
  OUT_FILE = '/tmp/pants'

  import atexit
  import yappi

  print('[YAPPI START]')
  yappi.set_clock_type('wall')
  yappi.start()

  @atexit.register
  def finish_yappi():
    print('[YAPPI STOP]')

    yappi.stop()

    print('[YAPPI WRITE]')

    stats = yappi.get_func_stats()

    for stat_type in ['pstat', 'callgrind', 'ystat']:
      print('writing {}.{}'.format(OUT_FILE, stat_type))
      stats.save('{}.{}'.format(OUT_FILE, stat_type), type=stat_type)

    print('\n[YAPPI FUNC_STATS]')

    print('writing {}.func_stats'.format(OUT_FILE))
    with open('{}.func_stats'.format(OUT_FILE), 'wb') as fh:
      stats.print_all(out=fh)

    print('\n[YAPPI THREAD_STATS]')

    print('writing {}.thread_stats'.format(OUT_FILE))
    tstats = yappi.get_thread_stats()
    with open('{}.thread_stats'.format(OUT_FILE), 'wb') as fh:
      tstats.print_all(out=fh)

    print('[YAPPI OUT]')
```

3) call `init_yappi()` in `pants_exe.py` or wherever makes sense.

4) load whichever of the profile formats you prefer in your visualizer/reporting tool of choice (I like QCacheGrind for this).