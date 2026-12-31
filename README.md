# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_17:03:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,691 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 17:03:01 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-31 17:02:55 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:02:41 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-31 17:02:32 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:02:07 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:02:05 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:01:51 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-31 17:01:46 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.050 |  |
| 2026-12-31 17:01:37 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:01:36 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:01:31 | Manampitiya (Mahaweli Ganga) | 2.66 | 🟢 Normal | -0.051 |  |
| 2026-12-31 17:01:27 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:01:23 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:01:22 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 17:01:22 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.020 |  |
| 2026-12-31 17:01:08 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-31 17:00:48 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:38:17 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 16:00:28 | Weraganthota (Mahaweli Ganga) | -0.52 | 🟢 Normal | 0.295 | 🔺 Rising |
| 2026-12-31 17:03:01 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-31 17:01:08 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-31 17:01:51 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-31 17:02:41 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-31 17:01:22 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 15:02:13 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:01:23 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:20:24 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:05:09 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:02:05 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:01:36 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 15:02:41 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:02:07 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:03:35 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:05:34 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:00:48 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:02:32 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:00:54 | Thalgahagoda (Nilwala Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 16:16:16 | Panadugama (Nilwala Ganga) | 3.18 | 🟢 Normal | -0.009 |  |
| 2026-12-31 16:06:05 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-31 16:04:27 | Badalgama (Maha Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:01:37 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-31 16:06:56 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:02:55 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:02:07 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-31 17:01:27 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-31 16:16:07 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.016 |  |
| 2026-12-31 16:09:40 | Peradeniya (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.018 |  |
| 2026-12-31 17:01:22 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.020 |  |
| 2026-12-31 16:04:58 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.029 |  |
| 2026-12-31 16:01:47 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-31 16:02:16 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | -0.030 |  |
| 2026-12-31 16:38:17 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.031 |  |
| 2026-12-31 16:01:30 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | -0.031 |  |
| 2026-12-31 17:01:46 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.050 |  |
| 2026-12-31 17:01:31 | Manampitiya (Mahaweli Ganga) | 2.66 | 🟢 Normal | -0.051 |  |
| 2026-12-31 16:06:52 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | -0.055 |  |
| 2026-12-31 16:08:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.63 | 🟢 Normal | -0.111 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)