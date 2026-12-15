# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_07:26:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,987 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 07:26:45 | Urawa (Nilwala Ganga) | 1.99 | 🟢 Normal | 1.682 | 🔺 Rising |
| 2026-12-15 07:17:50 | Urawa (Nilwala Ganga) | 1.74 | 🟢 Normal | 1.682 | 🔺 Rising |
| 2026-12-15 07:16:23 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:15:57 | Rathnapura (Kalu Ganga) | 4.30 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-15 07:12:56 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-15 07:12:42 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.657 | 🔺 Rising |
| 2026-12-15 07:11:39 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.330 | 🔺 Rising |
| 2026-12-15 07:10:58 | Pitabeddara (Nilwala Ganga) | 3.50 | 🟢 Normal | -0.297 |  |
| 2026-12-15 07:09:57 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:09:28 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:09:27 | Holombuwa (Kelani Ganga) | 1.18 | 🟢 Normal | -0.048 |  |
| 2026-12-15 07:09:01 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 07:08:37 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:07:28 | Glencourse (Kelani Ganga) | 12.60 | 🟢 Normal | -0.141 |  |
| 2026-12-15 07:07:09 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-15 07:07:09 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 07:06:47 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:06:16 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-15 07:06:10 | Ellagawa (Kalu Ganga) | 6.55 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-15 07:06:07 | Thanthirimale (Malwathu Oya) | 2.46 | 🟢 Normal | -0.003 |  |
| 2026-12-15 07:06:03 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.029 |  |
| 2026-12-15 07:05:15 | Moragaswewa (Deduru Oya) | 3.93 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 07:05:07 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:04:57 | Hanwella (Kelani Ganga) | 3.90 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-15 07:04:20 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-15 07:04:04 | Badalgama (Maha Oya) | 4.29 | 🟢 Normal | 0.379 | 🔺 Rising |
| 2026-12-15 07:03:30 | Nagalagam Street (Kelani Ganga) | 0.69 | 🟢 Normal | -0.063 |  |
| 2026-12-15 07:03:27 | Giriulla (Maha Oya) | 3.77 | 🟢 Normal | -0.299 |  |
| 2026-12-15 07:03:10 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-15 07:02:55 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:02:44 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:02:29 | Katharagama (Menik Ganga) | 0.11 | 🟢 Normal | -0.020 |  |
| 2026-12-15 07:02:26 | Deraniyagala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.306 |  |
| 2026-12-15 07:02:15 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.112 |  |
| 2026-12-15 07:01:48 | Weraganthota (Mahaweli Ganga) | -0.46 | 🟢 Normal | -0.129 |  |
| 2026-12-15 07:01:44 | Kuda Oya (Kirindi Oya) | 1.82 | 🟢 Normal | -0.062 |  |
| 2026-12-15 07:01:32 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-15 07:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.051 |  |
| 2026-12-15 07:00:42 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 07:12:42 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.657 | 🔺 Rising |
| 2026-12-15 07:11:39 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.330 | 🔺 Rising |
| 2026-12-15 07:07:09 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-15 07:26:45 | Urawa (Nilwala Ganga) | 1.99 | 🟢 Normal | 1.682 | 🔺 Rising |
| 2026-12-15 07:04:04 | Badalgama (Maha Oya) | 4.29 | 🟢 Normal | 0.379 | 🔺 Rising |
| 2026-12-15 07:04:57 | Hanwella (Kelani Ganga) | 3.90 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-15 07:06:10 | Ellagawa (Kalu Ganga) | 6.55 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-15 07:06:16 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-15 07:09:01 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 07:05:15 | Moragaswewa (Deduru Oya) | 3.93 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 07:09:57 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:09:28 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:08:37 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 07:07:09 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 07:15:57 | Rathnapura (Kalu Ganga) | 4.30 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-15 07:05:07 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:06:47 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 07:06:07 | Thanthirimale (Malwathu Oya) | 2.46 | 🟢 Normal | -0.003 |  |
| 2026-12-15 07:02:55 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:16:23 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:02:44 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 07:01:32 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-15 07:12:56 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-15 07:04:20 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-15 07:02:29 | Katharagama (Menik Ganga) | 0.11 | 🟢 Normal | -0.020 |  |
| 2026-12-15 07:03:10 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-15 07:06:03 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.029 |  |
| 2026-12-15 07:00:42 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.040 |  |
| 2026-12-15 07:09:27 | Holombuwa (Kelani Ganga) | 1.18 | 🟢 Normal | -0.048 |  |
| 2026-12-15 07:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.051 |  |
| 2026-12-15 07:01:44 | Kuda Oya (Kirindi Oya) | 1.82 | 🟢 Normal | -0.062 |  |
| 2026-12-15 07:03:30 | Nagalagam Street (Kelani Ganga) | 0.69 | 🟢 Normal | -0.063 |  |
| 2026-12-15 07:02:15 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.112 |  |
| 2026-12-15 07:01:48 | Weraganthota (Mahaweli Ganga) | -0.46 | 🟢 Normal | -0.129 |  |
| 2026-12-15 07:07:28 | Glencourse (Kelani Ganga) | 12.60 | 🟢 Normal | -0.141 |  |
| 2026-12-15 07:10:58 | Pitabeddara (Nilwala Ganga) | 3.50 | 🟢 Normal | -0.297 |  |
| 2026-12-15 07:03:27 | Giriulla (Maha Oya) | 3.77 | 🟢 Normal | -0.299 |  |
| 2026-12-15 07:02:26 | Deraniyagala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.306 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)