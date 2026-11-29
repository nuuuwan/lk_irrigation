# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_21:09:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,195 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 21:09:42 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 21:07:52 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:07:46 | Panadugama (Nilwala Ganga) | 6.05 | 🟠 Minor Flood | 0.100 | 🔺 Rising |
| 2026-11-29 21:07:27 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:06:52 | Glencourse (Kelani Ganga) | 10.08 | 🟢 Normal | -0.009 |  |
| 2026-11-29 21:05:35 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.095 |  |
| 2026-11-29 21:05:23 | Baddegama (Gin Ganga) | 2.35 | 🟢 Normal | -0.050 |  |
| 2026-11-29 21:04:59 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 21:04:55 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:04:43 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:04:39 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 21:04:19 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 21:04:17 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.254 |  |
| 2026-11-29 21:04:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 21:03:49 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | -0.022 |  |
| 2026-11-29 21:03:36 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-11-29 21:03:16 | Urawa (Nilwala Ganga) | 2.80 | 🟡 Alert | -0.221 |  |
| 2026-11-29 21:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:59 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:58 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:02:57 | Putupaula (Kalu Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:02:49 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-11-29 21:02:37 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:18 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:15 | Hanwella (Kelani Ganga) | 2.17 | 🟢 Normal | -0.070 |  |
| 2026-11-29 21:02:13 | Ellagawa (Kalu Ganga) | 6.44 | 🟢 Normal | -0.089 |  |
| 2026-11-29 21:02:11 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 21:01:55 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:01:49 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 21:01:28 | Pitabeddara (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:01:21 | Rathnapura (Kalu Ganga) | 2.70 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-11-29 21:01:17 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:00:49 | Thalgahagoda (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 21:00:42 | Manampitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.030 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 21:07:46 | Panadugama (Nilwala Ganga) | 6.05 | 🟠 Minor Flood | 0.100 | 🔺 Rising |
| 2026-11-29 21:03:16 | Urawa (Nilwala Ganga) | 2.80 | 🟡 Alert | -0.221 |  |
| 2026-11-29 21:01:21 | Rathnapura (Kalu Ganga) | 2.70 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-11-29 20:14:59 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-11-29 21:04:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 21:02:11 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 21:00:49 | Thalgahagoda (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 21:04:39 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 21:09:42 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 21:02:37 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:59 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:07:52 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:07:27 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:01:55 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:04:43 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:02:18 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 21:06:52 | Glencourse (Kelani Ganga) | 10.08 | 🟢 Normal | -0.009 |  |
| 2026-11-29 21:04:19 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 21:01:49 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 21:02:49 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-11-29 21:03:36 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.019 |  |
| 2026-11-29 21:02:57 | Putupaula (Kalu Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:02:58 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:01:28 | Pitabeddara (Nilwala Ganga) | 3.86 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:04:55 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:01:17 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-11-29 21:04:59 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 21:03:49 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | -0.022 |  |
| 2026-11-29 21:00:42 | Manampitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.030 |  |
| 2026-11-29 21:05:23 | Baddegama (Gin Ganga) | 2.35 | 🟢 Normal | -0.050 |  |
| 2026-11-29 20:02:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.56 | 🟢 Normal | -0.062 |  |
| 2026-11-29 21:02:15 | Hanwella (Kelani Ganga) | 2.17 | 🟢 Normal | -0.070 |  |
| 2026-11-29 21:02:13 | Ellagawa (Kalu Ganga) | 6.44 | 🟢 Normal | -0.089 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-29 21:05:35 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.095 |  |
| 2026-11-29 21:04:17 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.254 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)