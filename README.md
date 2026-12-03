# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_07:15:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,221 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 07:15:23 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.055 |  |
| 2026-12-03 07:14:11 | Thawalama (Gin Ganga) | 2.29 | 🟢 Normal | -0.091 |  |
| 2026-12-03 07:13:16 | Magura (Kalu Ganga) | 3.72 | 🟢 Normal | -0.140 |  |
| 2026-12-03 07:13:12 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:10:35 | Thanthirimale (Malwathu Oya) | 2.36 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-03 07:09:52 | Dunamale (Aththanagalu Oya) | 3.59 | 🟡 Alert | -0.009 |  |
| 2026-12-03 07:09:12 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.073 |  |
| 2026-12-03 07:08:58 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-03 07:08:49 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-03 07:08:19 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:08:06 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.049 |  |
| 2026-12-03 07:07:34 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.206 |  |
| 2026-12-03 07:07:32 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | -0.009 |  |
| 2026-12-03 07:07:01 | Badalgama (Maha Oya) | 4.03 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-03 07:05:30 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.028 |  |
| 2026-12-03 07:04:56 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 07:04:36 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 07:04:35 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | -0.178 |  |
| 2026-12-03 07:04:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.89 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 07:04:16 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-03 07:03:24 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-03 07:03:06 | Hanwella (Kelani Ganga) | 3.42 | 🟢 Normal | -0.099 |  |
| 2026-12-03 07:02:55 | Weraganthota (Mahaweli Ganga) | -1.75 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 07:02:49 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.031 |  |
| 2026-12-03 07:02:44 | Giriulla (Maha Oya) | 2.93 | 🟢 Normal | -0.191 |  |
| 2026-12-03 07:02:31 | Pitabeddara (Nilwala Ganga) | 2.14 | 🟢 Normal | -0.322 |  |
| 2026-12-03 07:02:23 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | -0.350 |  |
| 2026-12-03 07:02:17 | Horowpothana (Yan Oya) | 4.73 | 🟢 Normal | -0.020 |  |
| 2026-12-03 07:02:17 | Yaka Wewa (Ma Oya) | 2.18 | 🟢 Normal | -0.409 |  |
| 2026-12-03 07:01:49 | Nagalagam Street (Kelani Ganga) | 0.69 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-03 07:01:43 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.052 |  |
| 2026-12-03 07:01:37 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:01:28 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:01:13 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:01:11 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -1.208 |  |
| 2026-12-03 07:00:10 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-03 06:40:01 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 07:09:52 | Dunamale (Aththanagalu Oya) | 3.59 | 🟡 Alert | -0.009 |  |
| 2026-12-03 06:02:31 | Panadugama (Nilwala Ganga) | 5.28 | 🟡 Alert | -0.087 |  |
| 2026-12-03 07:07:01 | Badalgama (Maha Oya) | 4.03 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-03 07:04:16 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-03 07:08:58 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-03 07:01:49 | Nagalagam Street (Kelani Ganga) | 0.69 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-03 07:10:35 | Thanthirimale (Malwathu Oya) | 2.36 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-03 07:08:49 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-03 07:04:56 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 07:02:55 | Weraganthota (Mahaweli Ganga) | -1.75 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 07:04:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.89 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 07:04:36 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 07:01:37 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:01:28 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:01:13 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:08:19 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:13:12 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:03:20 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:07:32 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | -0.009 |  |
| 2026-12-03 07:03:24 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-03 07:00:10 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-03 07:02:17 | Horowpothana (Yan Oya) | 4.73 | 🟢 Normal | -0.020 |  |
| 2026-12-03 07:05:30 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.028 |  |
| 2026-12-03 07:02:49 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.031 |  |
| 2026-12-03 06:22:34 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.037 |  |
| 2026-12-03 07:08:06 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.049 |  |
| 2026-12-03 07:01:43 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.052 |  |
| 2026-12-03 07:15:23 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.055 |  |
| 2026-12-03 07:09:12 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.073 |  |
| 2026-12-03 07:14:11 | Thawalama (Gin Ganga) | 2.29 | 🟢 Normal | -0.091 |  |
| 2026-12-03 07:03:06 | Hanwella (Kelani Ganga) | 3.42 | 🟢 Normal | -0.099 |  |
| 2026-12-03 07:13:16 | Magura (Kalu Ganga) | 3.72 | 🟢 Normal | -0.140 |  |
| 2026-12-03 07:04:35 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | -0.178 |  |
| 2026-12-03 07:02:44 | Giriulla (Maha Oya) | 2.93 | 🟢 Normal | -0.191 |  |
| 2026-12-03 07:07:34 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.206 |  |
| 2026-12-03 07:02:31 | Pitabeddara (Nilwala Ganga) | 2.14 | 🟢 Normal | -0.322 |  |
| 2026-12-03 07:02:23 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | -0.350 |  |
| 2026-12-03 07:02:17 | Yaka Wewa (Ma Oya) | 2.18 | 🟢 Normal | -0.409 |  |
| 2026-12-03 07:01:11 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -1.208 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)