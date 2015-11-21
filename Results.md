## Results

Note that "OK" doesn't mean "no issues", it means there has been at
least one attempt at fuzzing, and that there are currently no
**known** issues.

<table>
  <thead>
    <tr>
      <td>Plugin</td>
      <td>Status</td>
      <td>Patch</td>
      <td>Results</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/jibsen/brieflz">BriefLZ</a></td>
      <td>OK</td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/google/brotli">Brotli</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://libbsc.com/">BSC</a></td>
      <td>Vulnerable</td>
      <td></td>
      <td>
        <ul>
          <li><a href="https://extrememoderate.wordpress.com/2015/11/16/fuzz-testing-compressors/">m^2 has had some results</a></li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="http://bzip.org/">bzip2</a></td>
      <td>OK</td>
      <td><a href="https://github.com/nemequ/compfuzz/tree/master/libraries/bzip2/patches">Patch</a></td>
      <td>
        <ul>
          <li>Hanno Böck has done <a href="https://fuzzing-project.org/software.html">some testing</a></li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="http://compressme.net/">CRUSH</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/fusiyuan2010/CSC">CSC</a></td>
      <td>Vulnerable</td>
      <td></td>
      <td>
        <ul>
          <li>Lots of issues found and <a href="https://github.com/fusiyuan2010/CSC/issues/7">reported</a>, awaiting fixes.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="https://github.com/centaurean/density">DENSITY</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://bitbucket.org/attila_afra/doboz">Doboz</a></td>
      <td>Vulnerable</td>
      <td></td>
      <td>
        <ul>
          <li>Issue found and reported on 2015-11-21, awaiting a fix.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="https://github.com/davidcatt/FastARI">FastARI</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://fastlz.org/">FastLZ</a></td>
      <td>OK</td>
      <td></td>
      <td>
        <ul>
          <li>One cycle completed as part of the effort to test Squash's plugins</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="https://github.com/google/gipfeli">Gipfeli</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/atomicobject/heatshrink">Heatshrink</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://cyan4973.github.io/lz4/">LZ4</a></td>
      <td>OK</td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://liblzf.plan9.de/">LZF</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://liblzg.bitsnbites.eu/">LZG</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/richgel999/lzham_codec/">LZHAM</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://en.wikipedia.org/wiki/LZJB">LZJB</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://tukaani.org/xz/">LZMA</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://www.oberhumer.com/opensource/lzo/">LZO</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/coderforlife/ms-compress/">ms-compress</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://ncompress.sourceforge.net/">ncompress</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/johnezang/pithy">Pithy</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="http://www.quicklz.com/">QuickLZ</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://google.github.io/snappy/">Snappy</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/ShaneWF/wflz">wfLZ</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://bitbucket.org/tkatchev/yalz77">yalz77</a></td>
      <td>OK</td>
      <td></td>
      <td>
        <ul>
          <li>Several issues found, <a href="https://bitbucket.org/tkatchev/yalz77/commits/07b5d3df427e981ee5cfb25094af1b731b14ed44">fixed</a>.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="http://zlib.net/">zlib</a></td>
      <td>OK</td>
      <td><a href="https://github.com/nemequ/compfuzz/tree/master/libraries/zlib/patches">Patch</a></td>
      <td>
        <ul>
          <li>Hanno Böck has done <a href="https://fuzzing-project.org/software.html">some testing</a></li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="https://github.com/Dead2/zlib-ng/">zlib-ng</a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td><a href="https://github.com/richox/libzling">zling</a></td>
      <td>Vulnerable</td>
      <td><a href="https://github.com/nemequ/compfuzz/tree/master/libraries/zling/patches">Patch</a></td>
      <td>
        <ul>
          <li><a href="https://github.com/richox/libzling/issues/10">richox/libzling#10</a></li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="http://mattmahoney.net/dc/zpaq.html">zpaq</a></td>
      <td>OK</td>
      <td></td>
      <td>
        <ul>
          <li>Several issues found, <a href="https://github.com/zpaq/zpaq/commit/176df1f453a9bcebc794bb928e5aff1c9e9d5585">fix released</a>.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td><a href="https://github.com/Cyan4973/zstd">zstd</a></td>
      <td>OK</td>
      <td></td>
      <td>
        <ul>
          <li>Some issues have been found, which have been <a href="https://github.com/Cyan4973/zstd/commit/8f86c700cdb9190901613124100c9be4c6e69827">fixed</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>