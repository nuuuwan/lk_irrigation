# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_12:11:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,026 measurements** from **39** stations.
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
| 2026-12-07 12:11:02 | Panadugama (Nilwala Ganga) | 5.92 | 🟡 Alert | -0.028 |  |
| 2026-12-07 12:09:15 | Manampitiya (Mahaweli Ganga) | 4.64 | 🟠 Minor Flood | 0.028 | 🔺 Rising |
| 2026-12-07 12:08:56 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 12:07:49 | Deraniyagala (Kelani Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:07:42 | Holombuwa (Kelani Ganga) | 1.98 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-07 12:06:27 | Galgamuwa (Mee Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:06:24 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:06:24 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-07 12:06:17 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:06:17 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.027 |  |
| 2026-12-07 12:05:56 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-07 12:05:38 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 12:05:20 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.030 |  |
| 2026-12-07 12:05:19 | Giriulla (Maha Oya) | 2.36 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 12:05:00 | Pitabeddara (Nilwala Ganga) | 1.77 | 🟢 Normal | -0.051 |  |
| 2026-12-07 12:04:58 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:04:23 | Padiyathalawa (Maduru Oya) | 2.25 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-07 12:04:12 | Moragaswewa (Deduru Oya) | 3.60 | 🟢 Normal | -0.040 |  |
| 2026-12-07 12:04:11 | Badalgama (Maha Oya) | 3.47 | 🟢 Normal | -0.051 |  |
| 2026-12-07 12:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | -0.020 |  |
| 2026-12-07 12:04:07 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:04:02 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:53 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:38 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:19 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-07 12:03:06 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:04 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.058 |  |
| 2026-12-07 12:03:02 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.039 |  |
| 2026-12-07 12:02:50 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.087 |  |
| 2026-12-07 12:02:44 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 12:02:28 | Weraganthota (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-07 12:02:05 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.019 |  |
| 2026-12-07 12:01:53 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.014 |  |
| 2026-12-07 12:01:23 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:01:13 | Nawalapitiya (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.062 |  |
| 2026-12-07 12:01:13 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-07 12:01:09 | Peradeniya (Mahaweli Ganga) | 4.62 | 🟢 Normal | -0.011 |  |
| 2026-12-07 12:00:53 | Siyambalanduwa (Heda Oya) | 3.10 | 🟢 Normal | -0.073 |  |
| 2026-12-07 12:00:38 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | -0.052 |  |
| 2026-12-07 12:00:26 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 12:09:15 | Manampitiya (Mahaweli Ganga) | 4.64 | 🟠 Minor Flood | 0.028 | 🔺 Rising |
| 2026-12-07 12:00:26 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-07 12:05:38 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 12:11:02 | Panadugama (Nilwala Ganga) | 5.92 | 🟡 Alert | -0.028 |  |
| 2026-12-07 12:04:23 | Padiyathalawa (Maduru Oya) | 2.25 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-07 12:07:42 | Holombuwa (Kelani Ganga) | 1.98 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-07 12:02:28 | Weraganthota (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-07 12:06:24 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-07 12:01:13 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-07 12:02:44 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 12:08:56 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 12:03:19 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-07 12:05:19 | Giriulla (Maha Oya) | 2.36 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 12:03:38 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:01:23 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:06:27 | Galgamuwa (Mee Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:53 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:07:49 | Deraniyagala (Kelani Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:04:58 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:03:06 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-07 12:06:24 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:04:07 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:06:17 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-07 12:01:09 | Peradeniya (Mahaweli Ganga) | 4.62 | 🟢 Normal | -0.011 |  |
| 2026-12-07 12:01:53 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.014 |  |
| 2026-12-07 12:02:05 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.019 |  |
| 2026-12-07 12:05:56 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-07 12:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.36 | 🟢 Normal | -0.020 |  |
| 2026-12-07 12:06:17 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.027 |  |
| 2026-12-07 12:05:20 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.030 |  |
| 2026-12-07 12:03:02 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.039 |  |
| 2026-12-07 12:04:12 | Moragaswewa (Deduru Oya) | 3.60 | 🟢 Normal | -0.040 |  |
| 2026-12-07 12:05:00 | Pitabeddara (Nilwala Ganga) | 1.77 | 🟢 Normal | -0.051 |  |
| 2026-12-07 12:04:11 | Badalgama (Maha Oya) | 3.47 | 🟢 Normal | -0.051 |  |
| 2026-12-07 12:00:38 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | -0.052 |  |
| 2026-12-07 12:03:04 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.058 |  |
| 2026-12-07 12:01:13 | Nawalapitiya (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.062 |  |
| 2026-12-07 12:00:53 | Siyambalanduwa (Heda Oya) | 3.10 | 🟢 Normal | -0.073 |  |
| 2026-12-07 12:02:50 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.087 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)