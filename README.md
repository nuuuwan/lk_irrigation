# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_09:04:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,421 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 09:04:24 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:04:18 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.029 |  |
| 2026-12-21 09:04:16 | Magura (Kalu Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:04:15 | Thalgahagoda (Nilwala Ganga) | 0.63 | 🟢 Normal | -0.042 |  |
| 2026-12-21 09:03:50 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:50 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:42 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:35 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:03:29 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | -0.060 |  |
| 2026-12-21 09:03:03 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-21 09:03:02 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:02:50 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:45 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | -0.057 |  |
| 2026-12-21 09:02:44 | Hanwella (Kelani Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:02:27 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 09:02:20 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:16 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:13 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:04 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:01:55 | Thanthirimale (Malwathu Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-21 09:01:50 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-21 09:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:01:39 | Peradeniya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.023 |  |
| 2026-12-21 09:01:29 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:01:29 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:00:37 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:00:36 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 09:00:07 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-21 08:44:41 | Manampitiya (Mahaweli Ganga) | 2.39 | 🟢 Normal | 0.033 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 09:03:03 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-21 09:01:50 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-21 09:02:27 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 09:00:36 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 08:05:15 | Holombuwa (Kelani Ganga) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 09:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:01:29 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:50 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:50 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:04:24 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:04:16 | Magura (Kalu Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-21 08:12:36 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:20 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-21 08:09:51 | Glencourse (Kelani Ganga) | 9.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:01:29 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 08:01:15 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:50 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:42 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:16 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:03:29 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-21 08:25:27 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:13 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-21 09:02:04 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:03:35 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:03:02 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:02:44 | Hanwella (Kelani Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-21 09:00:07 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-21 08:04:51 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-21 08:01:06 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | -0.021 |  |
| 2026-12-21 09:01:39 | Peradeniya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.023 |  |
| 2026-12-21 08:04:51 | Baddegama (Gin Ganga) | 1.16 | 🟢 Normal | -0.025 |  |
| 2026-12-21 09:04:18 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.029 |  |
| 2026-12-21 09:01:55 | Thanthirimale (Malwathu Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-21 08:01:34 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.042 |  |
| 2026-12-21 09:04:15 | Thalgahagoda (Nilwala Ganga) | 0.63 | 🟢 Normal | -0.042 |  |
| 2026-12-21 08:05:39 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | -0.051 |  |
| 2026-12-21 09:02:45 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | -0.057 |  |
| 2026-12-21 09:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | -0.060 |  |
| 2026-12-21 08:05:21 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.337 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)