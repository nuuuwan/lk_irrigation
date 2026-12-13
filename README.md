# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_14:07:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,453 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 14:07:26 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:07:15 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.038 |  |
| 2026-12-13 14:05:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:05:32 | Moragaswewa (Deduru Oya) | 3.68 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-13 14:05:29 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.019 |  |
| 2026-12-13 14:05:20 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 14:04:40 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:04:39 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:04:30 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.067 |  |
| 2026-12-13 14:04:16 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 14:04:00 | Manampitiya (Mahaweli Ganga) | 4.81 | 🟠 Minor Flood | -0.047 |  |
| 2026-12-13 14:03:52 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:03:23 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.057 |  |
| 2026-12-13 14:03:12 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:03:01 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.070 |  |
| 2026-12-13 14:02:59 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-13 14:02:57 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.011 |  |
| 2026-12-13 14:02:53 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:02:47 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:02:32 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 14:02:31 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:02:27 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:02:15 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.497 |  |
| 2026-12-13 14:02:00 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-13 14:01:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:01:22 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-13 14:01:16 | Thanamalwila (Kirindi Oya) | 1.09 | 🟢 Normal | -0.020 |  |
| 2026-12-13 14:00:54 | Weraganthota (Mahaweli Ganga) | -0.28 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 14:00:15 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 14:04:00 | Manampitiya (Mahaweli Ganga) | 4.81 | 🟠 Minor Flood | -0.047 |  |
| 2026-12-13 14:02:00 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-13 14:05:32 | Moragaswewa (Deduru Oya) | 3.68 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-13 14:05:20 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 14:02:59 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-13 14:02:32 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 14:00:54 | Weraganthota (Mahaweli Ganga) | -0.28 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 14:04:16 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 14:00:15 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:01:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:02:11 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:01:45 | Galgamuwa (Mee Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:03:12 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:02:47 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:05:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:03:52 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:04:39 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:02:53 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 14:04:40 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:07:26 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:02:27 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-13 14:02:31 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.011 |  |
| 2026-12-13 14:02:57 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.011 |  |
| 2026-12-13 13:10:32 | Panadugama (Nilwala Ganga) | 3.51 | 🟢 Normal | -0.018 |  |
| 2026-12-13 13:15:14 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-13 14:05:29 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.019 |  |
| 2026-12-13 14:01:16 | Thanamalwila (Kirindi Oya) | 1.09 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:05:33 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.020 |  |
| 2026-12-13 14:01:22 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:01:52 | Thanthirimale (Malwathu Oya) | 2.92 | 🟢 Normal | -0.030 |  |
| 2026-12-13 14:07:15 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.038 |  |
| 2026-12-13 13:08:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.047 |  |
| 2026-12-13 13:00:43 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.050 |  |
| 2026-12-13 14:03:23 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.057 |  |
| 2026-12-13 14:04:30 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.067 |  |
| 2026-12-13 14:03:01 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.070 |  |
| 2026-12-13 13:06:04 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.084 |  |
| 2026-12-13 14:02:15 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.497 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)