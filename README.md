# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_02:02:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,413 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Peradeniya — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 02:02:35 | Siyambalanduwa (Heda Oya) | 2.35 | 🟢 Normal | -0.090 |  |
| 2026-12-09 02:02:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-09 02:02:05 | Thaldena (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.061 |  |
| 2026-12-09 02:01:40 | Kuda Oya (Kirindi Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-09 02:01:34 | Wellawaya (Kirindi Oya) | 1.62 | 🟢 Normal | -0.088 |  |
| 2026-12-09 02:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.81 | 🟢 Normal | -0.459 |  |
| 2026-12-09 02:00:46 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 02:00:21 | Glencourse (Kelani Ganga) | 11.30 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-09 01:57:19 | Holombuwa (Kelani Ganga) | 1.88 | 🟢 Normal | -0.048 |  |
| 2026-12-09 01:54:51 | Nawalapitiya (Mahaweli Ganga) | 1.86 | 🟢 Normal | -0.459 |  |
| 2026-12-09 01:40:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 01:01:29 | Moragaswewa (Deduru Oya) | 7.10 | 🔴 Major Flood | 0.080 | 🔺 Rising |
| 2026-12-09 01:03:43 | Manampitiya (Mahaweli Ganga) | 5.45 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 02:00:46 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 01:00:19 | Peradeniya (Mahaweli Ganga) | 5.18 | 🟡 Alert | 0.023 | 🔺 Rising |
| 2026-12-09 00:07:09 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.000 |  |
| 2026-12-09 01:09:02 | Padiyathalawa (Maduru Oya) | 4.00 | 🟡 Alert | -0.287 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-09 01:05:18 | Badalgama (Maha Oya) | 4.25 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-09 01:03:29 | Nakkala (Kumbukkan Oya) | 3.31 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-09 02:02:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-09 01:10:48 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-09 01:04:35 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-09 01:02:57 | Thanamalwila (Kirindi Oya) | 2.12 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 01:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-09 02:00:21 | Glencourse (Kelani Ganga) | 11.30 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-09 00:00:31 | Moraketiya (Walawe Ganga) | 2.20 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-09 01:04:43 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-09 01:07:28 | Giriulla (Maha Oya) | 4.33 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-09 01:40:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-09 01:05:24 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 01:03:44 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-09 00:02:08 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:04:57 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-09 01:16:36 | Katharagama (Menik Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 01:04:59 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-09 02:01:40 | Kuda Oya (Kirindi Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-09 01:15:30 | Panadugama (Nilwala Ganga) | 4.93 | 🟢 Normal | -0.008 |  |
| 2026-12-09 00:15:03 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.009 |  |
| 2026-12-09 00:07:06 | Pitabeddara (Nilwala Ganga) | 1.64 | 🟢 Normal | -0.018 |  |
| 2026-12-09 01:03:02 | Deraniyagala (Kelani Ganga) | 1.01 | 🟢 Normal | -0.031 |  |
| 2026-12-09 01:05:45 | Norwood (Kelani Ganga) | 1.06 | 🟢 Normal | -0.038 |  |
| 2026-12-09 01:57:19 | Holombuwa (Kelani Ganga) | 1.88 | 🟢 Normal | -0.048 |  |
| 2026-12-09 01:03:29 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.050 |  |
| 2026-12-09 02:02:05 | Thaldena (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.061 |  |
| 2026-12-09 02:01:34 | Wellawaya (Kirindi Oya) | 1.62 | 🟢 Normal | -0.088 |  |
| 2026-12-09 02:02:35 | Siyambalanduwa (Heda Oya) | 2.35 | 🟢 Normal | -0.090 |  |
| 2026-12-09 02:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.81 | 🟢 Normal | -0.459 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)