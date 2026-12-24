# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_15:02:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,352 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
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
| 2026-12-24 14:41:08 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.193 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 15:01:28 | Manampitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-24 14:06:49 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-24 14:01:31 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-24 14:05:16 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-24 14:02:28 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 14:03:39 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 15:02:59 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:27 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:03:40 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:09 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:17:16 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:02:44 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:06:53 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:08 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:05:15 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:25 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:22 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:01:40 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:13:41 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:05:47 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:00:24 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 14:01:55 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 15:02:18 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-24 14:03:09 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.011 |  |
| 2026-12-24 14:02:25 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.020 |  |
| 2026-12-24 15:02:22 | Nakkala (Kumbukkan Oya) | 1.50 | 🟢 Normal | -0.021 |  |
| 2026-12-24 15:02:01 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.032 |  |
| 2026-12-24 14:02:06 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | -0.040 |  |
| 2026-12-24 15:02:31 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | -0.051 |  |
| 2026-12-24 15:02:34 | Weraganthota (Mahaweli Ganga) | -1.31 | 🟢 Normal | -0.082 |  |
| 2026-12-24 15:02:46 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.112 |  |
| 2026-12-24 14:00:47 | Pitabeddara (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.122 |  |
| 2026-12-24 15:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | -0.128 |  |
| 2026-12-24 14:02:13 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.157 |  |
| 2026-12-24 14:41:08 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.193 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)