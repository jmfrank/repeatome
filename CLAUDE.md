# Repeatome

Guidance for Claude when working in this repository. Source of the Repeatome
website, a multiomics database linking repetitive DNA to the proteins that bind it.

Items marked **[confirm]** could not be established from the code and need a
maintainer's answer. Replace each marker with the answer once it is known.

## Orientation

This is a Django + PostgreSQL site adapted from
[FPbase](https://github.com/tlambert03/FPbase), a fluorescent protein database.
A lot of FPbase code is still here but unused: spectra, FRET, microscopes, dyes,
BLAST, lineage, the Heroku `Procfile`, and `backend/proteins/models/protein_extra.py`.
Before changing something, check that it is reachable from `backend/config/urls.py`
or `backend/proteins/urls.py`. Many routes there are commented out.

| Path | What it is |
| --- | --- |
| `backend/config/` | Settings (one module per machine), root URLs, WSGI |
| `backend/proteins/` | Main app: models, views, templates, REST API, Algolia index |
| `backend/references/` | Publications and authors |
| `backend/repeatome/` | Users, site-wide templates, middleware |
| `backend/favit/` | User favorites |
| `backend/fpseq/` | Protein sequence helpers; `slugify` from here is used by the models |
| `backend/import_data.py` | Loads the spreadsheets and external data into the database |
| `backend/ec2_scripts/` | Scripts that start the site on EC2 |
| `frontend/src/` | Webpack entry points (`frontend/webpack.config.js`) |
| `frontend/static/` | Committed data files read by pages: network, karyotype, proteomics, microscopy |
| `packages/{network,multi_org_network,karyotype}/src/` | React sources, compiled by the frontend webpack build |
| `packages/src/` | Committed Vite build output. Do not edit by hand |
| `rna_tissue_consensus*.tsv` | RNA expression data, read at request time by `backend/proteins/views/protein.py` |

## Data model

Models are in `backend/proteins/models/`, one file per model.

- `Organism`: the primary key is the NCBI taxonomy ID. `save()` calls NCBI Entrez, so it needs network access.
- `Repeat`: a repeat family, with a unique `name`, an optional `parent_repeat`, an organism and a `dfam_id`.
- `ProteinTF`: a DNA-binding protein. `gene` is not unique. The unique `slug` is built from `UNIPROT` and `gene`, and `save()` fails if either is missing.
- `Motif`: a JASPAR matrix (`motif_id`, such as `MA0001.1`) belonging to a protein.
- `MotifRepeat`: the central link. It holds the enrichment and Q score of one motif in one repeat, keyed by `motif_id` and repeat `name`, not by primary key.
- `Proteomics`: one experiment on a target repeat and protein, with values in JSON fields.
- `Microscopy`: the URL and metadata of an image. The image itself is stored elsewhere.
- `GeneFamily`, `GenomeReferences`, `ProteinComplex`/`ComplexComponent`, `ProteinCollection` (user lists) and `Excerpt`: supporting tables.
- `ProteinRepeats`: older protein to repeat link. Current pages reach repeats through `Motif` and `MotifRepeat`.

`universal_id` on proteins and repeats groups orthologs across organisms, from
OrthoDB. The multi-organism network depends on it.

## Run locally

These steps were checked on Linux with Python 3.13, PostgreSQL 16 and Node 22
(`package.json` asks for Node 23). Run every command from the repository root:
`manage.py` fails from inside `backend/`.

```bash
python3.13 -m venv .venv && source .venv/bin/activate
pip install -r requirements_p13_ubuntu.txt   # requirements_p13_mc4.txt on Apple silicon (not checked)

createdb -U postgres repeatome                # settings expect user postgres on localhost, no password
export DJANGO_SETTINGS_MODULE=config.settings.local
python backend/manage.py migrate              # see "Migrations" below

pnpm install --no-frozen-lockfile             # the lockfile is behind package.json; do not commit the change
pnpm --filter repeatome build
python backend/manage.py runserver
```

- Every page except login and signup needs an account (`LoginRequiredMiddleware`).
  Create one with `python backend/manage.py createsuperuser`.
- For live frontend rebuilds, run `HOT_RELOAD=1 npm run start` next to Django.
  Without `HOT_RELOAD=1` it empties `frontend/dist` and Django returns 404 for the bundles.
- Use the `requirements_p13_*` files. `pyproject.toml`, `uv.lock` and `requirements.txt`
  describe an older, incompatible set (Django below 5). The pre-commit `uv-export` hook
  regenerates `requirements.txt` from that set.
- The requirements files are UTF-16 with CRLF line endings, so `grep` finds nothing in
  them, and editors may convert them silently.

### Migrations

On `main`, the models are ahead of the committed migrations: `Motif`, `MotifRepeat`,
`ProteinComplex` and `Organism.taxonomy_group` have none. After a plain `migrate` on a new
database, the organism and network pages fail. Pull request #69 adds the missing
`0009` migration. Until it is merged, run
`python backend/manage.py makemigrations proteins` locally and do not commit the result.

The team's own setup guide deletes `00*.py` from the `proteins`, `favit` and `references`
migration folders, regenerates them, and rebuilds the database from scratch. So migration files
differ between machines, and the live database may not match the committed ones. Before running
`migrate` on any existing database, compare `python backend/manage.py showmigrations` with the
files. Never commit the deleted or regenerated files as part of another change.

After changing a model, commit its migration in the same pull request.
Check with `python backend/manage.py makemigrations --check --dry-run`.

## Tests

There is no CI workflow, and the suite does not run as a whole. This does work, and needs PostgreSQL
(`pip install pytest pytest-django factory-boy django-test-plus`):

```bash
env -u DJANGO_SETTINGS_MODULE pytest -o addopts= -o filterwarnings=default --create-db backend/fpseq backend/repeatome/users
```

- `-o filterwarnings=default` is needed because `pyproject.toml` turns warnings into errors
  and a deprecated import in `config/settings/test.py` triggers one.
- `backend/proteins/tests/` and `test_end2end.py` are FPbase tests for models that no longer
  exist. They fail on import, so nothing covers the protein, repeat or network pages.
- For a change to those pages, load the affected page while logged in and say that you did.
- `ruff` is configured but reports hundreds of existing errors. Lint only the files you change.

## Importing data

`python backend/import_data.py <command>`; run it with no command to list them (the
list is out of date, so check the `if` chain at the end of the file).

**Commands that delete data. Never run them against a shared or live database without
the maintainer's explicit go-ahead:**

- `reset` deletes every protein, repeat, organism, reference, proteomics, microscopy and
  genome record, then imports again. Records get new IDs, and user collections lose their proteins.
- `update_microscopy` deletes all microscopy records first.
- `delete_user` deletes without asking.

`update` adds to what is there. Input comes from files outside the repository, located by `IMPORT_*`
settings: `satellite_binders_database.xlsx` (sheets `master_proteins`, `repeats`, `reference_genomes`),
the enrichment and Q-score CSVs, `proteomics_data/`, and a microscopy CSV exported from a Google Sheet.
It also calls NCBI Entrez, UniProt, JASPAR and OrthoDB.

- The script needs `IMPORT_CACHE_FOLDER` to start, even for `create_user`. A full `update` also needs
  `IMPORT_ENRICHMENT_FILE`, `IMPORT_QSCORE_FILE` and `IMPORT_PROTEOMICS_FILE`. On `main`, only
  `isabel.py` defines all of them. `ec2.py` does not, so `update` cannot finish there.
- `network_data` and `update` rewrite the JSON in `frontend/static/multi_org_network/`. With an
  empty database it overwrites the committed file with an empty list.
- A later `update` can give a new protein or repeat a different `universal_id` from existing
  members of its ortholog group, because `connect_proteins` and `connect_repeats` skip records
  that already have one without reusing it.
- The master spreadsheets are on Google Drive, edited by hand in the browser and downloaded as files
  for an import. **Never change the input data in the spreadsheets.** The maintainer manages it
  elsewhere. If an import exposes a data problem, report it instead of fixing the source.
- Imports are run on a local computer first, because the AWS machine has limited compute. The
  result is then uploaded to AWS (see "Deployment").
- `satellite_binders_database.xlsx` is the maintainer's Google Sheet, downloaded and renamed.
  `TFs_summary_ENR.csv` has one motif per row, with gene and taxonomy ID, and one column per repeat.
  `TFs_summary_Qscore.csv` has motif IDs only, so genes are looked up through the ENR file.
- A first import downloads a lot and is slow. The team keeps a copy of the cache folder in a private
  S3 bucket; ask the maintainer for access.

## Search

Search uses Algolia. The indexed fields are in `backend/proteins/index.py`. After changing them,
or after an import, `python backend/manage.py algolia_reindex` updates the index. `base.py` enables
Algolia with the `prod` index suffix, so **local saves and reindexing can write to the live search
index**. Do not run a reindex or a bulk save without asking.

## Deployment

What the code shows:

- `backend/ec2_scripts/run_django.sh` activates the conda environment `repeatome`, sets
  `config.settings.ec2`, and starts Django's `runserver` on port 8000 from `/data/repeatome`.
- `backend/ec2_scripts/run_node.sh` runs `npm run start` from the same folder.
- `ec2.py` expects PostgreSQL on the same machine and input data in `/data/repeatome_data`, and
  lists an AWS load balancer among its hosts.
- `aws.py` looks like an older setup, though `config/wsgi.py` still defaults to it. `production.py`
  and the `Procfile` are FPbase's Heroku configuration and appear unused.

Nothing in the repository deploys code, so merging to `main` does not change the live site. The rest of
this section comes from the maintainer and the team's internal setup guide (a private Google Doc). Get
server addresses, logins and keys from the maintainer, and keep them out of this repository.

The site runs on one Ubuntu virtual machine on AWS, reached over SSH. Code is in `/data/repeatome`, input
files in `/data/repeatome_data`, logs in `/data/log`, and PostgreSQL 16 stores its data in `/data2/pgdata`.
The settings module is `config.settings.ec2`. Deployment is done by hand:

1. Put the code in `/data/repeatome` with git, and activate the conda environment `repeatome`.
2. If `requirements_p13_ubuntu.txt` changed, install it. Run `pnpm install` for the frontend packages.
3. To replace the data: `pg_dump` the local database to a dated `.sql` file, copy it to the server with
   `scp`, drop and recreate the `repeatome` database there, and load the file with `psql -f`.
4. Stop the running `manage.py runserver` processes, then start Django again in the background with
   `nohup`, logging to `/data/log/run_django.txt`. Set `DJANGO_ACCOUNT_ALLOW_REGISTRATION=FALSE` to
   keep signup closed; it is open if the variable is missing.

**Step 3 replaces everything, including accounts, collections and favorites created on the live site**,
with whatever is in the local copy. The guide has no backup step, so dump the live database first
and check that the file is complete before dropping anything.

- **[confirm]** Which repository the server uses. The guide clones a team member's copy, not this one.
- **[confirm]** How the frontend bundles are built on the server. The guide says not to run the build
  step it lists, and its section on starting the Node server is empty.
- **[confirm]** Whether repeatome.org points at this machine. The load balancer, domain and HTTPS
  sections of the guide are empty.
- **[confirm]** Backups. A copy of the database is on a team member's computer, and a backup file on
  Google Drive is planned. Until a restorable backup is confirmed, treat the live database as having none.

## Working rules

- Branch from `main` and open a pull request. Direct commits to `main` are blocked, and a colleague
  reviews and merges. The history shows work on `carissa` and `isabel`
  merged into `main`. The README mentions a `develop` branch, which does not exist.
- `config/settings/isabel.py` and `carissa.py` are personal settings. Do not edit them for general
  changes. When you add a setting, add it to `base.py` with a safe default.
- This repository is public. Never commit credentials or unpublished data. Read secrets from the
  environment with `env(...)`, and do not copy literal values from existing settings files.
- Do not change anything on AWS, or run anything against the live database, without being asked.
- After changing `packages/*/src`, run the frontend build. Do not hand-edit `packages/src/`.
- Apart from the input spreadsheets, the maintainer is open to most changes to the code.
