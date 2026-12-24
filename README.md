# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_12:06:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,247 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 12:06:35 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:06:34 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:06:14 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.179 |  |
| 2026-12-24 12:05:42 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:33 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:28 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:10 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:03:49 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.026 |  |
| 2026-12-24 12:03:43 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:03:32 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:03:27 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 12:03:24 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.030 |  |
| 2026-12-24 12:03:24 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.032 |  |
| 2026-12-24 12:03:23 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-24 12:03:13 | Manampitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 12:03:11 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:03:07 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 12:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | -0.040 |  |
| 2026-12-24 12:02:53 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:02:40 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:38 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-24 12:02:36 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.098 |  |
| 2026-12-24 12:02:25 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 12:02:22 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-24 12:02:16 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:02 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:02 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-24 12:01:56 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:01:53 | Thanthirimale (Malwathu Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-24 12:01:48 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.081 |  |
| 2026-12-24 12:01:38 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-24 12:01:04 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:00:58 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-24 12:00:48 | Nakkala (Kumbukkan Oya) | 1.09 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-24 12:00:35 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 12:00:58 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-24 12:01:38 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-24 12:02:38 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-24 12:03:23 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-24 12:02:22 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-24 12:00:48 | Nakkala (Kumbukkan Oya) | 1.09 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-24 11:03:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 12:02:25 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 12:03:13 | Manampitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 12:03:07 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 12:03:27 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 12:02:02 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:01:04 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:03:11 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:40 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:33 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:16 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:06:34 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:03:43 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:10 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:05:42 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:06:35 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:04:28 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 12:02:02 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-24 12:01:53 | Thanthirimale (Malwathu Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-24 12:00:35 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:11:40 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.014 |  |
| 2026-12-24 11:05:00 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-24 11:07:47 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.019 |  |
| 2026-12-24 12:03:32 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:01:56 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:02:53 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-24 12:03:49 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.026 |  |
| 2026-12-24 12:03:24 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.030 |  |
| 2026-12-24 12:03:24 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.032 |  |
| 2026-12-24 12:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.28 | 🟢 Normal | -0.040 |  |
| 2026-12-24 12:01:48 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.081 |  |
| 2026-12-24 12:02:36 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.098 |  |
| 2026-12-24 12:06:14 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.179 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)