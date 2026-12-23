# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_05:19:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,067 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Pitabeddara — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 05:19:15 | Pitabeddara (Nilwala Ganga) | 5.10 | 🟠 Minor Flood | 0.980 | 🔺 Rising |
| 2026-12-23 05:12:18 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.020 |  |
| 2026-12-23 05:11:57 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:11:19 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.260 |  |
| 2026-12-23 05:10:53 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.003 |  |
| 2026-12-23 05:10:40 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 05:08:33 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 05:08:29 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.009 |  |
| 2026-12-23 05:07:50 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:06:31 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:05:43 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-23 05:05:39 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-23 05:05:26 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 05:05:08 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:04:23 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.260 |  |
| 2026-12-23 05:03:55 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:52 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:43 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:33 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:23 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | -0.041 |  |
| 2026-12-23 05:03:23 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:03:00 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:02:30 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.114 |  |
| 2026-12-23 05:02:22 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:02:21 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:02:17 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | -0.022 |  |
| 2026-12-23 05:01:36 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:01:15 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-23 05:01:08 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.273 | 🔺 Rising |
| 2026-12-23 05:00:49 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:49 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:47 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:35 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 05:19:15 | Pitabeddara (Nilwala Ganga) | 5.10 | 🟠 Minor Flood | 0.980 | 🔺 Rising |
| 2026-12-23 04:01:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 10.667 | 🔺 Rising |
| 2026-12-23 05:01:08 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.273 | 🔺 Rising |
| 2026-12-23 05:05:39 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-23 05:01:15 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-23 05:05:43 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-23 05:08:33 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-23 05:05:26 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 05:10:40 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 05:10:53 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.003 |  |
| 2026-12-23 05:07:50 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:52 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:02:21 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:11:57 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:07:27 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:33 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:15 | Panadugama (Nilwala Ganga) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:47 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:49 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:05:08 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:06:31 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:55 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:03:43 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:21:23 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:00:49 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:08:29 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.009 |  |
| 2026-12-23 05:03:00 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:03:23 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:01:36 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:00:35 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:02:22 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 05:12:18 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-23 05:02:17 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | -0.022 |  |
| 2026-12-23 05:03:23 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | -0.041 |  |
| 2026-12-23 05:02:30 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.114 |  |
| 2026-12-23 05:11:19 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.260 |  |

## River Water Level Charts by Station

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)