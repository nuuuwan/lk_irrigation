# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_18:10:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,281 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 18:10:04 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.018 |  |
| 2026-12-26 18:09:49 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.088 |  |
| 2026-12-26 18:09:08 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | -0.033 |  |
| 2026-12-26 18:08:52 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:08:45 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:08:42 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:06:38 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:06:18 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:05:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:05:26 | Kithulgala (Kelani Ganga) | 1.36 | 🟢 Normal | -0.063 |  |
| 2026-12-26 18:05:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:04:56 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:04:43 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | -0.011 |  |
| 2026-12-26 18:04:13 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:04:00 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.165 | 🔺 Rising |
| 2026-12-26 18:03:59 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 18:03:58 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:03:29 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:03:15 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:03:14 | Siyambalanduwa (Heda Oya) | 1.70 | 🟢 Normal | -0.060 |  |
| 2026-12-26 18:02:57 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 18:02:39 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:36 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | -0.141 |  |
| 2026-12-26 18:02:33 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:25 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-26 18:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:39 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 18:01:37 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:34 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:00:51 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-26 18:00:50 | Baddegama (Gin Ganga) | 1.89 | 🟢 Normal | -0.044 |  |
| 2026-12-26 18:00:28 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 18:00:21 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-26 18:00:11 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 18:02:36 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | -0.141 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-26 18:04:00 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.165 | 🔺 Rising |
| 2026-12-26 18:02:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-26 18:01:39 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 18:00:28 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 18:02:25 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 18:02:57 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 18:03:59 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 18:00:51 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-26 18:00:11 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:05:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:39 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:34 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:08:45 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:05:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:06:38 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:33 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:03:15 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:06:18 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:08:42 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:08:52 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:01:37 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:04:13 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:04:56 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:03:29 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-26 18:04:43 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | -0.011 |  |
| 2026-12-26 18:00:21 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-26 18:10:04 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.018 |  |
| 2026-12-26 17:01:15 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.031 |  |
| 2026-12-26 18:09:08 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | -0.033 |  |
| 2026-12-26 18:00:50 | Baddegama (Gin Ganga) | 1.89 | 🟢 Normal | -0.044 |  |
| 2026-12-26 18:03:14 | Siyambalanduwa (Heda Oya) | 1.70 | 🟢 Normal | -0.060 |  |
| 2026-12-26 18:05:26 | Kithulgala (Kelani Ganga) | 1.36 | 🟢 Normal | -0.063 |  |
| 2026-12-26 18:09:49 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.088 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)