# Wiki Maintenance

The Wiki is a Git repository separate from the product repository.

## Clone

```bash
git clone git@github.com:marcofortina/custodia.wiki.git
cd custodia.wiki
```

If SSH is not configured:

```bash
git clone https://github.com/marcofortina/custodia.wiki.git
cd custodia.wiki
```

## Import this generated Wiki bundle

From the unpacked `custodia-wiki/` directory, use `--exclude='.git/'` so the destination Wiki repository metadata is never deleted:

```bash
rsync -avn --delete --exclude='.git/' ./ /path/to/custodia.wiki/
rsync -av --delete --exclude='.git/' ./ /path/to/custodia.wiki/
cd /path/to/custodia.wiki
git status
git add -A
git commit -m "Add Custodia Wiki portal and project history"
git push
```

## Maintenance rule

- Keep exact product commands and reference material in repository `docs/`.
- Keep project history, roadmap narrative, and high-level explanations in the Wiki.
- Link from Wiki to repository docs instead of duplicating long technical runbooks.

## Repo cleanup after Wiki publish

After publishing the Wiki, apply the repository cleanup patch so product docs stay focused on current runtime/API/install material:

- removes `docs/PHASE*_CLOSURE.md` from product docs;
- removes `docs/IMPLEMENTATION_STATUS.md` from product-facing docs;
- adds `docs/PROJECT_HISTORY.md` pointing to this Wiki;
- updates README and remaining product-doc references.

Suggested commit message:

```text
docs: move project history documents to wiki
```
