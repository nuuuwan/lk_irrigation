# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_18:05:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,848 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 18:05:54 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 18:05:38 | Horowpothana (Yan Oya) | 3.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 18:05:26 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:05:00 | Siyambalanduwa (Heda Oya) | 1.87 | 🟢 Normal | -0.038 |  |
| 2026-12-30 18:04:41 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -0.009 |  |
| 2026-12-30 18:04:33 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:04:32 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:04:22 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 18:04:19 | Thaldena (Mahaweli Ganga) | 1.42 | 🟢 Normal | -0.072 |  |
| 2026-12-30 18:04:11 | Thawalama (Gin Ganga) | 1.94 | 🟢 Normal | 0.379 | 🔺 Rising |
| 2026-12-30 18:03:58 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 18:03:55 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:57 | Hanwella (Kelani Ganga) | 1.44 | 🟢 Normal | -0.071 |  |
| 2026-12-30 18:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:02:27 | Panadugama (Nilwala Ganga) | 3.19 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:02:26 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | -0.050 |  |
| 2026-12-30 18:02:23 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-30 18:02:22 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:17 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.041 |  |
| 2026-12-30 18:02:10 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-30 18:02:09 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-30 18:01:57 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 18:01:52 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | -0.086 |  |
| 2026-12-30 18:01:46 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.042 |  |
| 2026-12-30 18:01:18 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-30 18:01:16 | Kuda Oya (Kirindi Oya) | 1.78 | 🟢 Normal | -0.043 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:00:10 | Nakkala (Kumbukkan Oya) | 1.86 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 17:09:40 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 18:01:57 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 18:04:11 | Thawalama (Gin Ganga) | 1.94 | 🟢 Normal | 0.379 | 🔺 Rising |
| 2026-12-30 18:02:10 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 18:02:09 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-30 18:05:54 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 17:05:21 | Katharagama (Menik Ganga) | 0.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 17:06:39 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 18:05:38 | Horowpothana (Yan Oya) | 3.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 18:03:58 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 18:04:33 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:22 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:19:56 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:07:58 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:03:55 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:05:26 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:08:25 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 18:04:41 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -0.009 |  |
| 2026-12-30 18:00:10 | Nakkala (Kumbukkan Oya) | 1.86 | 🟢 Normal | -0.010 |  |
| 2026-12-30 18:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:04:32 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:02:27 | Panadugama (Nilwala Ganga) | 3.19 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:03:09 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:18 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-30 18:02:23 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-30 18:05:00 | Siyambalanduwa (Heda Oya) | 1.87 | 🟢 Normal | -0.038 |  |
| 2026-12-30 18:04:22 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-30 18:02:17 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.041 |  |
| 2026-12-30 17:03:26 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.042 |  |
| 2026-12-30 18:01:46 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.042 |  |
| 2026-12-30 18:01:16 | Kuda Oya (Kirindi Oya) | 1.78 | 🟢 Normal | -0.043 |  |
| 2026-12-30 18:02:26 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | -0.050 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 18:02:57 | Hanwella (Kelani Ganga) | 1.44 | 🟢 Normal | -0.071 |  |
| 2026-12-30 18:04:19 | Thaldena (Mahaweli Ganga) | 1.42 | 🟢 Normal | -0.072 |  |
| 2026-12-30 18:01:52 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)