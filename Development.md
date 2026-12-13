# Development and releases

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E5%BC%80%E5%8F%91%E4%B8%8E%E5%8F%91%E5%B8%83) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

## Editable installation

The installable package and research implementation share `src/vanillasort/` on `main`.

```bash
git clone https://github.com/IgarashiAkatuki/VanillaSort.git
cd VanillaSort
python -m pip install -e ".[dev]" pandas
python -m pytest -q
```

The suite uses synthetic recordings and locally generated small model weights. After changing inference, also run `vanillasort --self-test --device cpu --output output/dev-check` with the published model. Keep `run.json` with experiment outputs.

The CLI self-test covers the local four-channel path. For a full-engine check, run the generated recording in [SpikeInterface](https://github.com/IgarashiAkatuki/VanillaSort/wiki/SpikeInterface) and inspect `run.json` for `pipeline="full"`, `audits` and the actual gate. Verify that the wheel contains `configs/small_weights.npz` and `engine/_legacy/local_flash_sm120.cubin`.

## Source layout

| Path | Role |
| --- | --- |
| [src/vanillasort/api.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/api.py) | Recording API and BaseSorting results. |
| [src/vanillasort/engine/pipeline.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/v0.3.0/src/vanillasort/engine/pipeline.py) | Full engine options and four-stage orchestration. |
| [src/vanillasort/cli.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/cli.py) | Command-line input and export. |
| [src/vanillasort/pipeline.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/pipeline.py) | Local detection, embeddings, GMM and template refinement. |
| [src/vanillasort/ops.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/ops.py) | Signal and numerical operations. |
| [src/vanillasort/geometry.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/geometry.py) | Neighborhoods, ownership, overlap suppression. |
| [src/vanillasort/gating.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/gating.py) | Event-SNR selection and custom gate context. |
| [src/vanillasort/postprocessing.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/postprocessing.py) | Fixed-K merging and diagnostics. |
| [src/vanillasort/checkpoints.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/src/vanillasort/checkpoints.py) | Pinned model resolution and loading. |
| [src/vanillasort/models/](https://github.com/IgarashiAkatuki/VanillaSort/tree/main/src/vanillasort/models/) | VanillaDet and HuiduRep model implementations. |
| [src/vanillasort/configs/](https://github.com/IgarashiAkatuki/VanillaSort/tree/main/src/vanillasort/configs/) | Default inference settings and model registry. |
| [tests/](https://github.com/IgarashiAkatuki/VanillaSort/tree/main/tests/) | Synthetic package and integration regressions. |
| [examples/reproduce_si_4832.py](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/examples/reproduce_si_4832.py) | Cached 64-channel example. |
| [docs/](https://github.com/IgarashiAkatuki/VanillaSort/tree/main/docs/) | Bilingual navigation to GitHub Wiki. |
| [pyproject.toml](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/pyproject.toml) | Package metadata and dependencies. |
| [requirements.txt](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/requirements.txt) | Development dependency bounds. |

## SpikeInterface integration tests

[`tests/test_spikeinterface.py`](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/tests/test_spikeinterface.py) covers discovery, direct/wrapper equivalence, saved results and logs, parameter forwarding, multichannel/multisegment input, and fixed-K policies. The module runs when SpikeInterface includes `VanillaSortSorter`.

To test against a sibling source checkout containing the wrapper:

```bash
PYTHONPATH=../spikeinterface/src python -m pytest tests/test_spikeinterface.py -q
```

SpikeInterface also maintains its shared `SorterCommonTestSuite` for VanillaSort, using the standard recording fixture and published checkpoints.

## Publish a package release

Update `pyproject.toml`, `src/vanillasort/__init__.py`, and `CHANGELOG.md` together. Build from a clean checkout with a fresh `dist/` directory:

```bash
python -m pip install -e ".[dev]" pandas build twine
python -m pytest -q
python -m build
python -m twine check --strict dist/*
python -m pip install --force-reinstall --no-deps dist/*.whl
python -m pytest -q
```

Commit on `main`, create a matching version tag such as `v0.3.0`, and push it. The [publish workflow](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/.github/workflows/publish.yml) checks the tag, builds distributions, tests the installed wheel, and publishes via PyPI Trusted Publishing. Create a GitHub release with the changelog entry, then install the published version in a fresh environment and run the self-test.

| Trusted Publisher field | Value |
| --- | --- |
| Owner | `IgarashiAkatuki` |
| Repository | `VanillaSort` |
| Workflow | `publish.yml` |
| Environment | `pypi` |

## Maintain the Wiki

Edit pages in the English Wiki and 中文 Wiki sections in GitHub Wiki, keeping the sidebar and both language indexes aligned. GitHub renders `Home.md`, `_Sidebar.md`, and `_Footer.md` as the landing page, sidebar, and footer. Store figures in the Wiki repository under `assets/` and link to their raw Wiki URLs. The web editor also supports image attachments.

For local editing, clone the separate Wiki repository:

```bash
git clone https://github.com/IgarashiAkatuki/VanillaSort.wiki.git
cd VanillaSort.wiki
git pull
```

Edit the Markdown files, review the diff, and publish:

```bash
git add .
git commit -m "Update bilingual VanillaSort documentation"
git push
```

Review page renames and retire the old Wiki filenames in the same commit. The repository's `docs/spikeinterface.md`, `docs/performance-pr4832.md`, and `docs/releasing.md` preserve existing inbound links with bilingual navigation to the Wiki. GitHub's [Wiki editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) describes the Git workflow.

Code is distributed under [AGPL-3.0](https://github.com/IgarashiAkatuki/VanillaSort/blob/main/LICENSE). Citation details are in the [README](https://github.com/IgarashiAkatuki/VanillaSort#citation).
