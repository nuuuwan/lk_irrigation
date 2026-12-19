# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_23:22:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,179 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 23:22:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:14:57 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 23:10:23 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:09:39 | Baddegama (Gin Ganga) | 1.16 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 23:09:01 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-19 23:08:55 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 23:08:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:08:11 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 23:07:55 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.019 |  |
| 2026-12-19 23:07:20 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:47 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:45 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:35 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:10 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 23:05:05 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:03 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 23:04:56 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -30.600 |  |
| 2026-12-19 23:04:44 | Katharagama (Menik Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 23:04:23 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:03:53 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:03:49 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:03:44 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.039 |  |
| 2026-12-19 23:02:58 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | -30.600 |  |
| 2026-12-19 23:02:50 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:02:46 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:02:32 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:02:28 | Hanwella (Kelani Ganga) | 1.27 | 🟢 Normal | -0.030 |  |
| 2026-12-19 23:02:16 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:02:03 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:58 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:45 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:37 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | -0.054 |  |
| 2026-12-19 23:01:36 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | -0.022 |  |
| 2026-12-19 23:01:14 | Siyambalanduwa (Heda Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:08 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:00:38 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 23:00:26 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 23:09:39 | Baddegama (Gin Ganga) | 1.16 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 23:05:10 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 23:14:57 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 23:05:03 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 23:00:38 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 23:08:11 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 23:04:44 | Katharagama (Menik Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 23:08:55 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 23:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:45 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:02:16 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:04:23 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:10:23 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:47 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:03:49 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:07:20 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:08:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:14 | Siyambalanduwa (Heda Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:00:26 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:05 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:05:35 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:01:58 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:02:03 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:22:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 23:09:01 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-19 20:04:11 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:03:53 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:02:46 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:02:50 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:01:08 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 23:07:55 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.019 |  |
| 2026-12-19 23:01:36 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | -0.022 |  |
| 2026-12-19 23:02:28 | Hanwella (Kelani Ganga) | 1.27 | 🟢 Normal | -0.030 |  |
| 2026-12-19 23:03:44 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.039 |  |
| 2026-12-19 23:01:37 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | -0.054 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |
| 2026-12-19 23:04:56 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -30.600 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)