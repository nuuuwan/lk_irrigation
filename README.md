# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_03:26:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,270 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 03:26:36 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:26:13 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:16:12 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:14:14 | Holombuwa (Kelani Ganga) | 1.32 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 03:13:43 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.115 |  |
| 2026-12-30 03:12:50 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:12:04 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 03:10:20 | Hanwella (Kelani Ganga) | 1.23 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-30 03:08:59 | Kuda Oya (Kirindi Oya) | 2.44 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-30 03:08:54 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 03:08:44 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-30 03:07:22 | Pitabeddara (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.019 |  |
| 2026-12-30 03:07:20 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-30 03:07:09 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:06:33 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.011 |  |
| 2026-12-30 03:06:10 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.019 |  |
| 2026-12-30 03:05:34 | Siyambalanduwa (Heda Oya) | 4.02 | 🟢 Normal | -0.145 |  |
| 2026-12-30 03:05:31 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 1.318 | 🔺 Rising |
| 2026-12-30 03:04:33 | Thaldena (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.139 |  |
| 2026-12-30 03:04:26 | Peradeniya (Mahaweli Ganga) | 2.13 | 🟢 Normal | -0.041 |  |
| 2026-12-30 03:04:15 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:03:22 | Wellawaya (Kirindi Oya) | 2.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 03:03:21 | Glencourse (Kelani Ganga) | 10.90 | 🟢 Normal | -0.079 |  |
| 2026-12-30 03:03:17 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-30 03:03:16 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:02:34 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:01:57 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:01:29 | Moragaswewa (Deduru Oya) | 0.77 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-30 03:01:13 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.024 |  |
| 2026-12-30 03:01:08 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.151 |  |
| 2026-12-30 03:01:07 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 03:05:31 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 1.318 | 🔺 Rising |
| 2026-12-30 03:08:59 | Kuda Oya (Kirindi Oya) | 2.44 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-30 03:08:44 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-30 03:01:29 | Moragaswewa (Deduru Oya) | 0.77 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-30 03:03:22 | Wellawaya (Kirindi Oya) | 2.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 03:10:20 | Hanwella (Kelani Ganga) | 1.23 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-30 02:02:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-30 03:14:14 | Holombuwa (Kelani Ganga) | 1.32 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 03:07:20 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-30 03:01:07 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 02:43:26 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 03:03:17 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 03:08:54 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 02:03:01 | Horowpothana (Yan Oya) | 2.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 03:12:04 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 01:53:31 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.006 | 🔺 Rising |
| 2026-12-30 03:12:50 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:26:36 | Nawalapitiya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:16:12 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:04:15 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:02:34 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:01:57 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:07:09 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:03:16 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 03:06:33 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.011 |  |
| 2026-12-30 03:07:22 | Pitabeddara (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.019 |  |
| 2026-12-30 03:06:10 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.019 |  |
| 2026-12-30 03:01:13 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.024 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-30 03:04:26 | Peradeniya (Mahaweli Ganga) | 2.13 | 🟢 Normal | -0.041 |  |
| 2026-12-30 01:06:28 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.051 |  |
| 2026-12-30 03:03:21 | Glencourse (Kelani Ganga) | 10.90 | 🟢 Normal | -0.079 |  |
| 2026-12-30 03:13:43 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.115 |  |
| 2026-12-30 03:04:33 | Thaldena (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.139 |  |
| 2026-12-30 03:05:34 | Siyambalanduwa (Heda Oya) | 4.02 | 🟢 Normal | -0.145 |  |
| 2026-12-30 03:01:08 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.151 |  |
| 2026-12-30 02:02:22 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.269 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)