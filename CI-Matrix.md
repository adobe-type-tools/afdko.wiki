<table>
    <thead>
        <tr>
            <th colspan=2 rowspan=2></th>
            <th>AppVeyor</th>
            <th colspan=2>Travis CI</th>
            <th colspan=2>CircleCI</th>
        </tr>
        <tr>
            <td>Windows</td>
            <td>macOS</td>
            <td>Linux</td>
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
        </tr>
        <tr>
            <td colspan=2>Static code analysis</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>✅</td>
        </tr>
        <tr>
            <td rowspan=2>Integration<br>tests</td>
            <td>py36</td>
            <td>✅</td>
            <td>✅</td>
            <td>✅</td>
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
        </tr>
        <tr>
            <td rowspan=3><code>wheel</code><br> deployment</td>
            <td>win64</td>
            <td>✅</td>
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
        </tr>
        <tr>
            <td>linux</td>
            <td></td>
            <td></td>
            <td>✅</td>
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
        </tr>
    </tbody>
</table>