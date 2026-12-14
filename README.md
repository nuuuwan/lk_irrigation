# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_21:05:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,613 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Urawa — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 21:05:44 | Moragaswewa (Deduru Oya) | 3.95 | 🟢 Normal | -0.009 |  |
| 2026-12-14 21:05:24 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-14 21:05:02 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:04:38 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:04:30 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.064 |  |
| 2026-12-14 21:03:17 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.052 |  |
| 2026-12-14 21:03:16 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 21:03:15 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:03:08 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | -0.041 |  |
| 2026-12-14 21:03:04 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | -0.075 |  |
| 2026-12-14 21:02:56 | Manampitiya (Mahaweli Ganga) | 3.43 | 🟡 Alert | -0.030 |  |
| 2026-12-14 21:02:51 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.050 |  |
| 2026-12-14 21:02:46 | Badalgama (Maha Oya) | 3.19 | 🟢 Normal | -0.010 |  |
| 2026-12-14 21:02:39 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:02:22 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-14 21:02:22 | Dunamale (Aththanagalu Oya) | 1.38 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-14 21:02:10 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:02:09 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-14 21:02:02 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-14 21:01:09 | Wellawaya (Kirindi Oya) | 2.90 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-14 21:00:56 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 20:17:01 | Urawa (Nilwala Ganga) | 4.02 | 🟠 Minor Flood | 1.853 | 🔺 Rising |
| 2026-12-14 21:02:56 | Manampitiya (Mahaweli Ganga) | 3.43 | 🟡 Alert | -0.030 |  |
| 2026-12-14 21:01:09 | Wellawaya (Kirindi Oya) | 2.90 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-14 20:14:31 | Baddegama (Gin Ganga) | 1.63 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-14 21:02:22 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-14 20:04:40 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-14 21:05:24 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-14 20:01:38 | Pitabeddara (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-14 21:02:22 | Dunamale (Aththanagalu Oya) | 1.38 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-14 20:07:21 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-14 21:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-14 21:00:56 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 20:06:23 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 21:03:16 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 20:02:53 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 20:07:19 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 21:02:02 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:02:39 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:05:02 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:04:38 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-14 20:06:36 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:02:10 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 20:15:43 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:03:15 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 20:03:02 | Thanamalwila (Kirindi Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 21:05:44 | Moragaswewa (Deduru Oya) | 3.95 | 🟢 Normal | -0.009 |  |
| 2026-12-14 21:02:09 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-14 21:02:46 | Badalgama (Maha Oya) | 3.19 | 🟢 Normal | -0.010 |  |
| 2026-12-14 20:00:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.99 | 🟢 Normal | -0.011 |  |
| 2026-12-14 20:05:27 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.012 |  |
| 2026-12-14 19:11:18 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | -0.022 |  |
| 2026-12-14 21:03:08 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | -0.041 |  |
| 2026-12-14 21:02:51 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.050 |  |
| 2026-12-14 21:03:17 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.052 |  |
| 2026-12-14 21:04:30 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.064 |  |
| 2026-12-14 21:03:04 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | -0.075 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)