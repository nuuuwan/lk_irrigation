# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_15:20:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,738 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 15:20:49 | Katharagama (Menik Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:15:02 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2026-12-30 15:14:04 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | -0.133 |  |
| 2026-12-30 15:10:37 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.030 |  |
| 2026-12-30 15:10:21 | Rathnapura (Kalu Ganga) | 2.44 | 🟢 Normal | -0.088 |  |
| 2026-12-30 15:09:29 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:08:59 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:07:36 | Norwood (Kelani Ganga) | 1.36 | 🟢 Normal | 0.278 | 🔺 Rising |
| 2026-12-30 15:06:50 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | -0.053 |  |
| 2026-12-30 15:06:37 | Thaldena (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-30 15:05:24 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:04:45 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:04:35 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:04:20 | Ellagawa (Kalu Ganga) | 5.33 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-30 15:04:18 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:03:49 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-30 15:03:46 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-30 15:03:42 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.103 |  |
| 2026-12-30 15:03:41 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-30 15:03:22 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.048 |  |
| 2026-12-30 15:03:18 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.072 |  |
| 2026-12-30 15:02:59 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.089 |  |
| 2026-12-30 15:02:50 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | -0.032 |  |
| 2026-12-30 15:02:47 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.038 |  |
| 2026-12-30 15:02:45 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:32 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-30 15:02:32 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.070 |  |
| 2026-12-30 15:02:30 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:02:19 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-30 15:02:17 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.040 |  |
| 2026-12-30 15:02:13 | Katharagama (Menik Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:01:49 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-30 15:01:45 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.074 |  |
| 2026-12-30 15:01:39 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 15:01:38 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 15:01:29 | Horowpothana (Yan Oya) | 3.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 15:01:15 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:01:08 | Thanamalwila (Kirindi Oya) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-30 15:00:51 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:45:26 | Thanthirimale (Malwathu Oya) | 1.55 | 🟢 Normal | -0.074 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 15:01:39 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 15:02:32 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-30 15:07:36 | Norwood (Kelani Ganga) | 1.36 | 🟢 Normal | 0.278 | 🔺 Rising |
| 2026-12-30 15:06:37 | Thaldena (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-30 15:02:19 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-30 15:03:49 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-30 15:01:49 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-30 15:04:20 | Ellagawa (Kalu Ganga) | 5.33 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-30 15:01:29 | Horowpothana (Yan Oya) | 3.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 15:01:38 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 15:04:45 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:00:51 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:04:18 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:08:59 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:20:49 | Katharagama (Menik Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:09:29 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:03:46 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-30 15:03:41 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-30 15:05:24 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:10:37 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.030 |  |
| 2026-12-30 15:02:50 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | -0.032 |  |
| 2026-12-30 15:15:02 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2026-12-30 15:02:47 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.038 |  |
| 2026-12-30 15:02:17 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.040 |  |
| 2026-12-30 15:03:22 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.048 |  |
| 2026-12-30 15:02:30 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:01:15 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:06:50 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | -0.053 |  |
| 2026-12-30 15:01:08 | Thanamalwila (Kirindi Oya) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-30 15:02:32 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.070 |  |
| 2026-12-30 15:03:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.072 |  |
| 2026-12-30 15:01:45 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.074 |  |
| 2026-12-30 15:10:21 | Rathnapura (Kalu Ganga) | 2.44 | 🟢 Normal | -0.088 |  |
| 2026-12-30 15:02:59 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.089 |  |
| 2026-12-30 15:03:42 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.103 |  |
| 2026-12-30 15:14:04 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | -0.133 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)