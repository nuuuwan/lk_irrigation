# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_00:33:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,268 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 00:33:33 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.007 |  |
| 2026-12-10 00:32:13 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 00:22:21 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | -0.018 |  |
| 2026-12-10 00:20:13 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 00:12:59 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.017 |  |
| 2026-12-10 00:12:09 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-10 00:09:06 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | -0.039 |  |
| 2026-12-10 00:09:00 | Thanamalwila (Kirindi Oya) | 1.73 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-10 00:08:53 | Siyambalanduwa (Heda Oya) | 2.12 | 🟢 Normal | -0.162 |  |
| 2026-12-10 00:08:14 | Thaldena (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.028 |  |
| 2026-12-10 00:07:11 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-10 00:07:09 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:06:38 | Badalgama (Maha Oya) | 4.33 | 🟢 Normal | -0.029 |  |
| 2026-12-10 00:06:01 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 00:05:56 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.038 |  |
| 2026-12-10 00:05:48 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | -0.009 |  |
| 2026-12-10 00:05:29 | Padiyathalawa (Maduru Oya) | 2.05 | 🟢 Normal | -0.048 |  |
| 2026-12-10 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.32 | 🟢 Normal | -0.009 |  |
| 2026-12-10 00:04:29 | Kuda Oya (Kirindi Oya) | 1.95 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-10 00:04:27 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:04:21 | Moragaswewa (Deduru Oya) | 6.65 | 🟠 Minor Flood | -34.200 |  |
| 2026-12-10 00:03:44 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-10 00:03:31 | Giriulla (Maha Oya) | 3.41 | 🟢 Normal | -0.070 |  |
| 2026-12-10 00:03:31 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-10 00:03:28 | Nakkala (Kumbukkan Oya) | 2.40 | 🟢 Normal | -0.137 |  |
| 2026-12-10 00:03:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:03:24 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:02:41 | Moragaswewa (Deduru Oya) | 7.60 | 🔴 Major Flood | -34.200 |  |
| 2026-12-10 00:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-10 00:02:30 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:02:29 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.155 |  |
| 2026-12-10 00:02:00 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | -0.031 |  |
| 2026-12-10 00:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:01:53 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:01:18 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | -0.031 |  |
| 2026-12-10 00:01:12 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.042 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 00:04:21 | Moragaswewa (Deduru Oya) | 6.65 | 🟠 Minor Flood | -34.200 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 00:20:13 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 00:01:18 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | -0.031 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 00:12:09 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-10 00:03:44 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-10 00:07:11 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-10 00:03:31 | Glencourse (Kelani Ganga) | 10.68 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-10 00:04:29 | Kuda Oya (Kirindi Oya) | 1.95 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-10 00:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-10 00:09:00 | Thanamalwila (Kirindi Oya) | 1.73 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-10 00:32:13 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 00:03:24 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:04:27 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:02:30 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:03:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:33:33 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.007 |  |
| 2026-12-10 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.32 | 🟢 Normal | -0.009 |  |
| 2026-12-10 00:05:48 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | -0.009 |  |
| 2026-12-10 00:07:09 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:01:53 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-10 00:12:59 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.017 |  |
| 2026-12-10 00:22:21 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | -0.018 |  |
| 2026-12-10 00:06:01 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.020 |  |
| 2026-12-10 00:08:14 | Thaldena (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.028 |  |
| 2026-12-10 00:06:38 | Badalgama (Maha Oya) | 4.33 | 🟢 Normal | -0.029 |  |
| 2026-12-10 00:02:00 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | -0.031 |  |
| 2026-12-10 00:05:56 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.038 |  |
| 2026-12-10 00:09:06 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | -0.039 |  |
| 2026-12-10 00:01:12 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.042 |  |
| 2026-12-10 00:05:29 | Padiyathalawa (Maduru Oya) | 2.05 | 🟢 Normal | -0.048 |  |
| 2026-12-10 00:03:31 | Giriulla (Maha Oya) | 3.41 | 🟢 Normal | -0.070 |  |
| 2026-12-10 00:03:28 | Nakkala (Kumbukkan Oya) | 2.40 | 🟢 Normal | -0.137 |  |
| 2026-12-10 00:02:29 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.155 |  |
| 2026-12-10 00:08:53 | Siyambalanduwa (Heda Oya) | 2.12 | 🟢 Normal | -0.162 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)