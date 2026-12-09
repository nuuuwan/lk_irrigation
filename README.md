# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_16:05:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,968 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 16:05:10 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | -0.039 |  |
| 2026-12-09 16:05:08 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 16:04:52 | Holombuwa (Kelani Ganga) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-09 16:04:47 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-09 16:04:39 | Dunamale (Aththanagalu Oya) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:04:37 | Thanamalwila (Kirindi Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:03:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:03:50 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-09 16:03:42 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-09 16:03:23 | Thanthirimale (Malwathu Oya) | 5.22 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-12-09 16:03:09 | Nawalapitiya (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-09 16:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-09 16:02:49 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-09 16:02:45 | Siyambalanduwa (Heda Oya) | 2.96 | 🟢 Normal | -0.039 |  |
| 2026-12-09 16:02:43 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-09 16:02:36 | Hanwella (Kelani Ganga) | 2.75 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:02:30 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.049 |  |
| 2026-12-09 16:02:18 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:02:18 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-09 16:02:01 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | -0.021 |  |
| 2026-12-09 16:01:59 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-09 16:01:27 | Manampitiya (Mahaweli Ganga) | 5.68 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 16:01:20 | Weraganthota (Mahaweli Ganga) | 4.69 | 🟢 Normal | -0.111 |  |
| 2026-12-09 16:01:00 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:00:45 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:00:13 | Nakkala (Kumbukkan Oya) | 3.70 | 🟢 Normal | -0.081 |  |
| 2026-12-09 15:59:52 | Padiyathalawa (Maduru Oya) | 4.25 | 🟡 Alert | -0.699 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 15:13:38 | Moragaswewa (Deduru Oya) | 7.80 | 🔴 Major Flood | -0.135 |  |
| 2026-12-09 16:01:27 | Manampitiya (Mahaweli Ganga) | 5.68 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 14:05:47 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-09 16:03:23 | Thanthirimale (Malwathu Oya) | 5.22 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-12-09 15:06:15 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | -0.011 |  |
| 2026-12-09 15:10:22 | Galgamuwa (Mee Oya) | 5.50 | 🟡 Alert | -0.109 |  |
| 2026-12-09 15:59:52 | Padiyathalawa (Maduru Oya) | 4.25 | 🟡 Alert | -0.699 |  |
| 2026-12-09 16:01:59 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-09 16:02:43 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-09 16:02:49 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-09 16:03:50 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-09 16:02:18 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-09 15:20:29 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-09 15:01:30 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:01:00 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:02:18 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:09:47 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:00:45 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 16:03:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:05:38 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-09 16:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-09 16:03:42 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:02:16 | Badalgama (Maha Oya) | 4.47 | 🟢 Normal | -0.010 |  |
| 2026-12-09 16:05:08 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 15:13:50 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.013 |  |
| 2026-12-09 16:04:47 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-09 16:03:09 | Nawalapitiya (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-09 15:05:56 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:04:37 | Thanamalwila (Kirindi Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:04:39 | Dunamale (Aththanagalu Oya) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:02:36 | Hanwella (Kelani Ganga) | 2.75 | 🟢 Normal | -0.020 |  |
| 2026-12-09 16:02:01 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | -0.021 |  |
| 2026-12-09 16:04:52 | Holombuwa (Kelani Ganga) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-09 16:05:10 | Panadugama (Nilwala Ganga) | 4.45 | 🟢 Normal | -0.039 |  |
| 2026-12-09 16:02:45 | Siyambalanduwa (Heda Oya) | 2.96 | 🟢 Normal | -0.039 |  |
| 2026-12-09 16:02:30 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.049 |  |
| 2026-12-09 15:04:27 | Glencourse (Kelani Ganga) | 10.86 | 🟢 Normal | -0.068 |  |
| 2026-12-09 16:00:13 | Nakkala (Kumbukkan Oya) | 3.70 | 🟢 Normal | -0.081 |  |
| 2026-12-09 16:01:20 | Weraganthota (Mahaweli Ganga) | 4.69 | 🟢 Normal | -0.111 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)