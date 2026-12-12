# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_20:17:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,791 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 20:17:15 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.009 |  |
| 2026-12-12 20:15:45 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-12 20:14:31 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:10:42 | Thaldena (Mahaweli Ganga) | 1.62 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-12 20:10:08 | Moragaswewa (Deduru Oya) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-12 20:08:16 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-12 20:08:02 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.086 |  |
| 2026-12-12 20:07:31 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:07:15 | Panadugama (Nilwala Ganga) | 3.43 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-12 20:07:08 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.373 | 🔺 Rising |
| 2026-12-12 20:06:02 | Kithulgala (Kelani Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:05:49 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:05:47 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-12 20:05:47 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-12 20:05:37 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.066 |  |
| 2026-12-12 20:05:37 | Deraniyagala (Kelani Ganga) | 1.10 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-12 20:05:37 | Rathnapura (Kalu Ganga) | 2.74 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-12-12 20:04:57 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:04:38 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:04:20 | Siyambalanduwa (Heda Oya) | 1.85 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-12 20:04:12 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 20:03:57 | Giriulla (Maha Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-12 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.395 | 🔺 Rising |
| 2026-12-12 20:03:24 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-12 20:03:18 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.448 |  |
| 2026-12-12 20:03:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.015 |  |
| 2026-12-12 20:02:45 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.060 |  |
| 2026-12-12 20:02:41 | Nakkala (Kumbukkan Oya) | 2.19 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 20:02:33 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:02:20 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:02:12 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-12 20:02:05 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 20:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:01:48 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:01:10 | Thanamalwila (Kirindi Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:00:48 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:00:36 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.395 | 🔺 Rising |
| 2026-12-12 20:05:47 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-12 20:07:08 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.373 | 🔺 Rising |
| 2026-12-12 20:05:37 | Rathnapura (Kalu Ganga) | 2.74 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-12-12 20:05:37 | Deraniyagala (Kelani Ganga) | 1.10 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-12 20:10:42 | Thaldena (Mahaweli Ganga) | 1.62 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-12 20:15:45 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-12 20:04:20 | Siyambalanduwa (Heda Oya) | 1.85 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-12 20:05:47 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-12 20:02:41 | Nakkala (Kumbukkan Oya) | 2.19 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 20:07:15 | Panadugama (Nilwala Ganga) | 3.43 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-12 20:02:12 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-12 20:02:05 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 20:04:12 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 20:03:24 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-12 20:06:02 | Kithulgala (Kelani Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:08:54 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:02:33 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:04:57 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:02:20 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:05:49 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:07:31 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:14:31 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:01:48 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:01:10 | Thanamalwila (Kirindi Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-12 20:17:15 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.009 |  |
| 2026-12-12 20:08:16 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-12 20:03:57 | Giriulla (Maha Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-12 20:00:36 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-12 20:03:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.015 |  |
| 2026-12-12 20:10:08 | Moragaswewa (Deduru Oya) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-12 20:02:45 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.060 |  |
| 2026-12-12 20:05:37 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.066 |  |
| 2026-12-12 20:08:02 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.086 |  |
| 2026-12-12 20:03:18 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.448 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)