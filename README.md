# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_16:25:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,368 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 16:25:55 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:18:45 | Urawa (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.403 | 🔺 Rising |
| 2026-12-05 16:10:02 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:08:51 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.009 |  |
| 2026-12-05 16:08:40 | Magura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.092 |  |
| 2026-12-05 16:07:36 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.090 |  |
| 2026-12-05 16:07:23 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | 0.207 | 🔺 Rising |
| 2026-12-05 16:07:16 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-05 16:06:25 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | -0.019 |  |
| 2026-12-05 16:06:00 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-05 16:05:56 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:05:44 | Baddegama (Gin Ganga) | 2.58 | 🟢 Normal | -0.041 |  |
| 2026-12-05 16:05:18 | Manampitiya (Mahaweli Ganga) | 2.87 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-05 16:04:53 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 16:04:46 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:04:35 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-05 16:04:28 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.052 |  |
| 2026-12-05 16:04:12 | Panadugama (Nilwala Ganga) | 4.55 | 🟢 Normal | -0.030 |  |
| 2026-12-05 16:04:09 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.032 |  |
| 2026-12-05 16:03:39 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:03:37 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 16:03:19 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 16:03:10 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-05 16:03:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | -0.030 |  |
| 2026-12-05 16:02:58 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:02:52 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.031 |  |
| 2026-12-05 16:02:41 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | -0.068 |  |
| 2026-12-05 16:02:39 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 16:02:38 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | -0.010 |  |
| 2026-12-05 16:02:22 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.040 |  |
| 2026-12-05 16:02:17 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:02:00 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:01:58 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:01:38 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.020 |  |
| 2026-12-05 16:01:15 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-05 16:01:08 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:00:41 | Horowpothana (Yan Oya) | 3.08 | 🟢 Normal | -0.031 |  |
| 2026-12-05 16:00:35 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 16:02:38 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | -0.010 |  |
| 2026-12-05 16:18:45 | Urawa (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.403 | 🔺 Rising |
| 2026-12-05 16:07:23 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | 0.207 | 🔺 Rising |
| 2026-12-05 16:05:18 | Manampitiya (Mahaweli Ganga) | 2.87 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-05 16:07:16 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-05 16:03:37 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 16:01:15 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-05 16:02:39 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 16:04:35 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-05 16:03:19 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 16:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:01:58 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:04:46 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:03:39 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:02:58 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:02:00 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:25:55 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:00:35 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:10:02 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:02:17 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:05:56 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:01:08 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 16:08:51 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.009 |  |
| 2026-12-05 16:03:10 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-05 16:06:00 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-05 16:06:25 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | -0.019 |  |
| 2026-12-05 16:04:53 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 16:01:38 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.020 |  |
| 2026-12-05 16:04:12 | Panadugama (Nilwala Ganga) | 4.55 | 🟢 Normal | -0.030 |  |
| 2026-12-05 16:03:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | -0.030 |  |
| 2026-12-05 16:00:41 | Horowpothana (Yan Oya) | 3.08 | 🟢 Normal | -0.031 |  |
| 2026-12-05 16:02:52 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.031 |  |
| 2026-12-05 16:04:09 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.032 |  |
| 2026-12-05 16:02:22 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.040 |  |
| 2026-12-05 16:05:44 | Baddegama (Gin Ganga) | 2.58 | 🟢 Normal | -0.041 |  |
| 2026-12-05 16:04:28 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.052 |  |
| 2026-12-05 16:02:41 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | -0.068 |  |
| 2026-12-05 16:07:36 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.090 |  |
| 2026-12-05 16:08:40 | Magura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.092 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)