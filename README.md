# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_00:04:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,462 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **23** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 00:04:39 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 00:04:34 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:04:13 | Manampitiya (Mahaweli Ganga) | 5.28 | 🟠 Minor Flood | -0.010 |  |
| 2026-12-08 00:04:09 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.031 |  |
| 2026-12-08 00:03:46 | Hanwella (Kelani Ganga) | 3.21 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 00:03:39 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | -0.090 |  |
| 2026-12-08 00:03:32 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-08 00:03:23 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.225 |  |
| 2026-12-08 00:03:11 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | -0.021 |  |
| 2026-12-08 00:03:06 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | -0.079 |  |
| 2026-12-08 00:02:47 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:23 | Giriulla (Maha Oya) | 4.16 | 🟢 Normal | -0.116 |  |
| 2026-12-08 00:02:23 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-08 00:02:20 | Peradeniya (Mahaweli Ganga) | 3.66 | 🟢 Normal | -0.040 |  |
| 2026-12-08 00:02:10 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-08 00:02:08 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.036 |  |
| 2026-12-08 00:02:00 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:01:45 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-08 00:01:42 | Nakkala (Kumbukkan Oya) | 2.93 | 🟢 Normal | 1.943 | 🔺 Rising |
| 2026-12-08 00:01:37 | Moragaswewa (Deduru Oya) | 4.95 | 🟡 Alert | 0.095 | 🔺 Rising |
| 2026-12-08 00:01:27 | Glencourse (Kelani Ganga) | 11.48 | 🟢 Normal | -0.074 |  |
| 2026-12-07 23:33:24 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 00:04:39 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 00:04:13 | Manampitiya (Mahaweli Ganga) | 5.28 | 🟠 Minor Flood | -0.010 |  |
| 2026-12-08 00:01:37 | Moragaswewa (Deduru Oya) | 4.95 | 🟡 Alert | 0.095 | 🔺 Rising |
| 2026-12-07 23:02:16 | Horowpothana (Yan Oya) | 6.51 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-12-07 22:05:16 | Panadugama (Nilwala Ganga) | 5.65 | 🟡 Alert | -0.022 |  |
| 2026-12-08 00:01:42 | Nakkala (Kumbukkan Oya) | 2.93 | 🟢 Normal | 1.943 | 🔺 Rising |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-08 00:03:46 | Hanwella (Kelani Ganga) | 3.21 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 00:02:23 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-07 23:05:26 | Badalgama (Maha Oya) | 4.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 00:01:45 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-07 23:06:33 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:02:07 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:00 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:06:38 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:04:34 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:18:10 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:08 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:47 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:13:08 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:03:30 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:33:24 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:01:07 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-08 00:02:10 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:05:49 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-08 00:03:32 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:11:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.020 |  |
| 2026-12-08 00:03:11 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | -0.021 |  |
| 2026-12-08 00:04:09 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.031 |  |
| 2026-12-08 00:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.036 |  |
| 2026-12-08 00:02:20 | Peradeniya (Mahaweli Ganga) | 3.66 | 🟢 Normal | -0.040 |  |
| 2026-12-08 00:01:27 | Glencourse (Kelani Ganga) | 11.48 | 🟢 Normal | -0.074 |  |
| 2026-12-08 00:03:06 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | -0.079 |  |
| 2026-12-07 23:07:15 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | -0.080 |  |
| 2026-12-08 00:03:39 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | -0.090 |  |
| 2026-12-08 00:02:23 | Giriulla (Maha Oya) | 4.16 | 🟢 Normal | -0.116 |  |
| 2026-12-08 00:03:23 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.225 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)