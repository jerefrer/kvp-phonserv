# Phonetic API server for KVP

Small python http API server for KVP (Khyentse Vision Project) phonetics


## install

```sh
$ pip3 install -U flask flask-cors botok bophono
$ npm install
```

## run

```sh
$ npm run dev
```

## test

visit `'http://localhost:5000/` or use the API through CLI:

```sh
$ curl 'http://localhost:5000/segment' -d 'str=གང་གི་བློ་གྲོས་'
```

## production (ionos)

The `kvp-phonserv` systemd service runs gunicorn from a venv at
`/home/deploy/venvs/kvp-phonserv`, outside this folder so a deploy (rsync)
never touches it. A drop-in, `/etc/systemd/system/kvp-phonserv.service.d/venv.conf`,
replaces the unit's `ExecStart` with that gunicorn.

`bophono` is NOT the PyPI release: the venv loads the `KVP-updates` branch
deployed to `/home/deploy/bophono` through a `kvp-bophono.pth` file in its
site-packages. A `pip install -e` of that checkout fails (its `setup.py` needs
`pkg_resources`), and the PyPI 0.2.0 gives different phonetics.

Rebuild (as `deploy`), e.g. after a Python upgrade:

```sh
V=~/venvs/kvp-phonserv
python3 -m venv $V
$V/bin/pip install -c ~/venvs/kvp-phonserv-constraints.txt flask flask-cors botok tibetan-sanskrit-transliteration gunicorn
echo /home/deploy/bophono > "$($V/bin/python -c 'import sysconfig; print(sysconfig.get_paths()["purelib"])')/kvp-bophono.pth"
```

then, as root, `systemctl restart kvp-phonserv`.

## TODO

For word splitting, from THL phonetics app
- single syllable + pa/ba/po/bo/mo (not "ma" as it is often a negative) makes a word
- "ma" + single syllable + pa/ba makes a word (ex. "ma bcos pa")
- single syllable + med/ldan/bral/bya/can makes a word, unless followed by pa/ba.