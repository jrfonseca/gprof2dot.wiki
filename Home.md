# External resources

These external resources are not maintained by gprof2dot author.

## Docker image

Do

    docker run -d -p 5000:5000 --name dotimage xieyanbo/dotimage

and use a browser to access `http://your.host.ip:5000/`

See also:
* https://hub.docker.com/r/xieyanbo/dotimage/
* https://github.com/xyb/dotimage

## Online demo

You can generate and view gprof2dot callgraphs here: [gprof.jlf-hacks.com](http://gprof.jlf-hacks.com)

## Other profiling tools

  * [Google Performance Tools](http://code.google.com/p/google-perftools/wiki/GooglePerformanceTools)

## Other profiling visualization tools

  * [FlameGraph](http://www.brendangregg.com/flamegraphs.html)
  * [KCachegrind](http://kcachegrind.sourceforge.net/)
    * [pyprof2calltree](http://pypi.python.org/pypi/pyprof2calltree/)
  * [gprof filters](http://www.graphviz.org/content/resources#generators-and-translators)
  * [RunSnakeRun](http://www.vrplumber.com/programming/runsnakerun/)

## Call-graph generation tools

  * [pycallgraph](http://pycallgraph.slowchop.com/) -- a call graph generator for Python programs.
