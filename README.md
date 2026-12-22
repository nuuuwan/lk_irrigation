# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_23:27:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,870 measurements** from **39** stations.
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
| 2026-12-22 23:27:29 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -1.236 |  |
| 2026-12-22 23:20:03 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:11:48 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-22 23:09:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.80 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-22 23:08:52 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:08:22 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:07:48 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | -0.081 |  |
| 2026-12-22 23:07:47 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 23:05:57 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:38 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -1.236 |  |
| 2026-12-22 23:05:35 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:34 | Manampitiya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.038 |  |
| 2026-12-22 23:05:19 | Hanwella (Kelani Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-22 23:05:18 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:04:56 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:04:36 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.081 |  |
| 2026-12-22 23:04:30 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:04:21 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-22 23:03:56 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:43 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-22 23:03:33 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:24 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-22 23:03:19 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:15 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:06 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-22 23:02:34 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:02:25 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-22 23:02:11 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | -0.010 |  |
| 2026-12-22 23:01:59 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-22 23:01:55 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 23:01:46 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:01:37 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-22 23:01:22 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 23:01:15 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 23:01:08 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:52 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:33 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:27 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:26 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 23:01:37 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-22 23:11:48 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-22 23:01:59 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-22 23:09:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.80 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-22 23:03:43 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-22 23:01:15 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 23:04:21 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-22 23:01:55 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 23:01:22 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 23:07:47 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 23:20:03 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:01:46 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:27 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-22 22:02:16 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:08:52 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:35 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:56 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:02:34 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:00:26 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:57 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:01:08 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:04:56 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:04:30 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:08:22 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:18 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:33 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:03:19 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:02:25 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-22 23:02:11 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | -0.010 |  |
| 2026-12-22 23:03:24 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-22 23:05:19 | Hanwella (Kelani Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 23:03:06 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-22 23:05:34 | Manampitiya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.038 |  |
| 2026-12-22 23:04:36 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.081 |  |
| 2026-12-22 23:07:48 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | -0.081 |  |
| 2026-12-22 23:27:29 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -1.236 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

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

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)