<h2>Building McStas McXtrace</h2>

* Use the instructions in the page https://github.com/McStasMcXtrace/McCode to check out an SVN or git working copy. (If you then check out the [mcstas-2.5-release](https://github.com/McStasMcXtrace/McCode/tree/mcstas-2.5-release) branch and build from that, you will get a build which is functionally the same as the released McStas 2.5)
* Use the getdeps_ scripts for a good guess at needed build dependencies, but also have a look at the file BUILD_DEPS.TXT
* Use one of the top-level build scripts to start a build, such as

<pre>
./build_macos_mcstas <version> [extra]
</pre>

* '''&lt;version&gt;''' should be a lower-case versioning label, such as 2.6beta

* '''[extra]''' is an optional flag for the the different build scripts, used in slightly different ways depending on platform, but generally associated with generation of 'meta-packages'


Output from the build scripts will always go to the dist/ folder


<h2>Behind a proxy</h2>
Building McStas McXtrace when behind a proxy server requires an extra build step of specifying the proxy settings.

<h4>Windows</h4>
<pre>
set HTTP_PROXY=http://your_proxy_ip:port
set HTTPS_PROXY=https://your_proxy_ip:port
</pre>

<h4>macOS</h4>
<pre>
set HTTP_PROXY=http://your_proxy_ip:port
set HTTPS_PROXY=https://your_proxy_ip:port
</pre>

<h4>Linux</h4>
<pre>
set HTTP_PROXY=http://your_proxy_ip:port
set HTTPS_PROXY=https://your_proxy_ip:port
</pre>