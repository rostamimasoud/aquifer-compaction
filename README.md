# aquifer-compaction

Code for the study "Irreversible compaction of aquitard systems and the closing window for groundwater policy" by Masoud Rostami, Bijan Fallah, Iulii Didovets, Junxin Guo, Kasra Rafiezadeh Shahi, Zhaowu Yu, Huiwen Zhang, Chi-yuen Wang, Wanting Hou, Farahnaz Fazel-Rastgar and Li-Yun Fu.

The repository holds the model behind the study: a random-forest subsidence classifier trained on InSAR observations, coupled to a one-dimensional Terzaghi consolidation model forced by global hydrological simulations. It partitions groundwater-storage change into recoverable and irrecoverable components and produces the storage-loss, sea-level and pumping-pathway diagnostics.

## Setup

Create the environment from `environment.yml` and set two paths:

- `MR_GWASSER_DATA`: folder with the input data (default `./data`)
- `MR_GWASSER_OUT`: folder for model outputs (default `./model_output`)

## Inputs

Inputs are not included. The main sources are ISIMIP3b groundwater storage and climate data, NEX-GDDP-CMIP6, TerraClimate, GRACE and GRACE-FO JPL mascons, and the InSAR-derived predictor rasters of Hasan et al. (2023). `scripts/fetch_infrastructure.sh` downloads the infrastructure inventories.

## Running

The scripts run in pipeline order: stage the inputs, build the aquitard properties, train the classifier, run the consolidation hindcast and projections, then the pumping pathways. Each script writes its summary output to `data/` (and `data/analysis/` for the sensitivity and evaluation runs).

## Outputs

Summary outputs are in `data/` and `data/analysis/`.

## Licence

MIT, see `LICENSE`.
