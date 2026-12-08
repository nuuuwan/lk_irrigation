# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_05:28:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,650 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 05:28:52 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:25:47 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | -0.025 |  |
| 2026-12-08 05:20:43 | Hanwella (Kelani Ganga) | 3.16 | 🟢 Normal | -0.031 |  |
| 2026-12-08 05:18:54 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:15:48 | Manampitiya (Mahaweli Ganga) | 5.24 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-08 05:14:53 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.005 |  |
| 2026-12-08 05:11:31 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.051 |  |
| 2026-12-08 05:10:51 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:10:07 | Baddegama (Gin Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:09:17 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -4.645 |  |
| 2026-12-08 05:09:05 | Baddegama (Gin Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:09:04 | Holombuwa (Kelani Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:08:46 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | -4.645 |  |
| 2026-12-08 05:08:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.69 | 🟢 Normal | -240.000 |  |
| 2026-12-08 05:08:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.69 | 🟢 Normal | -240.000 |  |
| 2026-12-08 05:07:26 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-08 05:07:18 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.009 |  |
| 2026-12-08 05:06:39 | Badalgama (Maha Oya) | 4.32 | 🟢 Normal | -0.202 |  |
| 2026-12-08 05:05:19 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:04:07 | Dunamale (Aththanagalu Oya) | 2.15 | 🟢 Normal | -0.025 |  |
| 2026-12-08 05:04:02 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:04:01 | Giriulla (Maha Oya) | 3.22 | 🟢 Normal | -0.118 |  |
| 2026-12-08 05:03:59 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:03:52 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | -0.115 |  |
| 2026-12-08 05:03:34 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:03:32 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:03:22 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-08 05:02:46 | Horowpothana (Yan Oya) | 6.65 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-08 05:02:39 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | -0.020 |  |
| 2026-12-08 05:02:33 | Peradeniya (Mahaweli Ganga) | 3.29 | 🟢 Normal | -0.111 |  |
| 2026-12-08 05:02:27 | Moragaswewa (Deduru Oya) | 5.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-08 05:02:11 | Moraketiya (Walawe Ganga) | 2.78 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 05:01:59 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.072 |  |
| 2026-12-08 05:01:56 | Nakkala (Kumbukkan Oya) | 2.85 | 🟢 Normal | -0.010 |  |
| 2026-12-08 05:01:53 | Manampitiya (Mahaweli Ganga) | 5.26 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-08 05:01:32 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.114 |  |
| 2026-12-08 05:01:07 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:01:06 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 05:14:53 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.005 |  |
| 2026-12-08 05:15:48 | Manampitiya (Mahaweli Ganga) | 5.24 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-08 05:02:27 | Moragaswewa (Deduru Oya) | 5.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-08 05:02:46 | Horowpothana (Yan Oya) | 6.65 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-08 04:10:34 | Panadugama (Nilwala Ganga) | 5.55 | 🟡 Alert | -0.024 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 05:02:11 | Moraketiya (Walawe Ganga) | 2.78 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 05:07:26 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-08 05:03:32 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:04:02 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:28:52 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:01:07 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:10:07 | Baddegama (Gin Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:05:19 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:03:34 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:09:04 | Holombuwa (Kelani Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:18:54 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:10:51 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:03:59 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-08 05:07:18 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.009 |  |
| 2026-12-08 05:01:56 | Nakkala (Kumbukkan Oya) | 2.85 | 🟢 Normal | -0.010 |  |
| 2026-12-08 05:02:39 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-08 05:03:22 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-08 05:25:47 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | -0.025 |  |
| 2026-12-08 05:04:07 | Dunamale (Aththanagalu Oya) | 2.15 | 🟢 Normal | -0.025 |  |
| 2026-12-08 05:01:06 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.031 |  |
| 2026-12-08 05:20:43 | Hanwella (Kelani Ganga) | 3.16 | 🟢 Normal | -0.031 |  |
| 2026-12-08 05:11:31 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.051 |  |
| 2026-12-08 05:01:59 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.072 |  |
| 2026-12-08 05:02:33 | Peradeniya (Mahaweli Ganga) | 3.29 | 🟢 Normal | -0.111 |  |
| 2026-12-08 05:01:32 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.114 |  |
| 2026-12-08 04:18:17 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.115 |  |
| 2026-12-08 05:03:52 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | -0.115 |  |
| 2026-12-08 05:04:01 | Giriulla (Maha Oya) | 3.22 | 🟢 Normal | -0.118 |  |
| 2026-12-08 05:06:39 | Badalgama (Maha Oya) | 4.32 | 🟢 Normal | -0.202 |  |
| 2026-12-08 05:09:17 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -4.645 |  |
| 2026-12-08 05:08:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.69 | 🟢 Normal | -240.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)