# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_01:30:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,331 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 01:30:25 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 6.411 | 🔺 Rising |
| 2026-11-30 01:29:12 | Thawalama (Gin Ganga) | 2.24 | 🟢 Normal | 6.411 | 🔺 Rising |
| 2026-11-30 01:11:50 | Rathnapura (Kalu Ganga) | 0.26 | 🟢 Normal | -2.918 |  |
| 2026-11-30 01:10:56 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.050 |  |
| 2026-11-30 01:08:38 | Baddegama (Gin Ganga) | 2.06 | 🟢 Normal | -0.181 |  |
| 2026-11-30 01:07:48 | Putupaula (Kalu Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-11-30 01:07:33 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:06:03 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-11-30 01:05:53 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:05:15 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:04:30 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:04:24 | Giriulla (Maha Oya) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-11-30 01:04:20 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:04:09 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.021 |  |
| 2026-11-30 01:03:54 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:03:34 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:02:55 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:46 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:42 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:02:25 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:02:16 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:07 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:01:44 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:01:43 | Pitabeddara (Nilwala Ganga) | 3.43 | 🟢 Normal | -0.121 |  |
| 2026-11-30 01:01:43 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:01:40 | Kuda Oya (Kirindi Oya) | 1.86 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:01:40 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-11-30 01:01:14 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:00:52 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 00:17:56 | Panadugama (Nilwala Ganga) | 6.09 | 🟠 Minor Flood | 0.000 |  |
| 2026-11-30 01:30:25 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 6.411 | 🔺 Rising |
| 2026-11-30 00:07:46 | Peradeniya (Mahaweli Ganga) | 2.72 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-11-30 01:06:03 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-11-29 23:01:23 | Thalgahagoda (Nilwala Ganga) | 1.37 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-30 01:02:16 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:07:33 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:05:53 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 01:01:44 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:01:14 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:08:03 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:01:43 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:00:52 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:04:20 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:02:42 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:03:34 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:03:54 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:39 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:05:15 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:01:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:04:30 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:01:40 | Kuda Oya (Kirindi Oya) | 1.86 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:46 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:55 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-30 01:04:24 | Giriulla (Maha Oya) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-11-30 01:07:48 | Putupaula (Kalu Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-11-30 01:01:40 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-11-30 01:04:09 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.021 |  |
| 2026-11-30 00:02:33 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-11-30 00:03:08 | Ellagawa (Kalu Ganga) | 6.23 | 🟢 Normal | -0.048 |  |
| 2026-11-30 01:10:56 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.050 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-30 01:01:43 | Pitabeddara (Nilwala Ganga) | 3.43 | 🟢 Normal | -0.121 |  |
| 2026-11-30 00:15:27 | Urawa (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.136 |  |
| 2026-11-30 01:08:38 | Baddegama (Gin Ganga) | 2.06 | 🟢 Normal | -0.181 |  |
| 2026-11-30 01:11:50 | Rathnapura (Kalu Ganga) | 0.26 | 🟢 Normal | -2.918 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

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

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)