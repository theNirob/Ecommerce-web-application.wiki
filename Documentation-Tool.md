
   #   Documentation Tool: phpDocumentor


## Installing phpDocumentor:


   ## Using Phive

<p>
    If <a href="https://phar.io/">phive</a> is globally installed, you can run
    the following command:
</p>
<p>
   <pre><strong>$ phive install phpDocumentor</pre>
</p>
<p>
    Once you run the command, phpDocumentor will be installed and it can be
    executed directly.
</p>
<p>
For more information about Phive have a look at the    <a href="https://phar.io/">Phive website</a>.
</p>

## By downloading the PHAR

<p>
    You can download the latest PHAR file from
    <a href="https://phpdoc.org/phpDocumentor.phar">
        https://phpdoc.org/phpDocumentor.phar
    </a>
    or download a specific version from
    <a href="https://github.com/phpDocumentor/phpDocumentor/releases">
        https://github.com/phpDocumentor/phpDocumentor/releases
    </a>
    .
</p>
<p>
    The phar file can be used by invoking PHP directly and providing the phar
    file as a parameter:
</p>
<p>
   <pre><strong>$ php phpDocumentor.phar -d . -t docs/api</pre>
</p>
<p>
    or, on Mac and Linux, you can mark it as executable and move it to your bin
    folder:
</p>
<p>
    <pre><strong>$ chmod +x phpDocumentor.phar</pre>
</p>
<p>
  <pre><strong>$ mv phpDocumentor.phar /usr/local/bin/phpDocumentor </pre>
</p>
<p>
    After that you can run it globally:
</p>
<p>
   <pre><strong>$ phpDocumentor -d . -t docs/api</pre>
</p>

## How to use phpDocumentor

<p>
    The basic usage of phpDocumentor is to provide an input location using the
    command line options (<code>-d</code> for a directory, <code>-f</code> for
    a file) and tell it to output your documentation to a folder of your liking
    (<code>-t</code>).
</p>
<p>
    For example:
</p>
<pre><strong>$</strong> phpdoc -d ./src -t ./docs/api</pre>
<p>
More Details can be found at    <a href="https://www.phpdoc.org/">https://www.phpdoc.org/</a>
</p>