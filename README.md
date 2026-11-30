# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_04:26:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,324 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 04:26:10 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | -0.031 |  |
| 2026-12-01 04:24:32 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:18:48 | Magura (Kalu Ganga) | 2.96 | 🟢 Normal | -0.672 |  |
| 2026-12-01 04:16:07 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | -0.065 |  |
| 2026-12-01 04:13:22 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | -0.017 |  |
| 2026-12-01 04:11:48 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:09:22 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.009 |  |
| 2026-12-01 04:08:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-01 04:07:14 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.082 |  |
| 2026-12-01 04:07:12 | Magura (Kalu Ganga) | 3.09 | 🟢 Normal | -0.672 |  |
| 2026-12-01 04:06:24 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-01 04:06:23 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:06:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-01 04:06:03 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-01 04:05:31 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 04:04:56 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:03:34 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.029 |  |
| 2026-12-01 04:03:07 | Badalgama (Maha Oya) | 2.72 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:03:03 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:03:02 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:02:57 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:02:48 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 04:02:38 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 04:02:27 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.039 |  |
| 2026-12-01 04:02:23 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.079 |  |
| 2026-12-01 04:02:01 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:01:59 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:01:58 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:01:57 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:01:51 | Horowpothana (Yan Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:01:42 | Manampitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:01:14 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | -0.030 |  |
| 2026-12-01 04:01:00 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:00:27 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | -0.051 |  |
| 2026-12-01 03:56:15 | Magura (Kalu Ganga) | 3.18 | 🟢 Normal | -0.672 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 04:16:07 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | -0.065 |  |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 04:06:03 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-01 04:08:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-01 04:02:48 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-01 04:05:31 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 04:06:24 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-01 04:02:38 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 04:02:57 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:03:02 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:01:00 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:04:56 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:07:06 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:02:01 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:10:53 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:59 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:03:03 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:24:32 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:06:23 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:15 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 04:11:48 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:10:46 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-01 04:09:22 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.009 |  |
| 2026-12-01 04:06:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-01 03:00:19 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:01:51 | Horowpothana (Yan Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:01:42 | Manampitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:03:07 | Badalgama (Maha Oya) | 2.72 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 04:13:22 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | -0.017 |  |
| 2026-12-01 04:03:34 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.029 |  |
| 2026-12-01 04:01:14 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | -0.030 |  |
| 2026-12-01 04:26:10 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | -0.031 |  |
| 2026-12-01 04:02:27 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.039 |  |
| 2026-12-01 04:00:27 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | -0.051 |  |
| 2026-12-01 04:02:23 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.079 |  |
| 2026-12-01 04:07:14 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.082 |  |
| 2026-12-01 04:18:48 | Magura (Kalu Ganga) | 2.96 | 🟢 Normal | -0.672 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)