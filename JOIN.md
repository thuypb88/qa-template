# Join the parts of dq-workbench 0.1.0rc7

Each archive is split because GitHub refuses larger files in a browser upload. One part alone cannot be opened.
Download all parts of your system into one folder, open a terminal there, and run the commands.

## Windows (Command Prompt, `cmd`)

```text
copy /b dq-workbench-0.1.0rc7-windows-x64.zip.part1+dq-workbench-0.1.0rc7-windows-x64.zip.part2 dq-workbench-0.1.0rc7-windows-x64.zip
certutil -hashfile dq-workbench-0.1.0rc7-windows-x64.zip SHA256
```

The second command must show:

```text
52f2e54bb6070ea233362ff36ba334407639dbf75343719dab7704befd5795c0
```

## Linux

```bash
cat dq-workbench-0.1.0rc7-linux-x64.tar.gz.part* > dq-workbench-0.1.0rc7-linux-x64.tar.gz
sha256sum dq-workbench-0.1.0rc7-linux-x64.tar.gz
```

The second command must show:

```text
6dc7e958601f9ccc724eea451fa4a8c08269a10dfcbe21941dad147ef051fc77
```

If the value is different, a part is missing or damaged: download the parts again.
Then unpack the archive and follow `START.md` in it.
