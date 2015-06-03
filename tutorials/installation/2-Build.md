## How to Configure and Build Skinware

First, download the latest version of Skinware:

```bash
$ git clone https://github.com/maclab/skinware.git
$ cd skinware
```

Skinware is based on autotools, therefore its configuration, build and installation are done the standard autotools
way.  Until we provide distributable archives, you would need relatively recent autotools to generate the configure
script.

```bash
$ autoreconf -i
```

With this step out of the way, we need to configure Skinware.  If you have followed the instructions to install
the [[prerequisites | 1-Prerequisites]], you could use the default configuration:

```bash
$ ./configure
```

You may be interested in checking `./configure --help` out for the parameters.

To build Skinware, simply issue:

```bash
$ make
```

---

Next: See [[how to install | 3-Install]].
