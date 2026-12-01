name: Bundle standalone WOFF2 assets
on:
  workflow_dispatch:
  push:
    paths:
      - '.github/workflows/package-fonts.yml'
permissions:
  contents: write
jobs:
  package:
    runs-on: ubuntu-latest
    steps:
      - name: Extract verified OFL font payloads with Python standard library
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
        run: |
          python3 - <<'PY'
          import os, json, base64, hashlib, re, urllib.request
          root = 'https://api.github.com/repos/' + os.environ['GH_REPO']
          def api(path, method='GET', data=None):
              body = None if data is None else json.dumps(data).encode()
              req = urllib.request.Request(root + path, data=body, method=method,
                  headers={'Authorization': 'Bearer ' + os.environ['GH_TOKEN'],
                           'Accept': 'application/vnd.github+json',
                           'Content-Type': 'application/json',
                           'X-GitHub-Api-Version': '2022-11-28'})
              with urllib.request.urlopen(req) as res:
                  return json.load(res)
          head = api('/git/ref/heads/main')['object']['sha']
          commit = api('/git/commits/' + head)
          tree_sha = commit['tree']['sha']
          entries = api('/git/trees/' + tree_sha + '?recursive=1')['tree']
          families = {'inter', 'montserrat', 'bebasneue', 'archivoblack',
              'playfairdisplay', 'cinzel', 'oswald', 'spacegrotesk', 'syne',
              'notonastaliqurdu', 'amiri'}
          changes, saved = [], {}
          pattern = re.compile(r'url\(\s*[\'\"]?data:font/woff2;base64,([A-Za-z0-9+/=\s]+)[\'\"]?\s*\)')
          updated = 0
          for entry in entries:
              path = entry['path']
              family = path.removesuffix('.css')
              if family not in families or not path.endswith('.css'):
                  continue
              blob = api('/git/blobs/' + entry['sha'])
              css = base64.b64decode(blob['content']).decode()
              def extract(match):
                  binary = base64.b64decode(match.group(1))
                  if binary[:4] != b'wOF2':
                      raise ValueError('Font payload is not valid WOFF2')
                  digest = hashlib.sha256(binary).hexdigest()[:16]
                  name = 'fonts/' + family + '-' + digest + '.woff2'
                  if name not in saved:
                      asset = api('/git/blobs', 'POST', {'encoding': 'base64',
                          'content': base64.b64encode(binary).decode()})
                      saved[name] = asset['sha']
                      changes.append({'path': name, 'mode': '100644',
                          'type': 'blob', 'sha': asset['sha']})
                  return "url('" + name + "')"
              rewritten, count = pattern.subn(extract, css)
              if count:
                  asset = api('/git/blobs', 'POST', {'encoding': 'utf-8', 'content': rewritten})
                  changes.append({'path': path, 'mode': '100644', 'type': 'blob', 'sha': asset['sha']})
                  updated += 1
          if not changes:
              print('Standalone assets are already packaged; no changes required.')
          else:
              if updated != len(families):
                  raise ValueError('Expected all eleven font stylesheets')
              tree = api('/git/trees', 'POST', {'base_tree': tree_sha, 'tree': changes})
              new = api('/git/commits', 'POST', {'message': 'Bundle standalone OFL WOFF2 font assets',
                  'tree': tree['sha'], 'parents': [head]})
              api('/git/refs/heads/main', 'PATCH', {'sha': new['sha'], 'force': False})
              print('Bundled', len(saved), 'standalone WOFF2 assets and updated', updated, 'local stylesheets.')
          PY
