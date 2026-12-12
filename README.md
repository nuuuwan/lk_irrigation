# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_02:03:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,977 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 02:03:18 | Ellagawa (Kalu Ganga) | 5.91 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-13 02:02:58 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.019 |  |
| 2026-12-13 02:02:53 | Nakkala (Kumbukkan Oya) | 2.05 | 🟢 Normal | -0.076 |  |
| 2026-12-13 02:02:35 | Norwood (Kelani Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:02:29 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | -0.022 |  |
| 2026-12-13 02:02:09 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-13 02:01:57 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-13 02:01:37 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:01:15 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 02:01:09 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | -0.031 |  |
| 2026-12-13 01:33:14 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 01:29:49 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.036 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 01:14:25 | Manampitiya (Mahaweli Ganga) | 3.37 | 🟡 Alert | 0.176 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 02:02:09 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-13 01:09:30 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-13 00:04:53 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 02:03:18 | Ellagawa (Kalu Ganga) | 5.91 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-13 01:06:00 | Hanwella (Kelani Ganga) | 2.55 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-13 01:01:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-13 01:08:04 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-13 01:14:50 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-13 02:01:15 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 01:01:55 | Glencourse (Kelani Ganga) | 11.07 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 01:05:39 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 00:12:08 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-13 01:19:25 | Giriulla (Maha Oya) | 1.70 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 01:02:18 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 01:09:03 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:02:35 | Norwood (Kelani Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:01:37 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 01:22:08 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:16:54 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 01:08:51 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 01:01:13 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-13 00:14:09 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-12-13 01:07:40 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | -0.010 |  |
| 2026-12-13 01:02:03 | Moragaswewa (Deduru Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-13 01:04:39 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-13 01:09:28 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.019 |  |
| 2026-12-13 02:02:58 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.019 |  |
| 2026-12-13 01:05:15 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-13 02:02:29 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | -0.022 |  |
| 2026-12-13 02:01:57 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-13 02:01:09 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | -0.031 |  |
| 2026-12-13 01:29:49 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.036 |  |
| 2026-12-13 02:02:53 | Nakkala (Kumbukkan Oya) | 2.05 | 🟢 Normal | -0.076 |  |
| 2026-12-13 01:04:11 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.125 |  |
| 2026-12-13 01:10:37 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.151 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)