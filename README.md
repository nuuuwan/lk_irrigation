# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_17:16:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,222 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 17:16:48 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-07 17:15:51 | Yaka Wewa (Ma Oya) | 0.71 | 🟢 Normal | -0.008 |  |
| 2026-12-07 17:15:04 | Horowpothana (Yan Oya) | 6.28 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 17:11:17 | Panadugama (Nilwala Ganga) | 5.75 | 🟡 Alert | -0.029 |  |
| 2026-12-07 17:09:55 | Dunamale (Aththanagalu Oya) | 2.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 17:09:33 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 17:08:25 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.019 |  |
| 2026-12-07 17:06:47 | Rathnapura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-07 17:06:43 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.027 |  |
| 2026-12-07 17:06:21 | Peradeniya (Mahaweli Ganga) | 4.30 | 🟢 Normal | -0.190 |  |
| 2026-12-07 17:06:17 | Holombuwa (Kelani Ganga) | 2.73 | 🟢 Normal | -0.179 |  |
| 2026-12-07 17:06:00 | Kithulgala (Kelani Ganga) | 2.18 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-07 17:05:42 | Galgamuwa (Mee Oya) | 1.80 | 🟢 Normal | 0.172 | 🔺 Rising |
| 2026-12-07 17:05:26 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.074 |  |
| 2026-12-07 17:05:20 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-07 17:05:01 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | -0.029 |  |
| 2026-12-07 17:04:46 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.058 |  |
| 2026-12-07 17:04:31 | Siyambalanduwa (Heda Oya) | 2.28 | 🟢 Normal | -0.134 |  |
| 2026-12-07 17:04:24 | Badalgama (Maha Oya) | 3.59 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-07 17:03:29 | Nakkala (Kumbukkan Oya) | 2.16 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-07 17:03:28 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-07 17:03:26 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.081 |  |
| 2026-12-07 17:03:19 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.059 |  |
| 2026-12-07 17:03:07 | Glencourse (Kelani Ganga) | 11.24 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-07 17:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.21 | 🟢 Normal | -0.030 |  |
| 2026-12-07 17:02:27 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 17:02:18 | Weraganthota (Mahaweli Ganga) | 3.05 | 🟢 Normal | -0.251 |  |
| 2026-12-07 17:02:14 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 17:01:35 | Giriulla (Maha Oya) | 3.97 | 🟢 Normal | 0.353 | 🔺 Rising |
| 2026-12-07 17:01:34 | Thaldena (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.040 |  |
| 2026-12-07 17:01:16 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-07 17:01:13 | Moragaswewa (Deduru Oya) | 3.75 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-07 17:01:12 | Manampitiya (Mahaweli Ganga) | 5.18 | 🟠 Minor Flood | 0.136 | 🔺 Rising |
| 2026-12-07 17:01:11 | Thanthirimale (Malwathu Oya) | 1.83 | 🟢 Normal | -0.030 |  |
| 2026-12-07 17:01:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-07 17:00:56 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 17:00:50 | Moraketiya (Walawe Ganga) | 2.67 | 🟢 Normal | 0.837 | 🔺 Rising |
| 2026-12-07 17:00:16 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 16:58:55 | Baddegama (Gin Ganga) | 2.58 | 🟢 Normal | -0.034 |  |
| 2026-12-07 16:57:10 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 17:01:12 | Manampitiya (Mahaweli Ganga) | 5.18 | 🟠 Minor Flood | 0.136 | 🔺 Rising |
| 2026-12-07 17:00:16 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 17:15:04 | Horowpothana (Yan Oya) | 6.28 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 17:11:17 | Panadugama (Nilwala Ganga) | 5.75 | 🟡 Alert | -0.029 |  |
| 2026-12-07 17:00:50 | Moraketiya (Walawe Ganga) | 2.67 | 🟢 Normal | 0.837 | 🔺 Rising |
| 2026-12-07 17:01:35 | Giriulla (Maha Oya) | 3.97 | 🟢 Normal | 0.353 | 🔺 Rising |
| 2026-12-07 17:05:42 | Galgamuwa (Mee Oya) | 1.80 | 🟢 Normal | 0.172 | 🔺 Rising |
| 2026-12-07 17:04:24 | Badalgama (Maha Oya) | 3.59 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-07 17:02:27 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 17:06:00 | Kithulgala (Kelani Ganga) | 2.18 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-07 17:03:07 | Glencourse (Kelani Ganga) | 11.24 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-07 17:03:29 | Nakkala (Kumbukkan Oya) | 2.16 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-07 17:01:16 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-07 17:09:33 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 17:01:13 | Moragaswewa (Deduru Oya) | 3.75 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-07 17:00:56 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 17:09:55 | Dunamale (Aththanagalu Oya) | 2.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 17:01:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-07 17:02:14 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 17:15:51 | Yaka Wewa (Ma Oya) | 0.71 | 🟢 Normal | -0.008 |  |
| 2026-12-07 17:03:28 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-07 17:16:48 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-07 17:08:25 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.019 |  |
| 2026-12-07 17:05:20 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-07 17:06:47 | Rathnapura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-07 17:06:43 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.027 |  |
| 2026-12-07 17:05:01 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | -0.029 |  |
| 2026-12-07 17:01:11 | Thanthirimale (Malwathu Oya) | 1.83 | 🟢 Normal | -0.030 |  |
| 2026-12-07 17:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.21 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:58:55 | Baddegama (Gin Ganga) | 2.58 | 🟢 Normal | -0.034 |  |
| 2026-12-07 17:01:34 | Thaldena (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.040 |  |
| 2026-12-07 17:04:46 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.058 |  |
| 2026-12-07 17:03:19 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.059 |  |
| 2026-12-07 17:05:26 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.074 |  |
| 2026-12-07 17:03:26 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.081 |  |
| 2026-12-07 17:04:31 | Siyambalanduwa (Heda Oya) | 2.28 | 🟢 Normal | -0.134 |  |
| 2026-12-07 17:06:17 | Holombuwa (Kelani Ganga) | 2.73 | 🟢 Normal | -0.179 |  |
| 2026-12-07 17:06:21 | Peradeniya (Mahaweli Ganga) | 4.30 | 🟢 Normal | -0.190 |  |
| 2026-12-07 17:02:18 | Weraganthota (Mahaweli Ganga) | 3.05 | 🟢 Normal | -0.251 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)