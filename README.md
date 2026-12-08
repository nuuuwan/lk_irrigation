# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_01:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,386 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Peradeniya — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **10** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 01:03:15 | Thaldena (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.081 |  |
| 2026-12-09 01:03:02 | Deraniyagala (Kelani Ganga) | 1.01 | 🟢 Normal | -0.031 |  |
| 2026-12-09 01:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | -0.040 |  |
| 2026-12-09 01:02:57 | Thanamalwila (Kirindi Oya) | 2.12 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-09 01:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-09 01:02:28 | Siyambalanduwa (Heda Oya) | 2.44 | 🟢 Normal | -0.147 |  |
| 2026-12-09 01:01:29 | Moragaswewa (Deduru Oya) | 7.10 | 🔴 Major Flood | 0.080 | 🔺 Rising |
| 2026-12-09 01:01:07 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-09 01:00:27 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.041 |  |
| 2026-12-09 01:00:19 | Peradeniya (Mahaweli Ganga) | 5.18 | 🟡 Alert | 0.023 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 01:01:29 | Moragaswewa (Deduru Oya) | 7.10 | 🔴 Major Flood | 0.080 | 🔺 Rising |
| 2026-12-09 00:06:14 | Manampitiya (Mahaweli Ganga) | 5.44 | 🟠 Minor Flood | 0.005 |  |
| 2026-12-09 00:07:55 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 01:00:19 | Peradeniya (Mahaweli Ganga) | 5.18 | 🟡 Alert | 0.023 | 🔺 Rising |
| 2026-12-09 00:07:09 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.000 |  |
| 2026-12-09 00:06:21 | Padiyathalawa (Maduru Oya) | 4.30 | 🟡 Alert | -0.205 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-09 00:04:15 | Giriulla (Maha Oya) | 4.29 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-09 01:01:07 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-09 01:02:57 | Thanamalwila (Kirindi Oya) | 2.12 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-09 00:07:58 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 00:07:51 | Badalgama (Maha Oya) | 4.14 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-09 00:03:44 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-09 01:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-09 00:16:50 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-09 00:00:31 | Moraketiya (Walawe Ganga) | 2.20 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-09 00:04:21 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 00:03:10 | Kuda Oya (Kirindi Oya) | 2.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 00:02:08 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:04:57 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:32:57 | Dunamale (Aththanagalu Oya) | 2.56 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:06:11 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:18:18 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:15:03 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.009 |  |
| 2026-12-09 00:04:24 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-09 00:03:19 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-12-09 00:03:29 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.011 |  |
| 2026-12-09 00:16:39 | Nawalapitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.016 |  |
| 2026-12-09 00:07:06 | Pitabeddara (Nilwala Ganga) | 1.64 | 🟢 Normal | -0.018 |  |
| 2026-12-09 00:03:11 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-09 01:03:02 | Deraniyagala (Kelani Ganga) | 1.01 | 🟢 Normal | -0.031 |  |
| 2026-12-09 01:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | -0.040 |  |
| 2026-12-09 01:00:27 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.041 |  |
| 2026-12-09 01:03:15 | Thaldena (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.081 |  |
| 2026-12-09 00:17:25 | Holombuwa (Kelani Ganga) | 1.96 | 🟢 Normal | -0.111 |  |
| 2026-12-09 01:02:28 | Siyambalanduwa (Heda Oya) | 2.44 | 🟢 Normal | -0.147 |  |
| 2026-12-09 00:03:57 | Nakkala (Kumbukkan Oya) | 3.20 | 🟢 Normal | -0.212 |  |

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

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)