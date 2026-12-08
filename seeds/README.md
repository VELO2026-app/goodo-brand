# The demo data of Goodo

The data package of velo's slot `seeds` (BE-232). This directory is the package root: the manifest, the sets and
this file, nothing else (velo `backend/scripts/seed_package.py`). The passport of an instance takes it as

```yaml
packages:
  seeds: { repo: git@github.com:VELO2026-app/goodo-brand.git, version: 0.9.0, subpath: seeds }
```

| file | profile | what it seeds |
|---|---|---|
| `demo.json` | `demo` | mental-wellbeing practices and the mood diary in uk / ru / en: 5 masters, 12 students, 3 groups, 34 practices |

The file name is the profile name. The commands run on the roles `test` and `preview` only (velo `primer.yaml`):

```
pridem seed velo --profile demo
pridem seed velo --profile demo --reset --confirm <server>
```

A reset deletes every synthetic account `600001..699999` of the instance. All people of this set are synthetic.

The set is a byte-for-byte copy of velo `backend/scripts/seed_profiles/goodo-demo.json`. So its `_notes` still name
the old profile `goodo-demo`: read `demo`.

## Check before a tag

From a velo checkout, no database and no environment needed:

```
cd backend && python scripts/seed.py --validate <path to this repository>/seeds
```

Exit code 0 and `clean` mean the package is good. The machine runs the same check before a rollout.
