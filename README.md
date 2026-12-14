# Sen1FloodDepth
A globally distributed Sentinel-1 dataset and benchmark for flood extent and model-derived water depth

Sen1FloodDepth pairs Sentinel-1 synthetic aperture radar (SAR) images of flood events with labels of flood extent and model-derived water depth, and benchmarks models that predict both, among them WG-Mamba, the network we propose with the dataset. It accompanies a manuscript that has not yet been published.

## Availability

The dataset, code and trained models will be made publicly available in this repository once the manuscript is accepted. Until then, the repository holds only the example figure below.

## Our method: WG-Mamba

WG-Mamba (water-gated Mamba) estimates flood extent and water depth jointly. From the VV and VH backscatter of two pre-event Sentinel-1 scenes and the flood scene, together with terrain elevation, it predicts in one pass the extent class of every 10 m pixel (no water, permanent water or flood) and its water depth. The manuscript describes its architecture, training and decoding; the code and trained weights will be released here with the dataset.

## Example results on test cases

![Flood extent and water depth on four test cases](figures/test_examples.png)

Flood extent and water depth from WG-Mamba and from SegFormer-B2, one of the baselines, shown beside the reference labels on four flood events held out from training: (a) a successful case, (b) deep water, (c) a missed flood and (d) false alarms. Each row gives the place, the source of the reference labels and the date of the flood scene.

## Credits

The figure contains modified Copernicus Sentinel data (2017, 2024, 2025) and modified Copernicus Service information (2024, 2025) from the Copernicus Emergency Management Service (© European Union). Reference labels also draw on the Kuro Siwo dataset (CC BY 4.0), OpenStreetMap (© OpenStreetMap contributors, ODbL) and the JRC Global Surface Water dataset (Pekel et al., 2016). Reference water depths are derived with FABDEM (CC BY-NC-SA 4.0), so the figure is shared under CC BY-NC-SA 4.0.
