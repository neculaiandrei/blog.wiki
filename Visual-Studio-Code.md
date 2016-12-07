Visual Studio Code face parte din gama de produse Microsoft. Deși au nume asemănătoare, Visual Studio Code este un produs diferit față de Visual Studio.
Din primele deosebiri, se observă atât faptul că este cross-platform, cât și că este considerabil mai mic. Totodată, este *open-source*.

Visual Studio Code, se dorește o alternativă la editoarele web deja existente (Sublime, Atom Brackets).

Totodată, se află la granița între un editor text și un IDE. În poza alăturată se observă cum VSCode se comportă diferit față de un editor text sau un IDE.

![VSCode](https://s18.postimg.org/rh97n1so9/Capture.png)

Pentru realizarea aplicației, am folosit exclusiv VSCode.

Câteva feature-uri ce au ajutat la alegerea acestuia au fost:
- [Debugger Node.js integrat.](https://code.visualstudio.com/Docs/editor/debugging#_node-debugging)
- [Suport Git integrat.](https://code.visualstudio.com/Docs/editor/versioncontrol)
- [Cli integrat.](https://code.visualstudio.com/docs/editor/integrated-terminal)

```
{
  "type": "node",
  "request": "attach",
  "name": "Attach to Process",
  "port": 5858,
  "restart": true,
  "sourceMaps": true,
  "outDir": "${workspaceRoot}\\dist"
}
```
Dedesubt, am atașat configurarea din VSCode pentru folosirea debugger-ului Node.
De observat, cum acesta folosește source maps-urile din codul Javascript compilat, pentru a ști ce linie de cod se referă.