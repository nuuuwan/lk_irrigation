# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_05:33:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,836 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 05:33:13 | Horowpothana (Yan Oya) | 4.31 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-06 05:29:15 | Magura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.054 |  |
| 2026-12-06 05:18:03 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.054 |  |
| 2026-12-06 05:15:04 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.025 |  |
| 2026-12-06 05:11:36 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-06 05:11:14 | Rathnapura (Kalu Ganga) | 1.64 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-06 05:10:28 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 05:10:18 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:08:34 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-06 05:08:26 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:06:41 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.033 |  |
| 2026-12-06 05:06:41 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.032 |  |
| 2026-12-06 05:06:13 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.009 |  |
| 2026-12-06 05:06:04 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.097 |  |
| 2026-12-06 05:06:01 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 05:05:40 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 05:05:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:05:30 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | -0.085 |  |
| 2026-12-06 05:04:55 | Putupaula (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:04:46 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.054 |  |
| 2026-12-06 05:04:27 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:04:26 | Manampitiya (Mahaweli Ganga) | 3.88 | 🟡 Alert | 0.183 | 🔺 Rising |
| 2026-12-06 05:04:03 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:03:07 | Glencourse (Kelani Ganga) | 9.89 | 🟢 Normal | -0.069 |  |
| 2026-12-06 05:02:59 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-06 05:02:45 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | -0.005 |  |
| 2026-12-06 05:02:39 | Moragaswewa (Deduru Oya) | 4.20 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 05:02:28 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:02:15 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.051 |  |
| 2026-12-06 05:02:09 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | -1.705 |  |
| 2026-12-06 05:01:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.51 | 🟢 Normal | -0.015 |  |
| 2026-12-06 05:01:45 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:01:45 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-06 05:01:44 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-06 05:00:36 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.152 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 05:04:26 | Manampitiya (Mahaweli Ganga) | 3.88 | 🟡 Alert | 0.183 | 🔺 Rising |
| 2026-12-06 05:05:40 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 05:00:36 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-06 05:33:13 | Horowpothana (Yan Oya) | 4.31 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-06 05:08:34 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-06 05:11:36 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-06 05:02:39 | Moragaswewa (Deduru Oya) | 4.20 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 05:11:14 | Rathnapura (Kalu Ganga) | 1.64 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-06 05:01:45 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-06 05:06:01 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 05:02:28 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:05:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:04:27 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 05:10:28 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 05:04:03 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:01:45 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:10:18 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:08:26 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:04:55 | Putupaula (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 05:02:45 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | -0.005 |  |
| 2026-12-06 05:06:13 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.009 |  |
| 2026-12-06 04:01:35 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 05:02:59 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-06 05:01:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.51 | 🟢 Normal | -0.015 |  |
| 2026-12-06 05:01:44 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-06 04:00:41 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.021 |  |
| 2026-12-06 05:15:04 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.025 |  |
| 2026-12-06 05:06:41 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.032 |  |
| 2026-12-06 05:06:41 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.033 |  |
| 2026-12-06 05:02:15 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.051 |  |
| 2026-12-06 05:29:15 | Magura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.054 |  |
| 2026-12-06 05:03:07 | Glencourse (Kelani Ganga) | 9.89 | 🟢 Normal | -0.069 |  |
| 2026-12-06 05:05:30 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | -0.085 |  |
| 2026-12-06 05:06:04 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.097 |  |
| 2026-12-06 04:01:12 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | -0.104 |  |
| 2026-12-06 05:02:09 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | -1.705 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)