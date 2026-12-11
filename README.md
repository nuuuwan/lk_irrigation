# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_15:05:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,682 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 15:05:36 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:05:30 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:23 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:17 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:13 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.009 |  |
| 2026-12-11 15:05:08 | Badalgama (Maha Oya) | 3.20 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:04:59 | Ellagawa (Kalu Ganga) | 5.05 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:04:47 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:04:17 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-11 15:04:07 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:04:02 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:03:49 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:03:37 | Galgamuwa (Mee Oya) | 1.81 | 🟢 Normal | -0.047 |  |
| 2026-12-11 15:03:35 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:03:21 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:03:17 | Moragaswewa (Deduru Oya) | 2.20 | 🟢 Normal | -0.264 |  |
| 2026-12-11 15:03:08 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:02:55 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:02:52 | Manampitiya (Mahaweli Ganga) | 3.80 | 🟡 Alert | -0.068 |  |
| 2026-12-11 15:02:51 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:02:24 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-11 15:02:21 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.030 |  |
| 2026-12-11 15:02:17 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:01:42 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:01:35 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:01:35 | Peradeniya (Mahaweli Ganga) | 3.43 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-11 15:01:19 | Giriulla (Maha Oya) | 2.02 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:01:02 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:00:57 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:00:24 | Moraketiya (Walawe Ganga) | 1.48 | 🟢 Normal | -0.166 |  |
| 2026-12-11 15:00:12 | Weraganthota (Mahaweli Ganga) | 0.09 | 🟢 Normal | -0.098 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 14:01:23 | Thanthirimale (Malwathu Oya) | 7.14 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 15:02:52 | Manampitiya (Mahaweli Ganga) | 3.80 | 🟡 Alert | -0.068 |  |
| 2026-12-11 14:02:36 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-11 15:02:24 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-11 15:01:35 | Peradeniya (Mahaweli Ganga) | 3.43 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-11 15:04:17 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-11 15:01:42 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:01:35 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:03:35 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:17 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:04:47 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:07:22 | Dunamale (Aththanagalu Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:03:49 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:30 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:02:17 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 15:05:23 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:04:46 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:15:13 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 15:05:13 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.009 |  |
| 2026-12-11 15:05:36 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:04:02 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:03:08 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:02:55 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:02:51 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:01:02 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 15:01:19 | Giriulla (Maha Oya) | 2.02 | 🟢 Normal | -0.011 |  |
| 2026-12-11 14:01:58 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:04:59 | Ellagawa (Kalu Ganga) | 5.05 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:04:07 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-11 15:00:57 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:03:21 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.020 |  |
| 2026-12-11 15:05:08 | Badalgama (Maha Oya) | 3.20 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:11:13 | Horowpothana (Yan Oya) | 2.77 | 🟢 Normal | -0.027 |  |
| 2026-12-11 15:02:21 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.030 |  |
| 2026-12-11 15:03:37 | Galgamuwa (Mee Oya) | 1.81 | 🟢 Normal | -0.047 |  |
| 2026-12-11 15:00:12 | Weraganthota (Mahaweli Ganga) | 0.09 | 🟢 Normal | -0.098 |  |
| 2026-12-11 15:00:24 | Moraketiya (Walawe Ganga) | 1.48 | 🟢 Normal | -0.166 |  |
| 2026-12-11 15:03:17 | Moragaswewa (Deduru Oya) | 2.20 | 🟢 Normal | -0.264 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)