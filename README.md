# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_16:28:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,917 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 16:28:07 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.007 |  |
| 2026-12-19 16:23:10 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:22:31 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | -0.008 |  |
| 2026-12-19 16:21:50 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:18:51 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.008 |  |
| 2026-12-19 16:17:34 | Urawa (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.015 |  |
| 2026-12-19 16:08:22 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:08:09 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.055 |  |
| 2026-12-19 16:07:47 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.108 |  |
| 2026-12-19 16:07:27 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-19 16:05:56 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:05:52 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | -0.009 |  |
| 2026-12-19 16:05:11 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.019 |  |
| 2026-12-19 16:04:51 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:48 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:35 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:18 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.047 |  |
| 2026-12-19 16:03:46 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-19 16:03:37 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:03:28 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.019 |  |
| 2026-12-19 16:03:27 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 16:03:16 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:44 | Hanwella (Kelani Ganga) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-19 16:02:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:28 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:27 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:24 | Galgamuwa (Mee Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:19 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 16:02:11 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:10 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:52 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:48 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | -0.020 |  |
| 2026-12-19 16:01:41 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-19 16:01:33 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:08 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 16:00:13 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2026-12-19 16:00:06 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.041 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 16:00:13 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2026-12-19 16:01:41 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-19 16:07:27 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-19 16:00:06 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 16:03:27 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-19 16:03:46 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-19 16:01:08 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 16:02:19 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 16:03:37 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:27 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:10 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:21:50 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:24 | Galgamuwa (Mee Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:18 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:28 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:35 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:08:22 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:33 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:05:56 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:04:51 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:23:10 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:02:11 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:01:52 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:03:16 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-19 16:28:07 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.007 |  |
| 2026-12-19 16:22:31 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | -0.008 |  |
| 2026-12-19 16:18:51 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.008 |  |
| 2026-12-19 16:05:52 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | -0.009 |  |
| 2026-12-19 16:02:44 | Hanwella (Kelani Ganga) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-19 15:02:45 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-19 16:17:34 | Urawa (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.015 |  |
| 2026-12-19 16:05:11 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.019 |  |
| 2026-12-19 16:03:28 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.019 |  |
| 2026-12-19 16:01:48 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | -0.020 |  |
| 2026-12-19 16:04:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.047 |  |
| 2026-12-19 16:08:09 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.055 |  |
| 2026-12-19 16:07:47 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.108 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)