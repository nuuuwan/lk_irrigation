# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_10:21:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,961 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 10:21:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-26 10:18:24 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.132 |  |
| 2026-12-26 10:14:18 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | -0.008 |  |
| 2026-12-26 10:13:51 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | -0.132 |  |
| 2026-12-26 10:12:50 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.017 |  |
| 2026-12-26 10:11:04 | Baddegama (Gin Ganga) | 2.17 | 🟢 Normal | -0.018 |  |
| 2026-12-26 10:10:00 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-26 10:09:43 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.018 |  |
| 2026-12-26 10:07:47 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 10:07:44 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:07:31 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-26 10:06:50 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 10:06:15 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:06:14 | Weraganthota (Mahaweli Ganga) | 0.10 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-26 10:06:11 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:05:04 | Siyambalanduwa (Heda Oya) | 2.55 | 🟢 Normal | -0.192 |  |
| 2026-12-26 10:04:32 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:04:27 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.074 |  |
| 2026-12-26 10:03:58 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-26 10:03:50 | Manampitiya (Mahaweli Ganga) | 3.98 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-26 10:03:45 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.067 |  |
| 2026-12-26 10:03:34 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-26 10:03:23 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:03:03 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:59 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:37 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.031 |  |
| 2026-12-26 10:02:31 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-26 10:02:27 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:02:20 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:02:15 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:08 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-26 10:02:04 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | -0.165 |  |
| 2026-12-26 10:01:59 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:54 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.050 |  |
| 2026-12-26 10:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:32 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:11 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.124 |  |
| 2026-12-26 10:01:07 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:00:11 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.041 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 10:03:50 | Manampitiya (Mahaweli Ganga) | 3.98 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-26 10:06:14 | Weraganthota (Mahaweli Ganga) | 0.10 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-26 10:21:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-26 10:03:58 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-26 10:10:00 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-26 10:02:31 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-26 10:06:50 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 10:07:47 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 10:03:23 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:32 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:15 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:59 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:06:11 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:06:15 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:59 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:07 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:07:44 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:03:03 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:14:18 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | -0.008 |  |
| 2026-12-26 10:04:32 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:02:20 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:02:27 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:12:50 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.017 |  |
| 2026-12-26 10:09:43 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.018 |  |
| 2026-12-26 10:11:04 | Baddegama (Gin Ganga) | 2.17 | 🟢 Normal | -0.018 |  |
| 2026-12-26 10:02:08 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-26 10:03:34 | Hanwella (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-26 10:07:31 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-26 10:02:37 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.031 |  |
| 2026-12-26 10:00:11 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.041 |  |
| 2026-12-26 10:01:54 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.050 |  |
| 2026-12-26 10:03:45 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.067 |  |
| 2026-12-26 10:04:27 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.074 |  |
| 2026-12-26 10:01:11 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.124 |  |
| 2026-12-26 10:18:24 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.132 |  |
| 2026-12-26 10:02:04 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | -0.165 |  |
| 2026-12-26 10:05:04 | Siyambalanduwa (Heda Oya) | 2.55 | 🟢 Normal | -0.192 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)