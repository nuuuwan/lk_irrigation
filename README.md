# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_23:17:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,840 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Thawalama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 23:17:02 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 23:14:32 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-03 23:13:57 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-03 23:08:36 | Putupaula (Kalu Ganga) | 1.45 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-03 23:08:10 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-03 23:07:44 | Holombuwa (Kelani Ganga) | 0.99 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:06:56 | Thawalama (Gin Ganga) | 4.73 | 🟡 Alert | -0.138 |  |
| 2026-12-03 23:06:14 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 23:05:57 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:05:46 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-03 23:05:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 23:04:48 | Manampitiya (Mahaweli Ganga) | 2.39 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-03 23:04:39 | Hanwella (Kelani Ganga) | 3.08 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-03 23:04:39 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.831 | 🔺 Rising |
| 2026-12-03 23:04:27 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.030 |  |
| 2026-12-03 23:04:23 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | -0.048 |  |
| 2026-12-03 23:03:46 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.296 |  |
| 2026-12-03 23:03:30 | Nakkala (Kumbukkan Oya) | 2.71 | 🟢 Normal | -0.249 |  |
| 2026-12-03 23:02:57 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-03 23:02:52 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 23:02:50 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 23:02:47 | Siyambalanduwa (Heda Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:02:46 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.099 |  |
| 2026-12-03 23:02:41 | Ellagawa (Kalu Ganga) | 5.73 | 🟢 Normal | -0.039 |  |
| 2026-12-03 23:02:26 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.276 | 🔺 Rising |
| 2026-12-03 23:02:23 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-03 23:02:14 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:01:58 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:01:51 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | -0.637 |  |
| 2026-12-03 23:01:08 | Peradeniya (Mahaweli Ganga) | 2.74 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:00:45 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | 0.053 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 22:04:50 | Magura (Kalu Ganga) | 4.48 | 🟡 Alert | 0.349 | 🔺 Rising |
| 2026-12-03 22:07:31 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.000 |  |
| 2026-12-03 22:01:22 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-03 23:06:56 | Thawalama (Gin Ganga) | 4.73 | 🟡 Alert | -0.138 |  |
| 2026-12-03 23:04:39 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.831 | 🔺 Rising |
| 2026-12-03 23:02:26 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.276 | 🔺 Rising |
| 2026-12-03 23:04:48 | Manampitiya (Mahaweli Ganga) | 2.39 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-03 23:08:36 | Putupaula (Kalu Ganga) | 1.45 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-03 23:04:39 | Hanwella (Kelani Ganga) | 3.08 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-03 23:14:32 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-03 23:02:50 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 23:08:10 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-03 23:00:45 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-03 23:02:23 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-03 23:02:57 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-03 23:13:57 | Nawalapitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 23:05:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 23:02:52 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 23:17:02 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 23:05:46 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:10:59 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 23:06:14 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 23:02:47 | Siyambalanduwa (Heda Oya) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:05:57 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:02:14 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-03 23:01:58 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:01:08 | Peradeniya (Mahaweli Ganga) | 2.74 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:07:44 | Holombuwa (Kelani Ganga) | 0.99 | 🟢 Normal | -0.011 |  |
| 2026-12-03 23:04:27 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.030 |  |
| 2026-12-03 23:02:41 | Ellagawa (Kalu Ganga) | 5.73 | 🟢 Normal | -0.039 |  |
| 2026-12-03 23:04:23 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | -0.048 |  |
| 2026-12-03 21:03:04 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | -0.063 |  |
| 2026-12-03 23:02:46 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.099 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-03 23:03:30 | Nakkala (Kumbukkan Oya) | 2.71 | 🟢 Normal | -0.249 |  |
| 2026-12-03 23:03:46 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.296 |  |
| 2026-12-03 23:01:51 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | -0.637 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)