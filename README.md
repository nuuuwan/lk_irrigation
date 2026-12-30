# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_23:25:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,029 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 23:25:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.37 | 🟢 Normal | -0.007 |  |
| 2026-12-30 23:19:22 | Hanwella (Kelani Ganga) | 1.20 | 🟢 Normal | -0.046 |  |
| 2026-12-30 23:13:08 | Panadugama (Nilwala Ganga) | 3.13 | 🟢 Normal | -0.005 |  |
| 2026-12-30 23:12:38 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-30 23:08:52 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2026-12-30 23:08:19 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.019 |  |
| 2026-12-30 23:08:18 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:07:11 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | -0.009 |  |
| 2026-12-30 23:06:43 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:05:54 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-30 23:05:44 | Magura (Kalu Ganga) | 2.24 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-30 23:05:42 | Rathnapura (Kalu Ganga) | 2.63 | 🟢 Normal | -0.107 |  |
| 2026-12-30 23:05:29 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:05:24 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:05:15 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-30 23:04:54 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:04:53 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-30 23:04:05 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.068 |  |
| 2026-12-30 23:03:18 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:03:18 | Katharagama (Menik Ganga) | 0.58 | 🟢 Normal | -0.039 |  |
| 2026-12-30 23:03:06 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 23:03:02 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | -0.099 |  |
| 2026-12-30 23:03:00 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.061 |  |
| 2026-12-30 23:02:51 | Glencourse (Kelani Ganga) | 9.40 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-30 23:02:28 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:02:26 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.090 |  |
| 2026-12-30 23:02:18 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.024 |  |
| 2026-12-30 23:01:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:01:56 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 23:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-30 23:00:43 | Siyambalanduwa (Heda Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-30 23:00:10 | Nakkala (Kumbukkan Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-30 22:56:54 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 22:03:51 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.032 |  |
| 2026-12-30 23:03:02 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | -0.099 |  |
| 2026-12-30 23:12:38 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-30 23:02:51 | Glencourse (Kelani Ganga) | 9.40 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-30 23:05:15 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 23:01:56 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 23:03:06 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 22:01:14 | Thanamalwila (Kirindi Oya) | 1.86 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 23:05:44 | Magura (Kalu Ganga) | 2.24 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-30 22:00:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:01:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:02:28 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:05:29 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:06:43 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:05:24 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:08:18 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:03:18 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-30 23:13:08 | Panadugama (Nilwala Ganga) | 3.13 | 🟢 Normal | -0.005 |  |
| 2026-12-30 23:25:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.37 | 🟢 Normal | -0.007 |  |
| 2026-12-30 23:07:11 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | -0.009 |  |
| 2026-12-30 23:00:10 | Nakkala (Kumbukkan Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-30 23:08:19 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.019 |  |
| 2026-12-30 23:08:52 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2026-12-30 23:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-30 23:04:53 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-30 23:00:43 | Siyambalanduwa (Heda Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 23:02:18 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.024 |  |
| 2026-12-30 23:05:54 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-30 22:01:13 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.030 |  |
| 2026-12-30 23:03:18 | Katharagama (Menik Ganga) | 0.58 | 🟢 Normal | -0.039 |  |
| 2026-12-30 23:19:22 | Hanwella (Kelani Ganga) | 1.20 | 🟢 Normal | -0.046 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 23:03:00 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.061 |  |
| 2026-12-30 23:04:05 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.068 |  |
| 2026-12-30 23:02:26 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.090 |  |
| 2026-12-30 23:05:42 | Rathnapura (Kalu Ganga) | 2.63 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)