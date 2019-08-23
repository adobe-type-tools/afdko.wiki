<table>
    <thead>
        <tr>
            <th colspan=2 rowspan=2></th>
            <th><a href="https://ci.appveyor.com/project/adobe-type-tools/afdko">AppVeyor</a></th>
            <th colspan=2><a href="https://travis-ci.org/adobe-type-tools/afdko">Travis CI</a></th>
            <th colspan=2><a href="https://circleci.com/gh/adobe-type-tools/afdko">CircleCI</a></th>
            <th colspan=3><a href="https://dev.azure.com/adobe-type-tools/afdko/_build">Azure Pipelines</a></th>
        </tr>
        <tr>
            <td>Windows</td>
            <td>macOS</td>
            <td>Linux</td>
            <td>macOS</td>
            <td>Linux</td>
            <td>Windows</td>
            <td>macOS</td>
            <td>Linux</td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>Coverage checking</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td colspan=2>Static code analysis</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=2>Integration<br>tests</td>
            <td>py36</td>
            <td>✅</td>
            <td>✅</td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>py37</td>
            <td></td>
            <td></td>
            <td></td>
            <td>✅</td>
            <td>✅</td>
            <td>🔄</td>
            <td>🔄</td>
            <td>🔄</td>
        </tr>
        <tr>
            <td rowspan=3><code>wheel</code><br> deployment</td>
            <td>win64</td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>mac</td>
            <td></td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>linux</td>
            <td></td>
            <td></td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td colspan=2><code>sdist</code> deployment</td>
            <td></td>
            <td>✅</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

> ✅enabled<br>
🔄work in progress