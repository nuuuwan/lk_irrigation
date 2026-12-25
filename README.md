# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_01:26:12-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,620 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 01:26:12 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-26 01:20:06 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.036 |  |
| 2026-12-26 01:13:16 | Panadugama (Nilwala Ganga) | 3.77 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 01:10:41 | Hanwella (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:10:39 | Baddegama (Gin Ganga) | 2.02 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-26 01:05:56 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:05:20 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:05:19 | Manampitiya (Mahaweli Ganga) | 3.82 | 🟡 Alert | 0.000 |  |
| 2026-12-26 01:04:49 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | -0.050 |  |
| 2026-12-26 01:04:39 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:04:37 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:04:31 | Magura (Kalu Ganga) | 2.36 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-26 01:04:26 | Rathnapura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:04:13 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:03:44 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 01:03:20 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 01:02:47 | Nakkala (Kumbukkan Oya) | 2.29 | 🟢 Normal | -0.215 |  |
| 2026-12-26 01:02:43 | Siyambalanduwa (Heda Oya) | 3.09 | 🟢 Normal | -0.334 |  |
| 2026-12-26 01:02:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:02:08 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-26 01:02:00 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-26 01:01:58 | Padiyathalawa (Maduru Oya) | 2.55 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-26 01:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:01:57 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:01:25 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | -0.096 |  |
| 2026-12-26 01:01:19 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:01:09 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | 0.604 | 🔺 Rising |
| 2026-12-26 01:00:40 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:00:38 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.037 |  |
| 2026-12-26 00:56:11 | Ellagawa (Kalu Ganga) | 4.81 | 🟢 Normal | 0.604 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 01:05:19 | Manampitiya (Mahaweli Ganga) | 3.82 | 🟡 Alert | 0.000 |  |
| 2026-12-26 00:04:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.645 | 🔺 Rising |
| 2026-12-26 01:01:09 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | 0.604 | 🔺 Rising |
| 2026-12-26 00:13:41 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-26 01:10:39 | Baddegama (Gin Ganga) | 2.02 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-26 00:05:43 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-26 01:26:12 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-26 01:01:58 | Padiyathalawa (Maduru Oya) | 2.55 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-26 01:02:00 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-26 01:02:08 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-26 01:13:16 | Panadugama (Nilwala Ganga) | 3.77 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 01:04:31 | Magura (Kalu Ganga) | 2.36 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-26 01:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 01:03:44 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 00:09:31 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 00:01:33 | Moragaswewa (Deduru Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:01:57 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:02:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:10:41 | Hanwella (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:05:56 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:00:40 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:05:20 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:04:13 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:04:39 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:07:16 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:01:19 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:04:37 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 01:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:04:26 | Rathnapura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:03:20 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-26 01:20:06 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.036 |  |
| 2026-12-26 01:00:38 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.037 |  |
| 2026-12-26 01:04:49 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | -0.050 |  |
| 2026-12-26 01:01:25 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | -0.096 |  |
| 2026-12-26 01:02:47 | Nakkala (Kumbukkan Oya) | 2.29 | 🟢 Normal | -0.215 |  |
| 2026-12-26 01:02:43 | Siyambalanduwa (Heda Oya) | 3.09 | 🟢 Normal | -0.334 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)