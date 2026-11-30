# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_02:30:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,253 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 02:30:07 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:11:54 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-01 02:07:49 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | -2.000 |  |
| 2026-12-01 02:07:31 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | -2.000 |  |
| 2026-12-01 02:06:30 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.046 |  |
| 2026-12-01 02:06:22 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:05:18 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 02:04:45 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:03:41 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 02:03:06 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:03:03 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | -0.031 |  |
| 2026-12-01 02:03:02 | Giriulla (Maha Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:03:02 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:03:02 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:02:47 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:46 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:27 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-01 02:02:13 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:09 | Moragaswewa (Deduru Oya) | 0.82 | 🟢 Normal | -0.040 |  |
| 2026-12-01 02:02:05 | Badalgama (Maha Oya) | 2.73 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:01:50 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 02:01:44 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:01:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 02:01:23 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.040 |  |
| 2026-12-01 02:01:17 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:01:12 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:00:42 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:00:21 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 02:03:41 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 01:06:11 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 02:11:54 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-01 01:00:28 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-01 02:05:18 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 02:01:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 02:02:27 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-01 02:01:50 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 02:03:06 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:01:17 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:30:07 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:47 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:46 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:00:21 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:00:42 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:02:13 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:29:56 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:01:44 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:06:22 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:01:12 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:06:13 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-01 02:03:02 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:04:45 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:03:02 | Giriulla (Maha Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:03:02 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-01 02:02:05 | Badalgama (Maha Oya) | 2.73 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:04:35 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:06:08 | Putupaula (Kalu Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-01 02:03:03 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | -0.031 |  |
| 2026-12-01 01:06:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.034 |  |
| 2026-12-01 01:08:56 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.037 |  |
| 2026-12-01 02:01:23 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.040 |  |
| 2026-12-01 02:02:09 | Moragaswewa (Deduru Oya) | 0.82 | 🟢 Normal | -0.040 |  |
| 2026-12-01 02:06:30 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.046 |  |
| 2026-12-01 02:07:49 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | -2.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)