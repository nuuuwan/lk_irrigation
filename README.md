# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_05:33:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,472 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 05:33:07 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | -0.020 |  |
| 2026-11-30 05:32:49 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-11-30 05:16:25 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:15:56 | Magura (Kalu Ganga) | 2.54 | 🟢 Normal | -0.120 |  |
| 2026-11-30 05:15:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.92 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-11-30 05:11:45 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:11:24 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:08:51 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:06:08 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-11-30 05:05:48 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:05:40 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:04:45 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | -0.089 |  |
| 2026-11-30 05:04:15 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:04:09 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.128 |  |
| 2026-11-30 05:04:01 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | -0.058 |  |
| 2026-11-30 05:04:00 | Putupaula (Kalu Ganga) | 1.28 | 🟢 Normal | -0.030 |  |
| 2026-11-30 05:03:59 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:03:55 | Pitabeddara (Nilwala Ganga) | 2.88 | 🟢 Normal | -0.096 |  |
| 2026-11-30 05:03:39 | Badalgama (Maha Oya) | 2.91 | 🟢 Normal | -0.022 |  |
| 2026-11-30 05:03:37 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -36.000 |  |
| 2026-11-30 05:03:36 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -36.000 |  |
| 2026-11-30 05:03:11 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.059 |  |
| 2026-11-30 05:03:08 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:02:33 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.086 |  |
| 2026-11-30 05:02:17 | Thanamalwila (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:02:12 | Rathnapura (Kalu Ganga) | 3.07 | 🟢 Normal | -0.119 |  |
| 2026-11-30 05:02:07 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:01:48 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | -0.005 |  |
| 2026-11-30 05:01:39 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:01:30 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-11-30 05:01:30 | Manampitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-30 05:01:23 | Ellagawa (Kalu Ganga) | 6.23 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-30 05:01:15 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:01:12 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | -0.096 |  |
| 2026-11-30 05:01:11 | Kuda Oya (Kirindi Oya) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:00:32 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 04:59:59 | Kithulgala (Kelani Ganga) | 1.50 | 🟢 Normal | 0.183 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 05:33:07 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | -0.020 |  |
| 2026-11-30 05:01:30 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-11-30 05:15:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.92 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-11-30 05:32:49 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-11-30 05:01:23 | Ellagawa (Kalu Ganga) | 6.23 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-30 05:01:30 | Manampitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-30 05:08:51 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:00:32 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:16:25 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:01:39 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:02:07 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:11:45 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:11:24 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:05:48 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:05:40 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:04:15 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 05:01:48 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | -0.005 |  |
| 2026-11-30 05:03:08 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:03:59 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:02:17 | Thanamalwila (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:01:15 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-11-30 05:01:11 | Kuda Oya (Kirindi Oya) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-30 04:03:39 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | -0.012 |  |
| 2026-11-30 05:06:08 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-11-30 05:03:39 | Badalgama (Maha Oya) | 2.91 | 🟢 Normal | -0.022 |  |
| 2026-11-30 05:04:00 | Putupaula (Kalu Ganga) | 1.28 | 🟢 Normal | -0.030 |  |
| 2026-11-30 05:04:01 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | -0.058 |  |
| 2026-11-30 05:03:11 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.059 |  |
| 2026-11-30 05:02:33 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.086 |  |
| 2026-11-30 05:04:45 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | -0.089 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-30 05:01:12 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | -0.096 |  |
| 2026-11-30 05:03:55 | Pitabeddara (Nilwala Ganga) | 2.88 | 🟢 Normal | -0.096 |  |
| 2026-11-30 05:02:12 | Rathnapura (Kalu Ganga) | 3.07 | 🟢 Normal | -0.119 |  |
| 2026-11-30 05:15:56 | Magura (Kalu Ganga) | 2.54 | 🟢 Normal | -0.120 |  |
| 2026-11-30 05:04:09 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.128 |  |
| 2026-11-30 05:03:37 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)