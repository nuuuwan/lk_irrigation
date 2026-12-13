# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_01:17:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,871 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 01:17:59 | Badalgama (Maha Oya) | 3.06 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-14 01:13:18 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.008 |  |
| 2026-12-14 01:12:52 | Putupaula (Kalu Ganga) | 0.59 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-14 01:07:27 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.064 |  |
| 2026-12-14 01:06:58 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:05:58 | Magura (Kalu Ganga) | 3.12 | 🟢 Normal | -0.047 |  |
| 2026-12-14 01:05:53 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-14 01:05:35 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:05:24 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | -0.010 |  |
| 2026-12-14 01:05:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:04:59 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 01:04:58 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.040 |  |
| 2026-12-14 01:04:37 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 01:04:11 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.039 |  |
| 2026-12-14 01:03:56 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.318 |  |
| 2026-12-14 01:03:46 | Giriulla (Maha Oya) | 1.92 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 01:03:44 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.288 | 🔺 Rising |
| 2026-12-14 01:03:20 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-14 01:03:11 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-14 01:02:47 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:49 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:37 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:37 | Moragaswewa (Deduru Oya) | 4.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:01:29 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:24 | Padiyathalawa (Maduru Oya) | 1.49 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:01:23 | Peradeniya (Mahaweli Ganga) | 3.81 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-14 01:01:20 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:19 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2026-12-14 01:01:14 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-14 01:00:13 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | -0.054 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 00:06:30 | Manampitiya (Mahaweli Ganga) | 3.67 | 🟡 Alert | -0.074 |  |
| 2026-12-14 00:24:16 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 5.400 | 🔺 Rising |
| 2026-12-14 00:23:17 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.782 | 🔺 Rising |
| 2026-12-14 01:03:44 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.288 | 🔺 Rising |
| 2026-12-14 01:03:11 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-14 01:03:20 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-14 01:12:52 | Putupaula (Kalu Ganga) | 0.59 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 01:03:46 | Giriulla (Maha Oya) | 1.92 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 01:01:23 | Peradeniya (Mahaweli Ganga) | 3.81 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-14 01:04:59 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 01:01:24 | Padiyathalawa (Maduru Oya) | 1.49 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:05:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:01:37 | Moragaswewa (Deduru Oya) | 4.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 01:04:37 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 01:17:59 | Badalgama (Maha Oya) | 3.06 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-14 00:03:01 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:49 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:20 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:02:47 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:05:35 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:06:58 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:29 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:01:37 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 01:13:18 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.008 |  |
| 2026-12-14 01:05:24 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | -0.010 |  |
| 2026-12-14 01:01:14 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-14 00:03:08 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.014 |  |
| 2026-12-14 01:05:53 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-14 01:01:19 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2026-12-14 00:01:44 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.038 |  |
| 2026-12-14 01:04:11 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.039 |  |
| 2026-12-14 01:04:58 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.040 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 01:05:58 | Magura (Kalu Ganga) | 3.12 | 🟢 Normal | -0.047 |  |
| 2026-12-14 01:00:13 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | -0.054 |  |
| 2026-12-14 01:07:27 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.064 |  |
| 2026-12-14 01:03:56 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.318 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)