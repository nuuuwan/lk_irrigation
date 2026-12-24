# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_15:14:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,372 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 15:14:23 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:11:12 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:11:11 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:09:20 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:08:37 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:06:17 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:05:55 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:05:42 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | -0.012 |  |
| 2026-12-24 15:05:29 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:04:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:04:10 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.130 |  |
| 2026-12-24 15:04:08 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:03:56 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 15:03:54 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.024 |  |
| 2026-12-24 15:03:53 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.019 |  |
| 2026-12-24 15:03:43 | Siyambalanduwa (Heda Oya) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-24 15:03:22 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | -0.020 |  |
| 2026-12-24 15:03:11 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:03:05 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:03:05 | Glencourse (Kelani Ganga) | 9.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:59 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | -0.128 |  |
| 2026-12-24 15:02:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:46 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.112 |  |
| 2026-12-24 15:02:34 | Weraganthota (Mahaweli Ganga) | -1.31 | 🟢 Normal | -0.082 |  |
| 2026-12-24 15:02:31 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | -0.051 |  |
| 2026-12-24 15:02:25 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:22 | Nakkala (Kumbukkan Oya) | 1.50 | 🟢 Normal | -0.021 |  |
| 2026-12-24 15:02:18 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-24 15:02:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:09 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:08 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:01 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.032 |  |
| 2026-12-24 15:01:40 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:28 | Manampitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-24 15:01:27 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:22 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:00:24 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 15:01:28 | Manampitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-24 15:03:56 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 15:02:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:03:05 | Glencourse (Kelani Ganga) | 9.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:03:05 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:59 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:27 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:06:17 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:09 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:11:11 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:04:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:11:12 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:04:08 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:08 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:05:55 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:25 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:22 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:40 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:14:23 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:08:37 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:00:24 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:03:11 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:18 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-24 15:05:42 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | -0.012 |  |
| 2026-12-24 15:03:53 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.019 |  |
| 2026-12-24 15:03:43 | Siyambalanduwa (Heda Oya) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-24 15:03:22 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | -0.020 |  |
| 2026-12-24 15:02:22 | Nakkala (Kumbukkan Oya) | 1.50 | 🟢 Normal | -0.021 |  |
| 2026-12-24 15:03:54 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.024 |  |
| 2026-12-24 15:02:01 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.032 |  |
| 2026-12-24 15:02:31 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | -0.051 |  |
| 2026-12-24 15:02:34 | Weraganthota (Mahaweli Ganga) | -1.31 | 🟢 Normal | -0.082 |  |
| 2026-12-24 15:02:46 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.112 |  |
| 2026-12-24 14:00:47 | Pitabeddara (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.122 |  |
| 2026-12-24 15:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | -0.128 |  |
| 2026-12-24 15:04:10 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.130 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)