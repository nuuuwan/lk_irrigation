# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_20:23:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,693 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 20:23:51 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.016 |  |
| 2026-12-13 20:11:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 20:10:24 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-13 20:10:21 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:08:16 | Nawalapitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | -0.009 |  |
| 2026-12-13 20:07:22 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 20:07:21 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-13 20:06:49 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.047 |  |
| 2026-12-13 20:06:37 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:06:23 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:06:11 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 20:05:38 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.086 |  |
| 2026-12-13 20:05:29 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:05:20 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:05:05 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-13 20:05:00 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.113 | 🔺 Rising |
| 2026-12-13 20:04:48 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-13 20:04:29 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:04:26 | Moragaswewa (Deduru Oya) | 3.94 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 20:04:14 | Manampitiya (Mahaweli Ganga) | 4.05 | 🟡 Alert | -0.122 |  |
| 2026-12-13 20:04:12 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:04:07 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 20:04:01 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.229 |  |
| 2026-12-13 20:03:36 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:03:21 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 20:03:15 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:03:15 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.066 |  |
| 2026-12-13 20:02:36 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 20:02:34 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-13 20:02:10 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:02:09 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-13 20:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:01:36 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-13 20:01:10 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | -0.027 |  |
| 2026-12-13 20:00:52 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-13 20:00:22 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.486 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 20:04:14 | Manampitiya (Mahaweli Ganga) | 4.05 | 🟡 Alert | -0.122 |  |
| 2026-12-13 20:00:22 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.486 | 🔺 Rising |
| 2026-12-13 20:02:34 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-13 20:04:48 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-13 20:05:00 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.113 | 🔺 Rising |
| 2026-12-13 20:06:11 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 20:07:21 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-13 20:00:52 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-13 20:04:07 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 20:10:24 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 20:11:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 20:04:26 | Moragaswewa (Deduru Oya) | 3.94 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 20:03:21 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 20:07:22 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 20:02:36 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 20:03:36 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:06:37 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:04:12 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 20:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:02:10 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:05:20 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:04:29 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:03:15 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:06:23 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:05:29 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:10:21 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 20:08:16 | Nawalapitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | -0.009 |  |
| 2026-12-13 20:01:36 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-13 20:23:51 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.016 |  |
| 2026-12-13 20:05:05 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-13 20:01:10 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | -0.027 |  |
| 2026-12-13 20:02:09 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 20:06:49 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.047 |  |
| 2026-12-13 20:03:15 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | -0.066 |  |
| 2026-12-13 20:05:38 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.086 |  |
| 2026-12-13 20:04:01 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.229 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)